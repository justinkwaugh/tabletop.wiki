# Tabletop - An open source board game website


## TODO List (In no particular order):

### Ops / API
- Rate Limiting
- Caching / ETags for various requests
- Users are being created with UUID not nanoid in some cases
- Container startup time investigation

### Dev
- Make tests work and write some
- Rename "Hydrated" stuff to something not stupid
- Build more generic graph tools for maps so that it's not duplicated and messy code

### Site
- Username realtime check when creating / editing username
- Username typeahead when creating / editing game
- Logout should cancel network requests in progress or at least ignore the responses
- Email notifications beyond initial invite
- Don't listen for realtime updates when game is over
- Bug with editing game players
- Show winner in finished game card
- Visual turn indication in tab (color change / icon / etc.)
- Add "new version - please refresh" banner or toast
- Single SSE Connection instead of two
- Last Action says "in a moment" sometimes on game card
- Discord interaction responses need to be ephemeral
- Show current player on game card
- Allow account deletion



### Fresh Fish
- Two click expropriation preview / commit on mobile

### General Games
- Reload game state / actions on inconsistency detection (missed notification etc.)
- Ensure local and remote action application to state does not interleave
- Basic Undo up to last revealed info on your turn
- Group vote for undo to anywhere
- Click on history item to jump to it
- Game end notification
- Preferred color
- Abandon games
- Call games
- Create game not setting active players on game, only state




















