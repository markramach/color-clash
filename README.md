# Color Clash 🎉

A fast match-the-card game. Play against bots, or online with friends on your own devices.

**Play:** https://markramach.github.io/color-clash/

## How to play
- Get rid of all your cards to win!
- Match the **color** or the **number/picture** on top of the pile.
- Can't match? Tap the **Draw** pile.
- **⊘ Skip**: next player misses a turn · **⇄ Reverse**: change direction · **+2**: next player picks up 2
- **✦ Wild**: pick the color · **+4 Wild**: pick the color and the next player picks up 4

## Themes
Tap **Theme** to switch between Classic, Galaxy, Moonlight, Synthwave, Dragonfire, Wizard School, Undead and Pirate. It only changes your own screen.

## House rules (optional, chosen by the host)
- **Stacking**: hit with a +2? Stack a +2 or +4 to pass it on. Can't stack? Take the whole pile-up.
- **Last card**: down to 2 cards? Hit **Last card!** before you play, or draw 2.

## Playing online
1. One person taps **Host online game** and shares the 4-letter room code (or the link).
2. Everyone else taps **Join with code** and types the code.
3. The host can add bots (up to 6 players), picks the house rules, then taps **Start game**.

The host's device runs the game and the other devices connect to it directly (peer-to-peer via the free [PeerJS](https://peerjs.com/) service), so no server is needed. If someone drops out for 20 seconds, a bot takes over their seat. Some school or office networks block peer-to-peer connections.

## Hosting
It's a single `index.html`, served by GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/ (root)`).
