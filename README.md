# Git Profiles for the Herdr App

A mod for the [Herdr](https://herdr.dev) App that opens spaces with a named
profile: a git identity, an SSH key, and any environment variables you want. Use
it to commit as your work account in one space and your personal account in
another. Every tab and split in the space uses the same profile.

![The dialog, listing a default profile and No profile](preview.png)

Needs Python 3.11+, git 2.31+, and bash or zsh, on Linux or macOS. These have to
be on the machine whose terminals use the profiles.

## Install

On the computer that runs the app:

```bash
git clone https://github.com/john-nhoj/herdr-profiles-mod.git
mkdir -p ~/.config/herdr-app/mods
cp -r herdr-profiles-mod/mods/profiles ~/.config/herdr-app/mods/
```

The app loads it right away. For a shortcut, add the line from
[`keys.json`](keys.json) to `global` in `~/.config/herdr-app/keys.json`:

```json
"ctrl-shift-a": "mod.open:profiles"
```

If you use the [herdr-profiles](https://github.com/john-nhoj/herdr-profiles)
plugin in terminal Herdr, you can skip this: open its picker, then press `s` and
`a`. The plugin then keeps the mod up to date, and both use the same profiles.

## Use

1. Open the command palette and choose **New space with profile**.
2. Click **New profile** and fill in what you need. Only the name is required.
3. Click a profile, or select it and press enter, to open a space with it.

The first time, it asks to add one line to your shell's startup file, usually
`~/.bashrc` or `~/.zshrc`. This is how each new terminal finds its space's
profile. It shows you the line first, and backs up the file before changing it.

To check a space, run this in it:

```bash
echo $HERDR_PROFILE
git config user.email
```

**Default profile:** click **Make default** and every space opened after that uses
the profile, however you open it. Spaces that are already open don't change. To
open a space without it, choose **No profile**.

**Worktrees:** a worktree you create or open gets the profile of the space that has
its repository open. If several do, those on the main checkout count first. If they
use different profiles, or no space has the repository open, it gets the default.

**Other machines:** profiles belong to the machine whose terminals use them. When
the app is connected to more than one, choose the machine at the top of the
window. The mod doesn't have to be installed there, but the SSH keys do have to be
on that machine.

## Profiles file

Profiles are in
`~/.config/herdr/plugins/config/john-nhoj.profiles/profiles.toml`. Edit it to set
environment variables or rename a profile:

```toml
default = "work"                      # optional, must stay at the top

[profiles.work]
description = "Work GitHub"
cwd = "~/work"                        # starting directory

[profiles.work.git]
name = "Your Name"
email = "you@work.example"
ssh_key = "~/.ssh/id_ed25519_work"

[profiles.work.env]
GH_CONFIG_DIR = "~/.config/gh-work"   # separate `gh` login
```

## Good to know

- The git name and email override both `~/.gitconfig` and the repository's config.
- The SSH key applies to SSH remotes (`git@github.com:...`), not HTTPS ones.
- Changes to a profile apply to new terminals, not to ones already open.
- The mod runs `python3` on the machine you choose, and reads and writes files
  outside its own folder there: your profiles, its state, and the startup file. It
  doesn't use the network itself, and never opens your private keys.
- Helpers that an agent starts with `hc run` don't get the profile.

## Update and uninstall

To update, run this in the folder you cloned:

```bash
git pull
cp -r mods/profiles ~/.config/herdr-app/mods/
```

To uninstall, delete `~/.config/herdr-app/mods/profiles` and the shortcut. Then, on
each machine where you used it, delete the block between `# >>> herdr-profiles >>>`
and `# <<< herdr-profiles <<<` in your shell's startup file. Leave that block if
you still use the terminal plugin there.

## Build your own

[`RECIPE.md`](RECIPE.md) describes the mod in enough detail for an agent to build
it, or a variation, from scratch. The Python files are copies from the
[plugin's repository](https://github.com/john-nhoj/herdr-profiles), so changes to
them belong there.

## License

[MIT](LICENSE)
