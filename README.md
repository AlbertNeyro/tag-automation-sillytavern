# Tag Automation for SillyTavern

AI-powered batch tagging and creator-metadata cleanup for SillyTavern character cards.

## Features
- Select multiple characters with library search and select-visible controls.
- Analyze selected cards sequentially using SillyTavern's active Main API and Connection Profile.
- Review tag suggestions per character; existing tags are preselected.
- Apply checked suggestions to all selected cards, without duplicates.
- Remove all top-level tags from selected cards.
- Clear embedded tags, character version, and creator notes in bulk while preserving creator name.
- Inline progress and errors; no popups, toast notifications, or confirmation dialogs.
- Configure maximum tags (1–50), response budget, and additional AI instructions.
- Generate 1–20 alternate greetings using a shared, editable main greeting prompt, an optional shared scenario, and a separate additional prompt for every greeting. Choose to generate wholly from scratch (excluding the existing first message) or use the existing first message as a reference while creating a genuinely new opening. Each individual prompt complements the main prompt rather than replacing it.
- Edit and review generated greetings before saving them to the character card's `data.alternate_greetings` field. Saving appends new greetings to existing alternate greetings instead of replacing them.

## Installation
In SillyTavern, open Extensions → Download Extensions & Assets → Install extension, then enter:

https://github.com/AlbertNeyro/tag-automation-sillytavern

Alternatively clone into SillyTavern/data/<user>/extensions/tag-automation-sillytavern and refresh.

## Usage
1. Configure a connected Main API model in API Connections and activate the desired Connection Profile.
2. Open Tag Automation and select characters directly in its library list. Search filters the list; Select visible selects the filtered results and Clear selection resets it. You do not need to open a character card or switch the active chat. The extension loads each selected card's full data from SillyTavern before generation and saving.
3. Generate suggestions for selected characters. Requests run sequentially.
4. Review each card's suggestions and approve only the changes you want to apply.
5. For alternate greetings, select exactly one character, set the greeting count and generation mode, optionally add a shared scenario, edit the main greeting prompt, add complementary instructions for each individual greeting, generate, review or edit the results, and save the greetings to that character.
6. Apply approved metadata changes or choose metadata fields to clean.

## Metadata behavior
The cleanup action clears data.tags, data.character_version, and/or data.creator_notes. It never changes data.creator. Destructive bulk actions have no confirmation dialog; verify the selection before running them.

## Notes
AI analysis requires SillyTavern's generateRaw() support and a connected Main API. The extension stores no separate API credentials. Back up character cards before destructive bulk operations.

## License
MIT. See LICENSE.