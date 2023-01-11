# Patch v1.7.1

## New Features
- Display player profile type in chat (@CattoFace)
- Display Crimson Armor Stacks (@hannibal2)
- Add option to hide true defense from the action bar (only shown when getting fire damage and not using an ability) (@hannibal2)
- Add Crimson Isle locations and new slayers to Discord RPC (@jani270)


## Changes
- Switch to Essential Loom
- Limit absorption orange colour to current health only
- Colour absorption part of health bar orange
- Change default positions of health and mana displays to improve visibility
- Remove Combat Timer (@hannibal2)
- Remove Magma Boss Timer (@hannibal2)

## Bug Fixes
- Add Crystal Nucleus to Fancy Warp Menu
- Add new enchantments to enchantment colouring (@hannibal2)
- Fix health bar issues with crimson armor and magma boss (@hannibal2)
- Add new sea creature messages and stacking enchantments (@jani270)
- Fix DiscordRPC Stats float (@JustSxm)
- Fix backpack regex (@nopothegamer)
- Add new end areas and apply the change zealot color feature to them (@CattoFace)
- Fix issues with dungeon map zoom caused by impromper normalization (@CattoFace)
- Add new slayer drops to slayer tracker (@jason54jg)
- Update Discord button icon (@ImUnKnownGoDz)
- Change Trevor Trapper cooldown from 60s to 30s (@Prifabu)

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`7b65c39cc4ca30a8554ffc3d8b24c02b2bc5c34273edf76ea5539dc63b010849`

---

# Release v1.7.0

## New Features
- Bal Boss spawn alert (@nopothegamer)
- Brood Mother spawn alert (@TimoLob)
- Auction outbid alert (@skycatminepokie)
- Jacob's Farming Contest timer (@IRONM00N)
- Spirit Sceptre/Wither Blade damage display (@RobotHanzo)
- Hide players at hub spawn point (@RobotHanzo)
- Reset zealot counter command
- Add error screen when an essential file fails to load
- Asynchronous data file fetching

## Changes
- Remove API features temporarily due to Slothpixel no longer being able to handle our requests
- Add a switch to turn off replacing Roman Numerals in item names to cover an edge case where items with custom names may appear to have Roman numerals when it isn't intended
- Add new warp locations to fancy warp menu (@nopothegamer)
- Change tab effect display to be disabled by default (@nopothegamer)
- Re-arrange some deep caverns warp locations so they fit better (@nopothegamer)
- Add Smite VII to slayer tracker
- Remove underline from dungeon secrets display
- Remove patreon button
- Add bits option to Discord RPC
- Add new Skyblock locations (@nopothegamer)
- Update translations
- Separate the salvage and collected essences counter to avoid conflicts in the future (@iHDeveloper)
- Reduce amount of copy-pasted stuff in DataUtils
- Load config and data files in pre-init instead of post
- Change default developer mode key to Lmenu for macOS (@RayDeeUx)
- Make dev mode setting persist across restarts
- Add dev mode toggle in general settings
- Separate show Skyblock item ID feature from dev mode
- Add a toggle for leather backpack opening sound
- Name loggers by fully qualified class names to enable filtering
- Cut down on unnecessary logger instantiations
- Adjust a few error messages
- Remove ServerGuiConsole appender from log config since we don't need it
- Pull in latest data from SkyblockAddons-Data
- Make all warps unlocked in fancy warp menu
- Make health text gold when absorption is active

## Bug Fixes
- Make drill fuel bar work with new drills (@nopothegamer)
- Fix Fetchur item display (@nopothegamer)
- Fix skill xp display for xp ending in 'k'
- Fix a few crashes
- Improve action bar parsing
- Fix skill display flashing just before it fades out
- Fix reforge filter scaling on large GUI scales
- Fix chroma incompatibility with Patcher v1.6.0+ (@My-Name-Is-Jeff)
- Fix Discord RPC coins balance
- Salvage essence GUI doesn't hide when toggled off (@nopothegamer)
- Fix backpack previews not working with skinned backpacks (@nopothegamer)
- Fix various other bugs
- Fix an infinite loop that occurs in backpack caching in certain situations
- Fix reforge filter showing on advanced reforge menus
- Improve performance of inventory type detection and backpack caching
- Fix crash when purse value matches an empty String
- Fix some features still running when disabled
  - Dragon tracker
  - Slayer tracker
  - Rain timer
  - Fetchur display
