# Contributing

Contributions and [bug reports](https://github.com/BB7Networks/Open-Power-Menu/issues)
are welcome. Work on a feature branch and open a pull request; do not commit
directly to `main`. Keep changes small and retain launcher/panel safety.

## Reporting a bug

Include the OPM version or source commit, distribution, Plasma and Qt versions,
and whether you use Wayland or X11. Describe how you opened the menu, the keys
or clicks you used, what you expected and what happened. If you used a shortcut,
say whether it activates the Plasma widget or runs a command.

Share only relevant log lines. Remove personal paths, tokens, passwords, private
commands and other users' information before posting.

### Plasma widget

Include the launcher name and plugin ID if known. After reproducing the issue,
look for widget messages in the current boot's user journal.

```bash
journalctl --user -b --no-pager -o cat | grep 'Open Power Menu:' | tail -n 35
```

### Standalone menu

No launcher plugin ID is needed. The journal filter above can return nothing
for a standalone launch. Run the matching command in a terminal. **This opens
a live menu.** Use a harmless application such as File Manager.

| How you run OPM | Command |
| --- | --- |
| Installed application | `open-power-menu --diagnose-launch` |
| Source build, from the directory containing the binary | `./open-power-menu-standalone --diagnose-launch` |

Include the relevant `OPM_LAUNCH` lines from standard output. See
[standalone troubleshooting](TROUBLESHOOTING.md#standalone-menu) for help
interpreting the trace and comparing shortcut behavior.

## Testing changes

Run `python3 -m pytest -q -ra` and `python3 scripts/audit-repository.py` before
sending changes. For standalone changes, also run the
[native build and tests](../native/README.md#standalone-menu-development-build)
and check [menu dismissal](TESTING.md#standalone-menu-dismissal). Report skips
and manual checks separately. See [testing](TESTING.md) for the CI matrix
and desktop acceptance checks.

The shared adapters are in `plasmoid/contents/ui/adapters/`. Keep
launcher-specific behavior out of the normal Plasma adapter. Preserve the
reversible HiddenStatus behavior and do not remove users' existing launchers
or rewrite the panel configuration.
