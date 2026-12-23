# Dragon Snake: Loong Edition

Version 1.3. A Chinese-style snake game: grow from a spirit snake into a loong, catch mythical beasts to gain their powers, and become the Dragon King.

![Dragon Snake: Loong Edition gameplay](screenshot.png)

## Play

**In a browser, on a computer or phone:** https://mahfila.github.io/dragon-snake-1.3/

## Controls

| Action | Keyboard | Phone |
|---|---|---|
| Move | Arrows or WASD | Swipe, tap the board where you want to go, or use the arrow buttons |
| Use a power | 1-7 | Tap the power |
| Pause | P | Pause button |
| Guide | H | Guide button |

On the start screen you can turn the arrow buttons on or off and choose **Speed: relaxed**, which is 20% slower.

## How it works

- Eat the Five Element pearls: Fire 火, Water 水, Metal 金, Earth 土 and Wood 木. Each one gives a different bonus.
- Rocks and beasts show a number. If your Power is at least that number, you smash them. If not, you lose a heart.
- Fill the bar to meet a boss. In a boss fight, every pearl you eat is fired at the boss.
- Beat the boss to grow into the next form: Spirit Snake, Horned Jiao, Young Loong, River Loong, Cloud Loong, Golden Loong and Heavenly Loong.
- Glowing mythical beasts visit for 20 seconds. Eat one to gain its power. Eat the same kind again for more stars and a stronger power.
- Eat all 8 kinds to become the **Dragon King**.

| Beast | Power | Appears from |
|---|---|---|
| Qilin | Dash: charge and smash anything | Level 1 |
| Jade Rabbit | Heal: get a heart back | Level 1 |
| Xiezhi | Gaze: turn beasts to stone | Level 2 |
| Kun Fish | Pull: drag pearls and beasts to you | Level 3 |
| Black Tortoise | Shield: block the next hit | Level 3 |
| Nine-Tailed Fox | Rebirth: come back from death once | Level 4 |
| Vermilion Bird | Fire: burn everything ahead | Level 5 |
| Kui | Storm: thunder strikes everything | Level 6 |

Bosses: Stone Guardian, Scorpion Demon, Nian Beast, Great Peng, Kunlun Ice Spirit and Xiangliu, the nine-headed serpent.

## Files

- `index.html`: the whole game (plain JavaScript and HTML Canvas, no libraries)
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: let people install the game and play offline
