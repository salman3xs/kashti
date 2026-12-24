# Kashti

A 2D paper boat game steered by blowing into the phone microphone. Static site: serve this folder over HTTPS (the mic needs it). No build step.

## 1v1 duel

Two phones, best of 5. Phones find each other by a 4-letter code through the free PeerJS server, then play directly over WebRTC. The player who creates the game runs the match. `peerjs.min.js` is PeerJS 1.5.4 (MIT).
