# 🧱 Brick Blast: Rainbow Rush

A colourful, soothing brick-breaker built with plain HTML5 Canvas and Web Audio. **One file, zero dependencies, no build step.** Just open `index.html` in any modern browser.

![Gameplay](screenshot.png)

## ✨ Features
- **40 levels** with star ratings (3★ = no life lost). Progress is saved in your browser.
- **13 power-ups:** Multi-ball, Wide paddle, Laser, Fireball, Mega ball, Slow ball, Sticky paddle, Shield, Extra life, Storm, Score ×2. Bad ones: Shrink and Fast ball.
- **5 brick types:** normal, tough (2–3 hits), steel (indestructible), explosive (chain blast), gold (always drops a power-up).
- **Santa's flowerpot 🎅:** Santa pops out of a top brick and throws a gamla at your paddle. Smash it with the ball or laser for a free power-up. If it hits you, the paddle is stunned for 1.5s.
- **Soothing audio:** pentatonic combo melodies, soft chimes and a quiet ambient pad that shifts with each level.
- **Satisfying juice:** glowing particles, shockwave rings, paddle recoil, bricks that cascade in and bounce when hit.
- **Unlockable themes:** Rainbow Rush, Sakura Twilight (12★), Deep Ocean (30★), Northern Lights (54★).
- **Flow state:** at a 10+ combo the glow brightens and good power-ups drift toward your paddle.
- **Zen Mode ☮:** infinite lives, no bad power-ups, no Santa.
- **Daily Level 📅:** a new date-seeded level every day, with a streak counter.
- **Fair play:** bad power-ups have a dark pulsing aura and wobble, and last-brick assist prevents endless loops.

## 🎮 Controls
| Action | Input |
|---|---|
| Move | Mouse / touch drag, or ← → / A D |
| Launch ball & shoot laser | Click, tap, or Space |
| Pause | P / Esc |
| Mute | M |

## 🚀 Run
1. Download or clone the repo.
2. Open `index.html` in your browser.

To play online, enable **GitHub Pages**: Settings → Pages → Deploy from branch → `main` / root.

## 💾 Saved data
Progress, stars and high score are stored in `localStorage` (`brick-blast-save-v1`). Settings and theme are stored separately.

## 🛠 Tech
Vanilla JavaScript, Canvas 2D and the Web Audio API. All sounds are generated procedurally and there are no external assets.

## 📄 Design
See [`BLUEPRINT.md`](BLUEPRINT.md) for the original design doc.
