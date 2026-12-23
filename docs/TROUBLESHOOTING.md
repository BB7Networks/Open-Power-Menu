# Troubleshooting native 2.1

First identify the exact archive, `SOURCE-COMMIT`, distribution, Qt/Plasma version
and X11/Wayland session. The [compatibility table](COMPATIBILITY.md) is a tested
runtime boundary, not a guarantee for arbitrary Qt/KDE installations.

## Standalone menu

The standalone menu writes its launch trace to the terminal. The
[`Open Power Menu:` journal filter](CONTRIBUTING.md#plasma-widget) looks for
Plasma widget messages and may return nothing for a standalone launch.

**Choosing an entry runs it.** Use a harmless application such as File Manager.
Avoid power actions and custom commands that could change your session.

For an installed copy, run this command in a terminal.

```sh
open-power-menu --diagnose-launch
```

For a source build, run this from the directory containing the executable.

```sh
./open-power-menu-standalone --diagnose-launch
```

Keep any `--config`, `--anchor` or `--theme` options you normally use. Each
`OPM_LAUNCH` line on standard output contains a JSON record.

| What to check | What to look for |
| --- | --- |
| Window and focus | `platform` identifies the Qt backend. `visible`, `exposed` and `active` show the window state at each event. |
| Application selection | `dismissed` followed by `command-launched` or `launch-failed`. |
| Escape at the root with no selection | `dismissed` without a launch event. |

A terminal launch bypasses KDE shortcut handling. Mention any difference when
[reporting the problem](CONTRIBUTING.md#reporting-a-bug).

### Known standalone issues in 2.1.0

- **An application opens only after Escape on Wayland**
  ([#16](https://github.com/BB7Networks/Open-Power-Menu/issues/16)).
  A top-level selection can leave the menu open. **Escape can then run the
  pending command.** Submenu entries may work normally. Note whether
  `dismissed` appears only after Escape. Keep the native Wayland backend for
  this check. In the original report, forcing XWayland with
  `QT_QPA_PLATFORM=xcb` sent keystrokes to both the menu and the previous window.
- **Repeated shortcut presses open multiple menus**
  ([#17](https://github.com/BB7Networks/Open-Power-Menu/issues/17)).
  Each invocation starts a new standalone process. To toggle one menu with
  Meta+X, assign the shortcut in the Plasma widget's **Keyboard Shortcuts**
  settings. Check for a conflicting command shortcut first.

## Installation and Plasma widget

If you opened the menu with the panel button or its Plasma shortcut, collect
[widget messages from the user journal](CONTRIBUTING.md#plasma-widget).

- **Source installer does nothing:** this is intentional. Download the matching
  complete native EZ ZIP; see [installation](INSTALLATION.md).
- **Missing library, QML module or native plugin:** run the EZ wrapper's `--check`
  and read its dependency diagnostic. Use the distribution's packages and full
  update procedure. Do not copy foreign libraries or only the widget QML.
- **Backend or Configure unavailable:** `open-power-menu --version` and
  `open-power-menu --check` are read-only checks. Keep the matching complete
  native payload together. The [session investigation](history/2.1-development/SESSION-RELIABILITY.md)
  records the permanent environment resolution; no shell restart is required.
- **Old widget behavior after an update/rollback:** Plasma may retain loaded QML.
  Sign out/in when convenient; the installer does not do it automatically.
- **Confirmation differs from the checkbox:** inspect whether the row is a
  native built-in or a custom command; see [power behavior](POWER.md). Do not
  trigger another live power action to diagnose it.
- **Shortcut conflicts:** inspect the existing widget's Keyboard Shortcuts in
  Plasma. Preserve deliberate custom/disabled assignments. Do not rewrite panels.
- **Need to undo an install:** retain the extracted archive and use
  [recovery/rollback](RECOVERY.md).

## Additional diagnostics and limitations

Default-off popup/session diagnostics remain available. The archived
[X11 capture guide](history/2.1-development/X11-POPUP-DIAGNOSTICS.md) and
[RC2 diagnostics](history/2.1-development/POWER-DISTRIBUTION-RC2.md) describe the
existing gates. Diagnostics must not request focus or dispatch extra actions.
The physically verified X11 Qt.Tool/transient-parent correction is preserved.

Known limitations: translucent-panel text ghosting and minor responsiveness are
deferred. One earlier private X11 focus-readiness timeout did not recur on an
unchanged debug retry; its cause is unconfirmed. Physical acceptance remains
required before stable publication. Wayland placement/activation and releases
outside OPM have the documented compositor/fail-closed limitations.