- Fix crash due to pressing keys on file loading error screen
- Fix crashes due to missing online data checks
- Fix chroma methods running when player is not on Skyblock
- Fix crash due to logger thread safety on splash screen
- Preliminary fix for map offset (does not work in all cases) (@My-Name-Is-Jeff)
- Fix the dungeons check (@My-Name-Is-Jeff)
- Fix crash if shader didn't load (@My-Name-Is-Jeff)
- Fix game freeze when loading data files gets stuck
- Fix color code symbol showing in spirit sceptre display (@nopothegamer)
- Fix Salvage essence regex not detecting a number with more than one digit (@iHDeveloper)
- Fix string not found error spam
- Fix leather backpack opening sound conflicting with default Skyblock backpack opening sound
- Fix some warnings
- Fix issue causing users in China to be unable to use the mod
- Fix Crystal Hollows and Forge warps not being clickable for non-MVP+ players despite being unlocked (#609)
- Fix dungeon map markers being offset
- Data downloading improvements
  - Increase timeouts for requests
  - Retry requests twice before failing
  - Use Crowdin CDN for localized strings
  - Don't download online strings for English
  - Add root cause message to LoadingException
  - Add error message in chat for failed requests when player joins Skyblock
  - Fix delayed flag change after changing language
- Fix health, defense, and mana for the number separator update (@appable0)

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`cd4f32c651f4b67555281ad31091e70ffe699d829ec310869b5eb35c7bb64825`

---

# Beta v1.7.0-beta.3

## Bug Fixes
- Fix Crystal Hollows and Forge warps not being clickable for non-MVP+ players despite being unlocked (#609)
- Fix dungeon map markers being offset
- Data downloading improvements
  - Increase timeouts for requests
  - Retry requests twice before failing
  - Use Crowdin CDN for localized strings
  - Don't download online strings for English
  - Add root cause message to LoadingException
  - Add error message in chat for failed requests when player joins Skyblock
  - Fix delayed flag change after changing language

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`ea35e64fe28e9400358d0e820e05af72d2f1514bcdb93b15678b3e3aa57421aa`

---

# Beta v1.7.0-beta.2 build 7042

## Bug Fixes
- Fix issue causing users in China to be unable to use the mod

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`95815a58314be028d55dfbcb52caeb0bad9ffeb7a7cf3d63ce91b75ec668c863`

---

# Beta v1.7.0-beta.2

## New Features
- Add error screen when an essential file fails to load
- Asynchronous data file fetching

## Changes
- Separate the salvage and collected essences counter to avoid conflicts in the future (@iHDeveloper)
- Reduce amount of copy-pasted stuff in DataUtils
- Load config and data files in pre-init instead of post
- Change default developer mode key to Lmenu for macOS (@RayDeeUx)
- Make dev mode setting persist across restarts
- Add dev mode toggle in general settings
- Separate show Skyblock item ID feature from dev mode
- Add a toggle for leather backpack opening sound
- Name loggers by fully qualified class names to enable filtering
- Cut down on unnecessary logger instantiations
- Adjust a few error messages
- Remove ServerGuiConsole appender from log config since we don't need it

## Bug Fixes
- Fix some features still running when disabled
  - Dragon tracker
  - Slayer tracker
  - Rain timer
  - Fetchur display
- Fix crash due to pressing keys on file loading error screen
- Fix crashes due to missing online data checks
- Fix chroma methods running when player is not on Skyblock
- Fix crash due to logger thread safety on splash screen
- Preliminary fix for map offset (does not work in all cases) (@My-Name-Is-Jeff)
- Fix the dungeons check (@My-Name-Is-Jeff)
- Fix crash if shader didn't load (@My-Name-Is-Jeff)
- Fix game freeze when loading data files gets stuck
- Fix color code symbol showing in spirit sceptre display (@nopothegamer)
- Fix Salvage essence regex not detecting a number with more than one digit (@iHDeveloper)
- Fix string not found error spam
- Fix leather backpack opening sound conflicting with default Skyblock backpack opening sound
- Fix some warnings

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`d7972de26b8bf219921f2cca4c33d9ea89f9b21f4cc2577b6fd233bb422290ed`

---

# Beta v1.7.0-beta.1 build 6934

This late night build fixes a freeze issue discovered by @Shy#9999. Thank you for reporting it!

## Bug Fixes
- Fix an infinite loop that occurs in backpack caching in certain situations
- Fix reforge filter showing on advanced reforge menus
- Improve performance of inventory type detection and backpack caching
- Fix crash when purse value matches an empty String

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`5edaf4cba56654ad25454b8d17b8a9238ad7925ee797b506e08b8a1e4a82768e`

---

# Beta v1.7.0-beta.1

Hi everyone, this beta adds some new features and fixes some long-standing issues.

## New Features
- Bal Boss spawn alert (@nopothegamer)
- Brood Mother spawn alert (@TimoLob)
- Auction outbid alert (@skycatminepokie)
- Jacob's Farming Contest timer (@IRONM00N)
- Spirit Sceptre/Wither Blade damage display (@RobotHanzo)
- Hide players at hub spawn point (@RobotHanzo)
- Reset zealot counter command

## Changes
- Remove API features temporarily due to Slothpixel no longer being able to handle our requests
- Add a switch to turn off replacing Roman Numerals in item names to cover an edge case where items with custom names may appear to have Roman numerals when it isn't intended
- Add new warp locations to fancy warp menu (@nopothegamer)
- Change tab effect display to be disabled by default (@nopothegamer)
- Re-arrange some deep caverns warp locations so they fit better (@nopothegamer)
- Add Smite VII to slayer tracker
- Remove underline from dungeon secrets display
- Remove patreon button
- Add bits option to Discord RPC
- Add new Skyblock locations (@nopothegamer)
- Update translations

## Bug Fixes
- Make drill fuel bar work with new drills (@nopothegamer)
- Fix Fetchur item display (@nopothegamer)
- Fix skill xp display for xp ending in 'k'
- Fix a few crashes
- Improve action bar parsing
- Fix skill display flashing just before it fades out
- Fix reforge filter scaling on large GUI scales
- Fix chroma incompatibility with Patcher v1.6.0+ (@My-Name-Is-Jeff)
- Fix Discord RPC coins balance
- Salvage essence GUI doesn't hide when toggled off (@nopothegamer)
- Fix backpack previews not working with skinned backpacks (@nopothegamer)
- Fix various other bugs

## Known Issues
- Slayer tracker doesn't work with drops that go into slayer sack
- API-related features don't work

## Credits
Thank you to everyone who contributed new features and fixes to this release! Thank you @nopothegamer for merging everything and helping me fix bugs as well as @ImRodry for managing translations!

## SHA-256 Hash
Please see [How to Verify the File Hash](/How-to-Verify-the-File-Hash) for more details.
`0323477e263c97dd2e2b4142bd36cb434c022c16e8bb7855bb139ee03baa49c4`