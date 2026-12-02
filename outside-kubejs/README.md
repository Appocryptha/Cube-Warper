# Files that go outside `kubejs/`

This repository is the pack's `kubejs/` folder, but the quest book and the ritual book live elsewhere in the pack.
The game does not read this folder: copy its **contents into the pack root** (the folder that holds `config/`,
`kubejs/`, `patchouli_books/`) and allow overwriting. Then this folder can be deleted from `kubejs/`.

| File | What changes |
|---|---|
| `config/ftbquests/quests/chapters/*.snbt` (8 chapters) | every `title`, `subtitle` and `description` line holds a lang key such as `"{cwq.498E60F53CA8DC47.title}"` instead of the English text. Tasks, rewards, IDs, positions and dependencies are byte-for-byte the same as in Cube Warper 1.15. |
| `patchouli_books/ritual_circle/book.json` | `"i18n": true` added; `name` and `landing_text` are lang keys (`cubewarper_books.ritual_circle.*`). |
| `patchouli_books/ritual_circle/uk_ua/` | new: Ukrainian pages of the ritual book. |

The texts themselves are in this repository:
- `assets/cubewarper_quests/lang/en_us.json` - the original English quest texts, so English looks exactly as before;
- `assets/cubewarper_quests/lang/uk_ua.json` - the Ukrainian quest texts;
- `assets/cubewarper_books/lang/` - the ritual book title.

## Check in game
Options → Language → English: quests and the ritual book look exactly as before. Українська: they are in Ukrainian.
A raw key like `{cwq.….title}` in a quest means the client is missing `kubejs/assets/cubewarper_quests/lang/`.

## Editing quests later
Quest text now lives in the lang files. To change an existing text, edit its key in
`assets/cubewarper_quests/lang/en_us.json`. Text written in the in-game quest editor is stored as plain English and
works as before, but it is shown in English in every language; send the changed `.snbt` files to mikroarhitektura
and the new text will be turned into keys and translated (existing keys are tied to quest IDs and are kept).

Server pack: the server sends quest files to players, so it needs the new `config/ftbquests/quests/`.
