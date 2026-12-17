# Git Profiles

A dialog that opens a new space with a named profile: a git name and email, an
SSH key, and any environment variables. Pick "work" and every terminal in that
space commits as the work account; pick "personal" and it's the other one. New
tabs, splits, agents and terminals restored after a restart keep the space's
profile, and so do worktrees made from it. One profile can be the default for every
other space opened from then on, in whatever way. Profiles can be created, changed
and deleted in the same dialog, on this computer or on a connected machine.

![Git Profiles](preview.png)

## What you see

A centered dialog, 520 × 470, in the theme's `popover` color with 18px padding
and 12px between regions. Base text is 13px in `foreground`. Every color comes
from the theme, so it follows light and dark.

1. **Title row.** The screen's title, 15px semibold, on the left. On the right,
   "Esc" in 11px `dim`, which reads "Working…" while a request runs.
2. **The screen's body**, one of four below, filling the height.
3. **Error box**, only when something failed: 12px `blocked` text on `raised`,
   8px padding, 8px corners, under the body.

Buttons are 32px high with 14px side padding, 8px corners and 12.5px medium
text: `raised` with an `input` border, or `solid` with `solid_foreground` text
for a screen's main action.

**New space with profile** (the list, shown first)

- Machine chips, only when two or more machines are ready: 12px text, 7px
  corners, 6px apart. This computer reads "This computer". The chosen chip is
  `selected` with `foreground` text; the rest are `raised` and `muted`.
- One row per profile, 8px corners, 10px side and 8px top and bottom padding,
  2px apart, scrolling when they don't fit. The name is medium weight. Under it,
  in 11.5px `dim`, the description and git email joined by " · ", or "No git
  identity set" when both are empty. The default has a small "Default" badge
  beside its name, 10.5px `muted` on `raised`. At the right, in 11.5px `muted`,
  "Make default" (or "Remove default") and "Change". The row that Enter opens has
  a `selected` background.
- With a default set, a last row "No profile", with "Leaves the default out of
  this space" under it and nothing at the right.
- In place of the rows: "Loading…", "Opening…", or "No profiles on this machine
  yet."
- A last line with the path of the profiles file in 11.5px `dim`, cut off if too
  long, and a "New profile" button.

**New profile / Change profile**

- Six rows 9px apart, each an 84px wide 12px `muted` label and a 32px high field
  with an `input` border and `background` fill: Profile, Description, Git name,
  Git email, SSH key, Folder. Placeholders say what an empty field means:
  "required", "optional", "from your git config" (twice), "ssh default", "same
  as the current space".
- When changing a profile, its name is plain text instead of a field.
- A "Next key" button beside SSH key when the machine has keys to offer.
- At the bottom: "Delete…" on the left (only when changing), "Cancel" and the
  main button "Save" on the right.

**Delete profile.** "Delete <name>?", a line saying open shells keep the profile
but new tabs in its spaces will show an error and use the default git identity,
then "Cancel" and the main button "Delete".

**Set up your shell.** Why one line has to be added, the file it goes in (and the
machine, if not this one), the exact line in 11.5px `dim` on a `background`
box, then "Cancel" and the main button "Add it". If the machine's shell is
neither bash nor zsh, one sentence says so instead.

## How it behaves

- **Agents:** the dialog shows no agents and no status. Working, blocked, done
  and idle look the same here, and it never changes them.
- **Opening it:** "New space with profile" in the command palette, or
  `ctrl-shift-a` with the included `keys.json`. It starts on the shown space's
  machine.
- **List keys:** Up and Down move the selection and wrap around, Enter opens the
  selected profile, Esc closes the dialog.
- **List clicks:** a row opens its profile, "Change" edits it, "Make default" or
  "Remove default" does that, a chip switches machine and reloads. Rows turn `hover` under the pointer.
- **Opening a profile** starts a shell in a new space on the chosen machine. The
  folder is the profile's own, else the focused pane's when it's on that
  machine, else home. The list reads "Opening…" until the app shows the space,
  then the app switches to it and the dialog closes. After 8 seconds without it,
  an error says to look for the space in the sidebar.
- **Default:** it applies to spaces opened afterwards by any means, on that
  machine. A space keeps the profile it started with when the default changes.
  Spaces already open when a default is first set stay without one.
- **Worktrees:** a space opened on a linked worktree takes the profile of the open
  space on the same repository, even if that is no profile. Spaces on the main
  checkout count first, then those on other worktrees. If they disagree, or there
  are none, it takes the default.
