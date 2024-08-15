### Tabletop - An open source board game website


TODO List (In no particular order):
- Rate Limiting
- Make tests work and write some
- Username realtime check when creating / editing username
- Username typeahead when creating / editing game
- Reload game state / actions on inconsistency detection (missed notification etc.)
- Logout should cancel network requests in progress or at least ignore the responses
- Email notifications beyond initial invite
- Rename "Hydrated" stuff to something not stupid
- Ensure local and remote action application to state does not interleave
- Caching / ETags for various requests
- Don't listen for realtime updates when game is over
- Users are being created with UUID not nanoid in some cases
- Bug with editing game players
- Show winner in finished game card
- Two click expropriation preview / commit on mobile
- Visual turn indication in tab (color change / icon / etc.)
- Basic Undo up to last revealed info on your turn
- Group vote for undo to anywhere
- Click on history item to jump to it
- Build more generic graph tools for maps so that it's not duplicated and messy code
- Add "new version - please refresh" banner or toast
- Container startup time investigation





