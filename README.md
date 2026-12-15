# All workspaces

Omarchy's bar lists workspaces 1 to 5 and shows 6 to 10 only while they have
windows or are in view. Omarchy has no setting for it. This tweak replaces the
workspaces widget with a copy that always lists all ten.

## How it works

The copy is not stored here. `rebuild` makes it from the widget packaged with
Omarchy: it copies `Workspaces.qml` to `~/.config/omarchy/plugins/<user>.workspaces`
and replaces the one line that lists the first five. A post-update hook runs
`rebuild` at the end of every `omarchy update`, so the copy always carries the
current Omarchy code.

If an update changes that line, the rebuild fails with a desktop notification
and the previous copy stays in use. Fix `OLD` in `rebuild` and run `./rebuild`.

## Install

```
git clone https://github.com/praxis-dev/taomarchy-all-workspaces ~/.local/share/taomarchy-all-workspaces
cd ~/.local/share/taomarchy-all-workspaces
./install.sh
```

It installs the hook (`~/.config/omarchy/hooks/post-update.d/all-workspaces`),
builds the widget and switches `~/.config/omarchy/shell.json` from
`omarchy.workspaces` to the copy.

## Remove

Put `omarchy.workspaces` back in `shell.json`, delete the hook and the
`<user>.workspaces` folder in `~/.config/omarchy/plugins`.