- **First use on a machine:** opening a profile or making one the default shows "Set up your shell" first.
  "Add it" (or Enter) changes the startup file and carries on with what was
  asked. Esc or "Cancel" goes back and changes nothing.
- **Form:** Tab and Shift+Tab move between the fields and wrap around. Enter in
  a field or "Save" saves and returns to the list with that profile selected.
  "Next key" steps through the machine's keys and back to empty. Esc or "Cancel"
  goes back without saving.
- **Refused, with the reason in the error box:** no name, a name already taken
  by another profile, an SSH key file that doesn't exist, a folder that doesn't
  exist. The form stays open with what was typed.
- **Delete:** Esc or "Cancel" returns to the form.
- **Motion:** nothing animates.

## Built from

No layout. One mod, `mods/profiles/`, and a `keys.json` with one key,
`"ctrl-shift-a": "mod.open:profiles"`. It uses no other mods, props, art or
network.

**`mod.json`:** `place: "none"`, title "Git Profiles", an `overlay` of kind `dialog`
at 520 × 470, and one `palette` entry, "New space with profile", running
`mod.open {name: "profiles"}`.

**`main.js`:** one `View` that draws the screens.

- From `gpui-kit`: `View`, `div`. From `gpui-base`: `v_flex`, `h_flex`,
  `InputState`, `Input`.
- From `herdr`: `spaces`, `machines`, `panes`, `props`, `theme`, `appHome`,
  `readTextFile`, `exec`, `run` (only `space.select`), `closeOverlay`,
  `checking`.
- It does all its work by running `python3` on the chosen machine with
  `exec(..., {on: machine})`. It reads the five Python files below from its own
  folder and passes them as one JSON argument to a small `python3 -c` loader.
  The loader writes them to
  `~/.local/state/herdr/plugins/john-nhoj.profiles/app-backend/` when they
  differ and runs `app.py`. So nothing has to be installed on a remote machine.

**Python, standard library only.** `app.py` takes a command and prints one JSON
value, `{"error": "..."}` on failure:

| Command | Does |
| --- | --- |
| `status` | Profiles, SSH keys, the profiles file's path, whether the hook is installed, its line and its file |
| `add-hook` | Adds the hook line to the startup file, then as `status` |
| `save <json>` | `{name, values, is_new}`: checks and saves a profile, then as `status` |
| `delete <name>` | Deletes a profile, then as `status` |
| `default <name>` | Sets the default, or removes it when the name is empty, then as `status` |
| `open <name> <folder>` | Opens a space, without a profile when the name is empty; returns its `space` and `terminal` |

- `core.py` reads `profiles.toml` and turns a profile into variables. It is also
  what the shell hook runs.
- `files.py` edits `profiles.toml` and startup files.
- `spaces.py` sets the default and finds the spaces already open.
- `install.py` writes the hook and finds the startup file and SSH keys. It also
  has setup code for terminal Herdr, which this mod doesn't use.

