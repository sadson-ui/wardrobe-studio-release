Wardrobe Studio — User Guide

Wardrobe Studio captures the appearance data of players you inspect in Guild Wars 2. You can save looks locally, review them later, and copy wardrobe codes to share in chat.

## Open Wardrobe Studio

Load or enable Wardrobe Studio in Nexus. Capturing runs in the background while the addon is loaded; its window does not need to be open.

Open the main window with the Wardrobe Studio Quick Access icon, its Nexus main-window shortcut, or your assigned keybind. Keybinds can be changed in Nexus **Keybinds**.

The main window has three views:

- The template manager lists saved looks
- **Inspect** shows the most recently inspected look and its appearance data
- **Settings** opens the addon options. Press it again to return to the template manager

<img src="https://github.com/sadson-ui/wardrobe-studio-release/blob/main/pngs/WardrobeStudio_Templates.png">

## Capture and save a look

1. Make sure Wardrobe Studio is loaded in Nexus
2. Select a player in Guild Wars 2 and inspect them using the in-game Cosmetic Inspection. The configured inspect keybind can also request an inspection of your current target; you can change it in Nexus
3. Open Wardrobe Studio and select **Inspect** to review the latest capture
4. Below the preview, optionally select the armor class, race, and gender for the look. Enter a template name, if desired, then select **Save template**. The selected details, template code, and any enabled preview image are stored locally

Wardrobe Studio captures the latest inspection while it is loaded, so you can open the addon window after inspecting a player. A later inspection replaces the current unsaved capture; save a look before inspecting someone else if you want to keep it.

The capture includes armor, available dyes, backpack, aquabreather, outfit, and weapon skins when those are present in the inspection data. Hidden or empty slots may appear blank.

The armor class, race, and gender selectors are shown below the preview in **Inspect**. Choose these before saving to store the values with the template. Leaving armor class set to **Unknown** keeps automatic armor-class detection enabled; race and gender remain **Unknown** until selected.

<img src="https://github.com/sadson-ui/wardrobe-studio-release/blob/main/pngs/WardrobeStudio_Inspect_view.png">

## Copy and share a wardrobe code

In **Inspect**, select **Copy GW2 code** to copy the latest look's code to the clipboard. You can paste it into Guild Wars 2 chat. Turn on **Automatically copy generated GW2 code** in Settings if you want new codes copied as soon as they are generated.

You can also select **Copy code** beside any saved template in the template manager.

## Review saved templates

The template manager shows saved templates as cards. Each card can include a preview thumbnail, template name, armor class, race, and gender. Use the controls above the list to:

- Sort by name or armor class
- Filter by armor class, race, and gender. Filters combine, so a template must match every selected filter
- Refresh the list after files have been added or changed outside the addon

Select **Open inspection** on a card to view its saved appearance. That window shows the character preview, armor, backpack, outfit, and available weapons. Its position is saved and restored the next time it opens. Hover a saved thumbnail for about one second to see a larger popup preview. 
Some skins use different dye slots based on race and/or gender.

Select **Delete** and confirm to remove a template and its associated preview image.

## Find an item or dye on the Wiki

In the Cosmetic Inspection detail window, right-click a skin icon or a dye swatch and choose **Search the Guild Wars 2 Wiki**. Dye searches include “Dye” in the query, for example **Walnut Dye**.

<img src="https://github.com/sadson-ui/wardrobe-studio-release/blob/main/pngs/WardrobeStudio_Cosmetic_Inspection.png">

Skin and dye names are looked up using the public Guild Wars 2 API. The name may take a moment to appear after opening a saved inspection. If a name is unavailable, the Wiki search is disabled instead of searching for an unreliable numeric ID. Choose **Retry name lookup** in the right-click menu, then open the menu again once the name has loaded.

## Settings

Open **Settings** in the main window to configure:

- **Show Quick Access icon** and **Show in Nexus context menu**: choose how to open the main window from Nexus
- **Transparency**: adjust the opacity of Wardrobe Studio windows
- **Use custom resize anchor**: keep one selected corner in place when resizing the main window
- **Keep the same window size across all views**: use one size for the manager, Inspect, and Settings views
- **Create Inspect preview image (experimental)**: capture a screenshot with each saved template. The capture trims some screen area above the game's inspection window; it is still a screenshot and can include parts of the surrounding game scene
- **Automatically copy generated GW2 code**: copy each new code to the clipboard
- **Use custom template naming**: build the suggested name from the inspected character name, date, and/or time. Character-name reading is experimental and can fall back to “Inspect” if it cannot read the name


<img src="https://github.com/sadson-ui/wardrobe-studio-release/blob/main/pngs/WardrobeStudio_Settings.png">

## Tips and limitations

- Keep Wardrobe Studio loaded before inspecting if you need to capture a look. The game inspection itself can be opened before the addon window
- If armor class is left as **Unknown** in Inspect, the addon tries to determine it from the armor skins and assigns Light, Medium, or Heavy. If it cannot determine the class reliably, the template remains Unknown. You can also choose the class before saving or change it later on the template card
- Race and gender are not detected automatically. Choose them below the Inspect preview before saving, or assign them later on the template card. They can then be used to filter your collection
- The experimental preview is a cropped game screenshot, not a clean character render. Other interface elements or scene details may remain visible
- Dye channels depend on the selected skin. The detail view uses available skin data to avoid displaying unsupported armor and backpack channels; outfit channel availability may not be specified by the same API data
- A missing skin name or dye name does not prevent copying the wardrobe code. The code stores IDs. Wiki searches require a resolved name; use **Retry name lookup** if one is unavailable
- Nexus may disable Wardrobe Studio after a Guild Wars 2 update until a compatible addon update is available

Wardrobe Studio stores its settings and local data under `addons/WardrobeStudio/`. Skin and outfit icons are downloaded on demand and cached in `addons/WardrobeStudio/SkinIcons/`; the addon does not download the full skin catalog. Icon sizes vary, but are roughly 5 KB each on average. Saved templates, metadata, and preview images are stored in `addons/WardrobeStudio/Templates/`. Preview images are around 500 KB each on average, though their size varies with the captured scene. Deleting a template also deletes its metadata and preview image.
