# v1.0.21

Released 9 December 2026.

## Store and extensions
- "Update all" in the Store and Content tabs installs every available update in one go: one confirmation lists them, then one notice says what was installed. "Remove old versions after an update" still applies.
- An update on a Content row is a green download arrow with the new version on one line, so the name keeps its room; hover or focus it for what it does.
- "Remove old versions after an update" also removes older versions the Store no longer lists, and does so for every extension, not only the ones just updated, so versions left behind by earlier updates are removed at the next update. Content the Store has never offered stays untouched.
- The Store lists each extension once, at its newest version. When the Store offers other versions, the arrow on its row lists them; select one to read about it and install it.
- A module's family row in the Content tab shows the version of the family choice its Activate button turns on, with that version's update hint.

## Launcher
- "Loaded settings changed" appears only when a value you saved was changed or removed. Settings your saved profile doesn't have yet, such as new options after an extension update, are filled in silently and written at the next Apply or Save. The dialog's text says what happened.
- Every dialog, toast, tooltip and text field uses the launcher's frame, colours, font and buttons; no white boxes remain. The recent game folders list is dark like the rest of the launcher.
- Customisations no longer shows raw `{{keys}}`: an option's texts come from the extension that owns it, even when a plugin declares it, and shared category names such as AI, Improvements or Bugfixes come from the launcher in all nine languages.

# v1.0.20

Released 6 December 2026.

## Store and extensions
- A module with a family comes with it: installing the module from the Store also installs its Vanilla and Recommended choices, and activating it turns Recommended on, so the module works with one click. Pick Vanilla to keep its options off; a saved profile keeps what it had.
- Old versions are removed right after an update, no longer at Apply or before launch: an update from the Content tab, or a newer version installed in the Store, offers the removal at once.
- The removal offers only older versions of the extensions just updated, and never content the Store doesn't offer, such as local or self-made content and versions no longer in the Store.
- The removal dialog uses the launcher's frame, parchment list and sword checkboxes, with Keep per version, "Don't show this again" and the switch to turn removal off. Switching "Remove old versions after an update" in the Store tab off and on shows the dialog again.
- When the update replaced a version the saved profile still names, the profile is saved before that version is deleted.
- Removing old versions no longer freezes the launcher; its progress shows in the status bar.
- Showing installed content in the Store no longer freezes the launcher. On large installs the installed content and the removal dialog appear at once: the checks reuse their results across installs and run in the background.

## Launcher
- Texts that showed raw keys or `[object Object]` now come from the language files, in all nine languages; texts no screen uses are gone.
- The Launch switch reads "Hide launch options" while the options are open, and the footer's version labels show the full version on hover.
- A slider choice that a plugin requires (such as `ai_addattack`) can no longer be switched.
- Arrow keys move the choice in radio lists and slider choices, Reset restores a slider choice's default number, two slider choices with the same choice names no longer clear each other, and keyboard and touch changes on a slider choice are saved.
- Checkboxes, the Apply buttons, OK/Cancel dialogs and UCP2 option frames share one look; the Launch console and security checkboxes have names for screen readers.

# v1.0.19

Released 5 December 2026.

## Store and extensions
- After an update, an option on the Store tab (on by default) removes installed versions that the saved profile no longer uses, once a newer version of the same extension is installed and no other package needs them. A short warning lists them first; Cancel keeps them. A version ticked "Keep" there, or "Keep this version" in the Store, stays.

## Launcher
- Sword checkboxes line up by their box everywhere; config-table radio boxes are centred in their cells. The search option reads "Whole words".
- The launcher updates itself in the folder it runs from, so a moved install updates in place.
- A game folder without its own game data path launches with the default one, not with the path of the folder opened before.

# v1.0.18

Released 2 December 2026.

## Faster start and Reload
- The launcher builds the content search on the first text search instead of at start.
- Turning an extension on or off keeps the content list instead of rebuilding it.
- Closed Customisations sections, Store removal checks and other languages' texts load when they are shown.

