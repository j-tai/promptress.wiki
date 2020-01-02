## 0.2.0 to 0.2.1

The option `[work_dir.git]` / `status` has been added, which enables or disables the Git status display (if you have enabled `[work_dir.git]` / `enable`). This is now off by default instead of always on. Set `[work_dir.git]` / `status` to true to re-enable this feature.

## 0.1.0 to 0.2.0

The Git options have been moved into a subtable `[work_dir.git]`. The configuration values should be moved as follows:

| 0.1.0 | 0.2.0 |
|-------|-------|
| `[work_dir]` / `git` | `[work_dir.git]` / `enable` |
| `[work_dir]` / `git_bg` | `[work_dir.git]` / `bg` |
| `[work_dir]` / `git_sty` | `[work_dir.git]` / `sty` |
| `[work_dir]` / `git_prefix` | `[work_dir.git]` / `prefix` |