# Vayra update

- Added 20 original TYT Turkish questions to YKS bank.
- Removed the 12-game limit from mixed mode; the practical selection limit is 200.
- Added new themed presets (Friends Night, Film/TV, Science, Music, Sports, Speed, Word, Turkish, Pop Culture).
- Styled Tabu cards with card-like typography, forbidden-word tiles and warm colors.
- Removed pointer-leave auto-stop from Fill Vessel and kept pointer-up/cancel handling, to avoid premature submit on touch screens.
- Added minimum player-count checks: Codenames 4, Werewolf 5, Imposter 4.
- Added content/syntax validation checks.

Socket-based live multiplayer integration tests were not run in this environment because installing Socket.IO dependencies timed out. The validation tests are static/content checks and are not proof of live multiplayer operation.
