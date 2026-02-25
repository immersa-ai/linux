# AGENTS.md

## Cursor Cloud specific instructions

This is the **Linux kernel** source tree (v6.19.x). It is a C project built with `make` + Kbuild/Kconfig — there are no package managers, Docker, or application services.

### Build dependencies (system packages)

The update script installs: `flex`, `bison`, `bc`, `libssl-dev`, `libelf-dev`, `dwarves` (pahole), `cpio`, `kmod`. GCC, Make, Python 3, Perl, and OpenSSL are pre-installed in the base image.

### Key commands

| Task | Command |
|------|---------|
| Generate config | `make defconfig` |
| Build kernel | `make -j$(nproc)` |
| Lint (style check) | `perl scripts/checkpatch.pl -f <file>` or `perl scripts/checkpatch.pl <patch-file>` |
| Run KUnit tests | `python3 tools/testing/kunit/kunit.py run` |
| Clean build | `make mrproper` |
| Full help | `make help` |

See `Documentation/process/changes.rst` for minimum toolchain versions.

### Non-obvious caveats

- **KUnit (UML) requires `/dev/shm` mounted with exec.** In container environments, run `sudo mount -o remount,exec /dev/shm` before running KUnit. Without this, the UML binary fails with "PROT_EXEC mmap … Operation not permitted".
- **KUnit and x86 builds conflict.** KUnit uses `ARCH=um` (User Mode Linux) and builds into `.kunit/`. An in-tree x86 build (`make defconfig && make`) leaves artifacts that prevent KUnit from building. Run `make mrproper` before switching between x86 and KUnit builds, or always use out-of-tree builds with `O=`.
- **KUnit crashes in container environments** are expected for some test suites (e.g., memory/page-related tests). ~351/430 tests typically pass; ~51 crash due to UML limitations in sandboxed environments.
- **checkpatch.pl** is the primary lint tool. It exits non-zero when style issues are found (this is expected for existing kernel code). Use it on patches or individual files.
