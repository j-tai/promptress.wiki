If you haven't already, create a `work_dir.aliases` section:

```toml
[work_dir.aliases]
```

Under this section, add the following line:

```toml
"/path/to/home" = "~"
```

Replace `/path/to/home` with the path to your home folder, such as `/home/username` on Linux or `/Users/username` on macOS.

This will make the prompt replace your home folder with `~` before displaying it.