The configuration is located in `~/.promptress.toml` and is in [TOML](https://github.com/toml-lang/toml). Every field in this configuration is optional.

This guide is accurate to the latest released version of promptress. Changes made in the master branch but not yet released can be found in [Migrating to a newer version](https://github.com/j-tai/promptress/wiki/Migrating-to-a-newer-version).

## Sample Configuration

```toml
[exit_code]
success_sty = { color = 10, bold = true }

[work_dir]
comp_trun = "…"
path_trun = "⋯"
path_trun_bg = 124
dir_bg = 124
base_bg = 160
base_sty = { color = 16, bold = true }

[work_dir.git]
enable = true
bg = 248
sty = { italic = true }
prefix = ""
status = true

[work_dir.aliases]
"/home/jtai" = "~"
```

## Style

A style is a table with the following fields:

* `color` ([8-bit color](https://en.wikipedia.org/wiki/ANSI_escape_code#8-bit), default 0): foreground color
* `bold`, `italic`, `underline`, `blink`, and `strike` (boolean, default false): whether the text is bold, italic, underlined, blinking, and strikethrough

You can specify a style with an inline table, like so:

```toml
success_sty = { color = 10, bold = true }
```

## Table `dollar`

This section controls the dollar sign (or hash sign, if you are root) at the end of the prompt. Start this table by writing `[dollar]` on an empty line.

Options:

* `bg` (8-bit color, default 0): background color
* `user_sty` (style, default 15): style of `$` on a regular user account
* `root_sty` (style, default 9 bold): style of `#` on the root user

## Table `exit_code`

This section controls the display of the exit code of the last command at the beginning of the prompt. Start this table by writing `[exit_code]` on an empty line.

Options:

* `success_bg` (8-bit color, default 0): background color if the previous command returned 0
* `success_sty` (style, default 10 bold): style if the previous command returned 0
* `failure_bg` (8-bit color, default 0): background color if the previous command returned non-0
* `failure_sty` (style, default 9 bold): style if the previous command returned non-0

## Table `work_dir`

This section controls the display of the current working directory, including the optional Git branch. Start this table by writing `[work_dir]` on an empty line.

Truncation options:

* `comp_max_len` (integer, default 16): maximum total length of each path component before it is truncated (includes the truncation string in `comp_trun`)

* `comp_trun` (string, default "..."): string to display when any path component is truncated
* `path_max_len` (integer, default 64): maximum total length of the entire path before it is truncated
* `path_trun` (string, default "..."): string to display when the entire path is truncated (this string is given its own component at the beginning)
* `path_trun_bg` (8-bit color, default 15): background color of the `path_trun` string
* `path_trun_sty` (style, default 0): style of the `path_trun` string

Path component style options:

* `dir_bg` (8-bit color, default 15): background color of the regular path component
* `dir_sty` (style, default 0): style of the regular path component
* `base_bg` (8-bit color, default 15): background color of the path base component (i.e., the innermost directory component)
* `base_sty` (style, default 0): style of the path base component

### Table `work_dir.git`

This section handles the Git branch and status display.

* `enable` (boolean, default false): whether to enable the Git branch display
* `bg` (8-bit color, default 7): background color of Git status
* `sty` (style, default 0): style of Git branch
* `prefix` (string, default "Git:"): prefix to display before Git branch
* `separator` (string, default "|"): separator between branch and status (not displayed if status string is empty)
* `status` (boolean, default false): whether to enable the Git status display (requires `enable` to be true)
* `ahead` (string, default "↑"): indicator displayed if current branch is ahead of upstream
* `ahead_sty` (style, default 19): style of 'ahead' indicator
* `behind` (string, default "↓"): indicator displayed if current branch is behind upstream
* `behind_sty` (style, default 19): style of 'behind' indicator
* `conflict` (string, default "!"): indicator displayed if there are file conflicts
* `conflict_sty` (style, default 0): style of 'conflict' indicator
* `index` (string, default "•"): indicator displayed if there are staged changes
* `index_sty` (style, default 28): style of 'index' indicator
* `wt` (string, default "+"): indicator displayed if there are unstaged changes
* `wt_sty` (style, default 88): style of 'wt' indicator
* `untracked` (string, default "-"): indicator displayed if there are untracked files
* `untracked_sty` (style, default 88): style of 'untracked' indicator

### Table `work_dir.aliases`

In this table, you can define a set of substitutions (aliases) to be applied before displaying the path. Start this table by writing `[work_dir.aliases]` on an empty line.

For a substitution to be applied, it must match the path as a prefix, and it must not match a partial path component. If multiple substitutions match, then the only longest match is applied. For example, given the path `/home/jtai/Documents`,

* the prefix `/home/jtai/Doc` does not match, because it only matches part of a path component;
* the prefix `/jtai/Documents` does not match, because it does not match the beginning of the path;
* the prefix `/home` matches, but it is not applied because a longer match can be found;
* the prefix `/home/jtai` matches, and it is applied.

You can define substitutions in the format `"/path/to/substitute" = "display"`, with one substitution per line. The order in which they are defined does not matter.

For example, by adding

```toml
"/home/jtai" = "~"
```

to this table, the directory `/home/jtai` will be displayed as `~`, `/home/jtai/Documents` as `~/Documents`, and so on.
