# Duel for Cardia — online table

A fan-made digital table for playing *Duel for Cardia* (Hans im Glück) with a copy you own.

- **Against the computer**: plays entirely in your browser.
- **Live against a friend**: press "Start a live game" and send the join link (`…/?join=CODE`). Players connect browser-to-browser through PeerJS; nothing is stored on a server. Both players need the page open at the same time. The host's browser saves the game so it can be resumed.
- **Card photos**: under "Card photos", add photos of your own cards. They are kept in your browser (IndexedDB) and sent directly to your opponent during a live game. They are never uploaded to this repository or to the website, so keep them out of this repo.

The whole site is one file, `index.html`, with no build step.

Rules engine: the game is replayed from a list of actions, so both players always see the same state. Card wording is paraphrased; check it against your physical cards.
