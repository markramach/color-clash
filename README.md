# Color Clash 🎉

A colorful match-the-card game for kids. Play against computer animal friends, or online with family on your own devices.

**Play:** https://markramach.github.io/color-clash/

## How to play
- Get rid of all your cards to win!
- Match the **color** or the **number/picture** on top of the pile.
- Can't match? Tap the **Draw** pile.
- **⊘ Skip**: next player misses a turn · **⇄ Reverse**: change direction · **+2**: next player picks up 2
- **🌈 Wild**: pick the color · **+4 Wild**: pick the color and the next player picks up 4

## Playing online
1. One person taps **📡 Host an online game** and shares the 4-letter room code (or the link).
2. Everyone else taps **🔗 Join an online game** and types the code.
3. The host can add computer friends (up to 6 players), then taps **Start game!**

The host's device runs the game and the other devices connect to it directly (peer-to-peer via the free [PeerJS](https://peerjs.com/) service), so no server is needed. If someone drops out for 20 seconds, a computer player takes over their seat. Some school or office networks block peer-to-peer connections.

## Hosting
It's a single `index.html`, served by GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/ (root)`).
