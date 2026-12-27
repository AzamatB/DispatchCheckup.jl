# DispatchCheckup design

**Goal.** Test a package as if DispatchDoctor's `@stable` wrapped its whole module, without
touching its source, and without loading DispatchCheckup once the two lines at the top of
`test/runtests.jl` are commented out.

## Activation

`dispatch_doctor(:MyPackage; ...)` runs in the test process, before `using MyPackage`. It
does no work outside that call: importing DispatchCheckup only loads it.

1. **Refuse** if `MyPackage` is already loaded, if `mode` is not `"error"` or `"warn"`, if
   the loaded DispatchDoctor is older than 0.4.31 (the active project's Manifest decides
   which one Base loads, also where DispatchCheckup comes from another environment), or if
   DispatchDoctor is disabled on this Julia version. A second call with the same options
   does nothing; any other second call is an error.
2. **Locate** the package as Base would load it (`Base.identify_package`,
   `Base.locate_package`, so `entryfile` and `JuliaProject.toml` are honoured), and its
   extensions' entry files (in Base's lookup order).
3. **Match `unstable=`** against the sources: parse the entry files, follow the `include`
   calls whose path and module can be worked out statically (strings, `@__DIR__`,
   `dirname(@__FILE__)`, `joinpath`, interpolation, loops over literal file names; the
   module of `Base.include(Sub, ...)` and `Sub.include(...)`), and check that every entry
   selects a definition (check 3). The error lists the include calls it could not follow.
4. **Write the overlay** in `<depot>/scratchspaces/<DispatchCheckup UUID>/overlays/`, one
   directory per checkout and configuration (named by a hash of the package's shim, which
   holds both): a byte-identical `Project.toml` and a shim at the path of each entry file.
   A shim is a few lines that require DispatchCheckup and call `_load_checked`, with the
   configuration (`unstable`, `mode`, `union_limit`) as a literal. Files are only
   rewritten when their content changes, so precompiled images survive from one run to
   the next, and runs with other options, even concurrent ones, never share shims. The
   scratch space comes from `Scratch.get_scratch!`, which records it as used by
   DispatchCheckup's project: `Pkg.gc` deletes the spaces that no existing project is
   recorded as using, and keeps this one while that DispatchCheckup is installed, so a
   `Pkg.gc` in any process (Pkg runs one on its own after a `Pkg.update`) leaves the
   overlays of running suites in place.
5. **Write a per-run environment** and put it first on `LOAD_PATH` (and in
   `JULIA_LOAD_PATH`, for the Julia processes the tests start): a copy of the active
   manifest in which the package's path is the overlay (and DispatchCheckup is among its
   dependencies); a `LocalPreferences.toml` with the preferences the load path gave each
   package just before (`Base.get_preferences(uuid)`, for every package that a preferences
   source on it names and that the active manifest lists), the package's own merged with
   DispatchDoctor's mode, union limit and codegen level (`"debug"`), which win where they
   overlap; and a `Project.toml` that lists those packages and the package in `[extras]`,
   since Base applies a project's preferences only to the packages it lists. Base walks a
   workspace up to its root's preferences from the first `LOAD_PATH` entry alone, so
   without the copy a workspace root's preferences (a CUDA toolkit pin, say) would not
   reach the run, its workers or the processes they start; nothing is written that the
   original preference files did not hold. Being first, these preferences win over any
   others, in a process the tests start with another project too. The
   active project stays what it was (when it came from `LOAD_PATH`, as under `Pkg.test`,
   it is set explicitly first, and exported as `JULIA_PROJECT` for the Julia processes the
   tests start).
6. Check the package's preferences for DispatchDoctor (check 2), set
   `DISPATCH_CHECKUP=checked` and `DISPATCH_CHECKUP_ENVIRONMENT` (the per-run
   environment), start the Julia process for the `original=` files (below), and install a
   package callback and an `atexit` hook.

