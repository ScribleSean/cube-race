# Cube race

A live 1v1 Rubik's cube race in the browser. Two players open the same room, get the same 3x3 scramble each round, and solve on their own timers. First to 3 round wins.

Play: https://scriblesean.github.io/cube-race/

Start a race and send the link. Hold the timer to arm it, release to start, tap to stop; a short tap first starts 15 s of inspection.

## Network

The two browsers link directly over WebRTC (PeerJS, MIT, in `vendor/`). PeerJS's public server is used to find the other player by room code, and Google's STUN server to find each browser's public address. When a direct link can't be made, the link may be relayed through Cloudflare's TURN service. Times and the score go only between the two browsers. Names and the match are kept in the browser's local storage.
