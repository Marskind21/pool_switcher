# Item Pool Switcher 1.2.4

## Changelog:

- added a page with links to my discord server and github issue page

### Compatibility
- Fetchr 5.4 Beta 3
- Minecraft Java 26.3 Pre-Release 2


# Item Pool Switcher 1.2.3

## Changelog:

### Compatibility
- Fetchr 5.4 Beta 3
- Minecraft Java 26.3 Pre-Release 2

### Lobby Structure
- Updated the `endermars21.pool_switcher:tutorial` structure to account for the changes of the `fetchr:tutorial` structure.


# Item Pool Switcher 1.2.2

## Changelog:

- Intended version is now Fetchr 5.3.3

## Technical Changes:

- Added a new funktion tag `#endermars21.pool_switcher:structure_override`

  This is used to override the `endermars21.pool_switcher:tutorial` structure which overrides the `fetchr:tutorial` structure.
  If a pack overrides the `fetchr:tutorial` structure and wants to be compatable with this pack, it has to not override the normal Fetchr structure when this pack is enabled and override the structure of this pack with a structure that does support this pack via the function tag.

# Item Pool Switcher 1.2.1

## Changelog:

- Intended Fetchr version is now Fetchr 5.3.2
- Made the lectern and sign for switching the item pool still spawn in 5.3.2, when the extension has been added to a Fetchr 5.3.2 world with an already generated lobby.

# Item Pool Switcher 1.2.0

## Changelog:

- Intended Fetchr version is now Fetchr 5.3.1
- The lobby structure `fetchr:tutorial` is now being overwritten instead of manually spawning markers, which could cause issues on multiplayer servers when the chunks aren't loaded yet.

# Item Pool Switcher 1.1.1

## Changelog:

- Intended Fetchr version is now Fetchr 5.3!
- Removed Item Pool Switcher Options from the pause screen options to make Fetchr's pause screen options quicker to access.

# Item Pool Switcher 1.1.0

## Changelog:

- Updated to Fetchr 5.3 Pre-Release 1
- Added an sign to switch the item pool inside the Fetchr lobby.
- Removed the Item Pool Switcher Options from the Quick Actions to make Fetchr's new Quick Actions quick again.
- Confirming your operator status now uses Fetchr's Confirm Operator Status dialog again.

## Technical Changes:

- You can now define an `id` for your item pools for other extension to find your item pool in the item pool list.
- You can now modify the item pool list after all entries have been added using the `#endermars21.pool_switcher:post_pool_list_filling` function tag.


# Item Pool Switcher 1.0.5

## Changelog:

- The default Fetchr item pool is now always the first entry in the item pool list.

# Item Pool Switcher 1.0.4

## Changelog:

- The item pool list is now also reloaded when opening the change item pool dialog.

# Item Pool Switcher 1.0.3

## Changelog:

- Improved the operator status confirmation process to work correctly in multiplayer.
- Added a function `endermars21.pool_switcher:util/check_for_datapack` for other data packs to check if this extension is present. The return value of this function is `1`.

# Item Pool Switcher 1.0.2

## Changelog:

- You now need to confirm your operator status in multiplayer servers to be able to switch to a different item pool.

# Item Pool Switcher 1.0.1

## Changelog:

- Added german translations.
- Added a button to for reporting bugs and give feedback linking to the [issue page](https://github.com/Marskind21/pool_switcher/issues).

![The "Item Pool Switcher Options" dialog with the "Report Bugs and give Feedback" button highlighted](images/report_button.png)
