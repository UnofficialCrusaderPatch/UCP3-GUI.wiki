# v1.0.16

Unreleased — release preparation in progress.

## Added

- **Creator controls:** Require or suggest individual settings or whole groups using compact lock controls. Modified settings show a blue marker with reset on hover. ([PR #369](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/369))

- **GUI readability:** Scale all GUI content, custom menus and dialogs from 100% to 200% in 10% steps using Ctrl+scroll or Ctrl+Plus/Minus. Ctrl+0 resets the scale, which is remembered across restarts. ([PR #366](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/366))

## Fixed

- Removing an AI selection in the AI Swapper submenu now also clears its runtime configuration and restores the applicable plugin defaults. Previously, the removed AI could still load in-game despite disappearing from the submenu. ([GUI PR #362](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/362), [AI Swapper issue #13](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/issues/13))

- **Window resizing:** Restore resizing from the top edge and upper corners without interfering with titlebar dragging. ([PR #367](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/367))

## Planned changes — pending merge

These changes are proposed for the next GUI release and are not yet merged or available in a released GUI.

- **Fresh installations:** Download the newest compatible versions of the included mods from the Store, with bundled versions as an offline fallback. Existing setups stay unchanged. First-use defaults select the newest installed version using proper version-number ordering. ([PR #364](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/364))
- **Disabling AI packs:** Warn about affected AI selections and remove references to the disabled pack. The next selected AI takes over, or plugin/game defaults are restored, without reopening AI Swapper. Cancelling keeps the configuration unchanged. ([PR #365](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/365), [issue #320](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/issues/320))

## Added — AI Swapper 1.3.0

AI Swapper 1.3.0 is now published in the UCP 3.0.7 extensions store. The separate GUI removal fix above remains part of the upcoming GUI release. ([Menu PR #14](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/pull/14), [native build fix #15](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/pull/15), [store release](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/releases/tag/v3.0.7))

- A compact AI overview and searchable cards replace nested dialogs, based on Monsterfisch's design. Click a card to add an AI at the highest priority and see which AI supplies each component. ([Completed menu issue #4](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/issues/4))
- Customize suggested plugin selections without editing the plugin itself. Required settings stay locked; resetting a slot restores plugin/game defaults. Sword controls cycle through enabled, inherit and deactivated.
- Find AIs by name, pack or author, or use **Active** to show only AIs assigned to the current slot. The menu reuses UCP's fonts, sword controls and chain scrollbar, with reserved scrollbar space to keep card widths stable.
- Language dropdowns show the actual selected language. The menu and module descriptions now support all nine GUI languages: English, German, French, Russian, Hungarian, Turkish, Chinese, Spanish and Persian.
- AI metadata and custom portraits continue to load dynamically from active plugins. Malformed metadata now produces a visible diagnostic instead of preventing the menu from opening; failed portraits can be retried. ([Completed metadata issue #5](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/issues/5))

## AI Swapper 1.4.0 ? merged, not yet released

- Require or suggest individual AI components, a whole slot, or all slots. Save keeps these choices; Close discards unsaved changes. Requires the new GUI Creator controls. ([AI Swapper PR #16](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/pull/16))

Broader GUI usability proposals remain separate work. ([Design discussion #220](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/issues/220))

# v1.0.13
- Avoid use of toReversed() in typescript code as it is not supported on Win < 10
- Fixed bug with missing dependencies leading to a blank screen of death
- Updated npm packages to reduce risk of vulnerabilities

# v1.0.12
- Fixes bug in GUI Setup that misses the installation for our required version of Microsoft Visual C++ Redistributable (x86) leading to game not launching.
- Fixes issue with scope permissions on linux builds.
- Improve extension modification experience by permitting to configure files included in the plugin being modified.
- Add feedback toast for when the game is guessed to not have launched (vc redist missing?)
- Does not hide Launch options in Launch tab so strictly anymore.

# v1.0.11
- Fixes bug with required config values being mistakenly overridden by suggested config values
- Fixes bug affecting first time users receiving first time use extensions missing error, before ucp was even installed
- Add French translations
- Most recent viewed tab is persisted across restarts
- Make Launch tab options display only when UCP is installed
- Disable instead of hide tabs that aren't relevant yet
- Restyled News highlights
- Fixed wrong popup message
- Add hourly check for GUI updates
- Show author and size of extension properly
- Give deprecated extensions an icon when uninstalled
- Fix urls not being opened in the default browser
- Add Troubleshooting modal window

# v1.0.10
- Fixes bug with false report of wrong order of extensions
- Fixes 0% progression on Store downloads
- Fixes extensions deactivatability despite it being a dependency
- Fixes updated extension listed as inactive while a different version is active
- Fixes GUI freezes when warnings occur at GUI load time

# v1.0.9
- Fix GUI freezing bugs

# v1.0.7
- Remove the need for a full GUI refresh.
- Improve Store tab by including explicit filter buttons
- Better framework update notification
- Feature: search bar for customisations tab
- Add testing using vitest
- Improve order of operations when extensions state is set
- Include Linux builds
- Improve Launch tab by including UI elements for command line options
- Launch options values are now saved
- Removed bug that didn't clear dirty state atom after extension update and reloading
- Introduced repair options to configuration importing
- More robust full import

# v1.0.6
- Added News to the GUI Overview tab, presenting news as defined [here](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch/blob/main/NEWS.md)
- Changed the way localization works, removing a dependency on i18next
- Improved the way extensions are activated: retains order of what was already activated.

# v1.0.5
- Includes the new Store tab, which permits downloading newly released content from our GitHub repos.
- Customisations tab: Moved carets to the left
- Added MSVC x86 redistributable installer into the GUI installer.
- Description windows to view extension information now have scaled images (100% max width) whereas previously they were rendered true size.

# v1.0.4
A critical bug in the underlying framework (tauri) caused issues upon uninstalling, removing more files than necessary.
This version includes a patch to that bug.

# v1.0.3
Bugs fixed:
- The order of explicitly activated extensions and dependencies were going out sync. This has been fixed.

New feature:
- Warning icon with some explanation in a modal window about conflicts occurring in the preferred configuration.

Coming soon:
- Fix bug with `required` values not being set to override suggested values from higher priority extensions.
- Better information about conflicts.

# v1.0.2
Bugs fixed:
- Newly activated extension now jumps to the top of the priority list. TODO: improve this so it does not jump to a different place when another extension is activated
- Fixed an issue due to which graphics Api replacer options were shown as disabled always
- Added option to autosave configuration when launching (default true)
- Addressed major bug when using the AI Swapper and a custom AI configuration leading to the AI configuration not being applied at all.
- Disabled install buttons if no game folder is selected
- Removed unnecessary popup when Stronghold Crusader Extreme exe file was missing (misreport about UCP2 could not have been detected)

Coming soon:
- Better reporting when a higher priority extension overrides the settings of a lower priority extension
- Better activated extension ordering (no jumping around of extensions)

# v1.0.1
- Added UCP2 installation detection
- Config Editor: Improved padding of GroupBox UI elements
- Installer picture fixed
