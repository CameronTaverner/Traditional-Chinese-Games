# 文華雅戲 — 華夏十三遊

A responsive, static browser-game arcade inspired by traditional Chinese culture. The homepage contains thirteen games; the original alchemy game is preserved at `code_artifact.html` and launched from the first card.

## Play locally

Open `index.html` in a current desktop or mobile browser. The alchemy game is loaded from the neighboring `code_artifact.html`; keep both files together. Its fullscreen button expands the game canvas; press Esc to return. No build step or package installation is required.

## Publish with GitHub Pages

In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub Pages automatically serves `index.html` at:

https://camerontaverner.github.io/Traditional-Chinese-Games/

After a commit, allow a few minutes for Pages to publish. Check the Pages settings or Actions tab if deployment reports a failure.

## Games

1. 賢者之球 — full uploaded alchemy game
2. 龍舟競渡 — drum-timed alternating strokes, combos, and an advancing rival
3. 月下收燈 — combo lantern-catching with shields and heart-restoring mooncakes
4. 神龍穿雲 — multidirectional flight, rechargeable dash, jade pickups, and shields
5. 水墨點睛 — moving ink spirits, bonus targets, decoys, and a timed survival challenge
6. 雅韻配對 — timed preview-and-match challenge with combo scoring and limited hearts
7. 宮商記音 — five-tone sequence memory with six escalating rounds
8. 九曜守城 — three escalating waves of star-fire and armored captains
9. 圍棋小局 — five-in-a-row against a line-scoring tactical opponent
10. 茶道候湯 — three five-step tea-ceremony sequences
11. 百步穿楊 — moving targets, changing wind, and ten-shot combo scoring
12. 生肖記憶 — three preview-and-match chapters covering all twelve zodiac animals
13. 九霄彈幕 — survive escalating bullet-hell patterns, graze for power, and break the boss formation

Progress is stored locally in the browser via `localStorage`; no account or server is needed.
