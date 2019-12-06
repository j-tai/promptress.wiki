## 0.1 to master

The Git options have been moved into a subtable `[work_dir.git]`. The configuration values should be moved as follows:

| 0.1 | master |
|-----|-----|
| `[work_dir]` / `git` | `[work_dir.git]` / `enable` |
| `[work_dir]` / `git_bg` | `[work_dir.git]` / `bg` |
| `[work_dir]` / `git_sty` | `[work_dir.git]` / `sty` |
| `[work_dir]` / `git_prefix` | `[work_dir.git]` / `prefix` |