## Store and extensions
- An installed extension with a newer Store version shows "Update available" on its Content row. One click installs it with its dependencies and switches to it, keeping its load-order position and your settings.

## For maintainers
- A manual workflow publishes a framework release to the framework auto-updater feed.

# v1.0.17

Released 1 December 2026, together with framework 3.0.8.

## Store and extensions
- Search extensions by name, description and translated tags, and filter by tags.
- Choose one configuration from an extension family. A switch shows what changes first.
- Uninstall extensions from the Store even while they are active. The review lists what goes with them and can remove dependencies nothing else uses.
- Extension details show dependency and dependent trees, with a link to the Store repository.
- Descriptions can link pages, colour text and show images from the extension package.

## Settings and saved games
- When an extension requires a different value for one of your settings, the launcher applies it and shows each change as old → new.
- Before you deactivate, uninstall or upgrade away a module your saved games depend on, the launcher names it and asks first.
- Loading a saved configuration keeps nested settings.
- If a saved setup can't be loaded, Save before launch leaves the file alone.

## Installation and folders
- New installations start with UCP3 Basics + Fixes from the Store, updated to the newest compatible versions.
- The Content tab opens the ucp folder or reveals any installed extension.
- Allow Multiple Games starts another game instance (framework 3.0.8).
- The update notice shows once per session and links to the downloads.
- The Debian package declares its OpenSSL 3 and glibc requirements.

## Fixes
- The reset bin stays visible while you move onto it.
- Slider fixes and updated translations.

# v1.0.16

Released 5 September 2026.

- Compact tables for troop choices and resource amounts in updated modules. Related options can collapse with their description. ([#368](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/368))
- Creator mode: mark settings or whole groups as required or suggested. Hover over a changed setting's marker to reset it. ([#369](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/369))
- Enlarge the GUI with Ctrl+scroll or Ctrl+Plus/Minus, from 100% to 200%. Ctrl+0 resets the size; your choice is remembered. ([#366](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/366))
- Resize the window from its top edge and upper corners again. ([#367](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/367))
- Removing an AI selection now also removes it from the game configuration. ([#362](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/362))
- Show the reset bin only for settings you have explicitly changed. ([#371](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/371))
- Disabling an AI pack warns about affected selections and updates them immediately. Cancelling keeps your choices. ([#365](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/365))

The updated AIV Troop Behaviour and Starting Troops/Resources modules are separate downloads. Their new tables require GUI 1.0.16.

## New modules in the 3.0.7 Store

- **AIV Troop Behaviour 0.2.3:** corrected troop positions, compact Defend/Dig and Hold/Patrol choices, and per-AI AIC overrides. The latest patch briefly explains the choices in all nine languages. Each pair allows one choice or none; Reset restores game defaults. Requires GUI 1.0.16.
- **Hop Farm Counting Fix 0.1.2:** hop farms count towards the AI farm limit.
- **Auto Market 1.1.0:** multiplayer fixes; please test and report remaining issues.

The Starting Troops/Resources table update is still awaiting its module release.

## Proposed, not included yet

- Keep the reset bin visible while moving onto it. Merged in source, awaiting a future GUI release. ([#373](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/373))

- Download the newest compatible mods on fresh installations. ([#364](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/pull/364))

## Separate module releases

**AI Swapper 1.3.0** is available in the UCP 3.0.7 Store.

- Browse and search AI cards by name, pack or author, and see which AI supplies each component.
- Change suggested selections, keep required choices locked, and reset a slot to its defaults.
- Translated menus and descriptions in all nine GUI languages.
- Clearer errors for missing portraits or invalid AI information.

([Menu #14](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/pull/14), [build fix #15](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/pull/15))

**AI Swapper 1.4.0** is merged but not released. Creators can require or suggest individual AI components, a whole slot, or all slots. Requires GUI 1.0.16. ([#16](https://github.com/UnofficialCrusaderPatch/extension-aiSwapper/pull/16))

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