**Profiles** are in
`~/.config/herdr/plugins/config/john-nhoj.profiles/profiles.toml` on the machine
that uses them, shared with the terminal plugin
[herdr-profiles](https://github.com/john-nhoj/herdr-profiles):

```toml
default = "work"             # optional; must come before the first table

[profiles.work]
description = "Work GitHub"
cwd = "~/work"

[profiles.work.git]
name = "Your Name"
email = "you@work.example"
ssh_key = "~/.ssh/id_ed25519_work"

[profiles.work.env]          # edited in the file, not in the dialog
GH_CONFIG_DIR = "~/.config/gh-work"
```

A profile becomes these variables:

- `git.name`, `git.email`: `GIT_CONFIG_COUNT` with `GIT_CONFIG_KEY_n` and
  `GIT_CONFIG_VALUE_n` pairs for `user.name` and `user.email`. These beat both
  `~/.gitconfig` and the repository's own config.
- `git.ssh_key`: `GIT_SSH_COMMAND="ssh -i <key> -o IdentitiesOnly=yes"`.
- `env`: as written, with a leading `~/` expanded. Names starting with `HERDR_`
  are refused.
- `HERDR_PROFILE`: the profile's name.

**Opening a space**, in this order:

1. Make a space id (`sp` and 32 hex digits) and a tab id (`tb` and 32).
2. Write the profile's name to
   `~/.local/state/herdr/plugins/john-nhoj.profiles/app-spaces/<space id>`.
3. Run `herdr-core run --bg --keep --no-parent --cwd <folder>` with the labels
   `herdr.space=<space id>`, `herdr.tab=<tab id>` and `herdr.seen=0`, and no
   program, so it's the machine's own shell. The app shows a terminal with
   unknown ids as a new space.
4. Every 150 ms, look for the id in `spaces()` (with `<machine>/` in front for a
   remote one), then `space.select` it.

**The hook** is one line in `~/.bashrc` or `~/.zshrc` (for a login bash, the
first of `.bash_profile`, `.bash_login`, `.profile` that exists), between
`# >>> herdr-profiles >>>` and `# <<< herdr-profiles <<<`. It sources a generated
`hook.sh` beside `profiles.toml`. When `HC_TERMINAL_ID` is set and
`app-spaces` exists or `profiles.toml` has a default, that runs `core.py`, which asks `herdr-core get <id> --json` for the
terminal's `herdr.space` label (following `parent` when there is none), reads the
file of that name, and prints `export` lines for the shell to `eval`. With no such
file it takes the default and writes the file, so the space keeps it. An empty file
means no profile. A terminal without a space label never gets the default.

In a linked worktree (`git rev-parse` gives a `--git-dir` other than its
`--git-common-dir`) a space with no file looks at the other spaces before the
default: `herdr-core ls`, then `get` for each terminal's `herdr.space` label and
`foreground.cwd`. Those with the same common dir and a file are the candidates. The
result is always written, as an empty file when there is nothing to take. A space
that already has another terminal is skipped, so a new tab can't change its identity.

## Watch out

- **Write the record before starting the terminal.** `space.new` returns the id
  after the shell has started, too late for the first shell's hook. That's why
  the mod picks the ids and starts the terminal itself.
- **The app's commands can't set variables**, and a terminal's environment comes
  from herdr-core, not from the pane beside it. Only a shell startup file reaches
  every new tab and split.
- **Nothing says which space a worktree was opened from.** The app's Worktree dialog
  only runs `space.new` with a folder. Hence the search by repository. `cwd` in
  `herdr-core ls` is where a terminal started; `foreground.cwd` is where it is now.
- **Setting the first default** writes an empty record for every open space
  first. Otherwise their next tab would switch identity halfway.
- **Never run the hook from the mod's folder.** Use a copy in the state folder,
  and write `hook.sh` with absolute paths.
- **A missing SSH key must be an error.** `ssh` only warns, then tries the
  default keys, which can be the wrong account.
- **Python can read TOML but not write it.** Saving edits single lines, parses
  the result and refuses to save unless it holds exactly the intended data. A
  profile written as an inline table has to be edited by hand.
- **The folder name is fixed.** `main.js` reads `mods/profiles/*.py`. If the mod
  is renamed, change that path, `mod.json`'s palette entry and the key.
- `exec` really runs during `herdr-app check`, so don't load anything while
  `checking()` is true.
- Deleting a profile doesn't close its spaces. Their new tabs print an error and
  use the default identity.
- Helpers an agent starts with `hc run` don't get the profile.
- Changes to a profile reach new shells, not open ones.
- The SSH key applies to SSH remotes (`git@github.com:...`), not HTTPS.
- "Next key" offers only keys in `~/.ssh` with a `.pub` file beside them, so no
  private key is opened. Any other path can be typed.
- It assumes bash or zsh, git 2.31+, Python 3.11+ as `python3`, and `herdr-core`
  on the PATH or in `~/.local/bin`, on Linux or macOS. Startup files are backed
  up to the `backups` folder in the state folder before they change.

## Done when

- `herdr-app check` passes on the mod's folder.
- The command palette lists "New space with profile", and it opens the dialog.
- With no profiles, the list says so, and "New profile" opens the form.
- Saving a profile with a missing SSH key or folder shows an error and leaves
  `profiles.toml` unchanged.
- Changing a profile keeps the comments and `env` table in `profiles.toml`.
- The first open on a machine shows the exact line and file before changing it,
  and opening another profile doesn't ask again.
- In the opened space, `echo $HERDR_PROFILE` prints the profile and
  `git config user.email` prints its email, even in a repository with its own.
- The same is true in a new tab, in a split, in an agent started there, and after
  herdr-core stops and starts.
- With that space in a git repository, New worktree and Open worktree make spaces
  with the same profile.
- Without a default, `HERDR_PROFILE` is empty in a space opened any other way.
- With a default, a space opened with the app's own New space has that profile,
  "No profile" opens one without, and a new tab in a space that was already open
  has none.
- After changing the default, a new tab in an earlier space keeps the old one.
- With another machine connected, choosing its chip lists that machine's
  profiles, and opening one makes the space there.