The test's own `using MyPackage` then precompiles and loads the package as usual, except
that Base finds the shim. `_load_checked` points `Base.pkgorigins` at the original entry
file (so `pkgdir` and `pathof` report the checkout) and includes the original file in
place with a mapexpr. No source file is copied, so `@__DIR__`, relative `include`s and
data files work unchanged. When the package is loaded from its precompiled image, the
shim does not run; instead, the mapexpr puts a hidden module first in the package's
module (and in each extension's), whose `__init__` runs before every other `__init__` and
does the same `pkgorigins` update, in every process. It also records the path Base loaded
the package from, for check 1. That module, `var"#DispatchCheckup"`, is the one trace of
DispatchCheckup inside the checked package: tools that match a package's submodules with its
source (ExplicitImports) report it, so such checks belong in `original=` files.

A Julia process started by a checked run loads the checked package through the inherited
`JULIA_LOAD_PATH`. If it calls `dispatch_doctor` itself, the inherited environment is first
removed from `LOAD_PATH` and `JULIA_LOAD_PATH`, so that it is checked with its own options,
as if started by an ordinary run.

`dispatch_doctor` itself only normalizes its arguments; the work is in `_activate`, which
has concrete argument types and is precompiled with the rest of the activation path.

## The transformation

The entry file runs in `Base.__toplevel__`, so the mapexpr marks each statement of the
package's module with a macro; when the macro expands, inside the module and after the
statements before it have run, it applies three steps (the same steps are the mapexpr of
every included file):

1. wrap the definitions selected by `unstable=` in DispatchDoctor's `@unstable`; a
   definition behind macros is wrapped together with them (`@unstable @generated function
   ...`), as `@generated`, `@ccallable` and others need a bare definition;
2. send the `include` calls (`include(path)`, `include(mapper, path)`, `Base.include(mod,
   path)`, `Base.include(mapper, mod, path)`, `Core.include(mod, path)`, `Mod.include(path)`,
   `Mod.include(mapper, path)`) through the same mapexpr, so the exclusions reach included
   files (`x.include(...)` where `x` turns out not to be a module runs as written);
   `include_string`, higher-order uses such as `foreach(include, files)` and include calls
   generated by macros are left alone and are not checked;
3. expand `@stable default_mode=... begin ex end` in `mod`, without the warning that `@stable`
   logs when `ex` defines no function to check, as most statements do not.

DispatchCheckup uses the registered DispatchDoctor's `@stable`, `@unstable` and `JULIA_OK`.

## The three checks

1. **Loaded from the overlay.** The package callback checks that the package and each
   extension came from its shim (the path recorded by `_load_checked` or the hidden
   `__init__`). Otherwise, if the package never loads, or if an extension whose packages
   are all loaded did not load (Base only logs that error), the process exits with a
   nonzero status.
2. **The requested options.** The `dispatch_doctor_*` preferences, which win over the options
   given to `@stable`, must be the requested mode, union limit and codegen level for the
   package, at activation and for every module the shims load.
3. **Every `unstable=` entry matches**, at activation, before any test runs. An unmatched
   entry is reported with the nearest names.

## The `original=` files

They run in one fresh Julia process with the environment, load path, depot path, active
project and working directory from before activation (the `DISPATCH_CHECKUP*` variables
removed), with the same command-line flags and threads. Activation starts it as its last
step, so it runs alongside the checked suite: both are mostly single-threaded, and the run
takes about as long as the longer of the two instead of their sum. It takes the environment
as it is at activation (variables that the suite sets later do not reach it) and the test
process's color setting (`get(stdout, :color, false)`), as its stdout and stderr go to one
file. Its first lines make both line-buffered: Julia writes a file through an IOStream,
which buffers by block, so a process killed by a signal (a native fault, the OOM killer)
would lose what it printed last; line-buffered, it keeps every complete line. The `atexit`
hook waits for it, prints that file after the suite's output, in one block, and makes the
exit status the first nonzero one of the suite, the checks and the process (128 plus the
signal, if a signal killed it). A process that cannot start makes `dispatch_doctor` throw;
an error while waiting for it, or while printing its output, fails the run (an error while
waiting prints the file first).

A suite killed by a signal (Julia then runs the exit hooks with code 128, in a state where
waiting for a process or writing to a stream can hang) kills the process at once instead,
with `SIGKILL` sent by its process id, and leaves the exit status alone. On Linux, the
process also asks the kernel to send it `SIGKILL` when the test process dies
(`PR_SET_PDEATHSIG`), and ends at once if the test process is already gone. That covers
the cases no hook can: a suite killed with `SIGKILL`, and a signal that comes while the
hook is already waiting for the process (Julia runs each hook once). Elsewhere, the process
then runs on until its files end.

The two processes share the machine, the GPU included. With `concurrent = false`, the hook
starts the process instead, once the suite is done, as DispatchCheckup 0.2.1 did: with the
environment as it is then and the test process's stdout and stderr. That is for a suite
that must have the machine to itself: GodelaAMGX's suite fills its GPU to 64 MiB short of
full for about a second to make AMGX run out of memory, while its guard files build an
AMGX solver on the GPU and solve with it, so either could fail the other.
