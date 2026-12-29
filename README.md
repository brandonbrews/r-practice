# R Practice

A small practice page for /r/ sounds: pick a word position (beginning, middle, end), hear a model, record yourself, play it back, then a grown-up rates it. Progress is saved in the browser only; recordings are never saved or uploaded.

Three levels: **Words**, **Phrases** (rotating carrier phrases like "I see a ___"), and **Sentences** (every R is highlighted). The progress table tracks each level separately.

**Space Bucks:** each finished round credits Bowden in the family Space Bucks sheet (10 per finished round, up to 30 a day), shows a celebration screen, and adds an "R Practice" row to the Log tab. Change the amounts or the kid in the `BUCKS` line near the top of the script. This only works from the GitHub Pages address, since the Sheets proxy only answers the family's own pages. It also needs the family PIN: open the family dashboard once on the device and enter it there, and this page uses the same saved PIN.

Edit the `WORDS` and `SENT` lists at the top of the script in `index.html` to match the speech therapist's target words.

Host with GitHub Pages: Settings > Pages > Deploy from branch > main / root.

## Sound mirror

A live picture of the voice, like the [staRt](https://bitslabstart.com/) app. It draws the shape of the sound (an LPC spectrum) and marks the first three formants. A good R pulls the 3rd bump (F3) down toward the 2nd; when it crosses the dashed line into the green **R zone** the curve turns green, and holding it fills the meter. A dashed **target curve** shows where the three bumps of a good R should sit for the chosen speaker, with a 🎯 ring on the 3rd. A **stoplight** next to the mirror shows green when F3 is in the R zone, yellow when it is close (up to 18% above the line; change `YELLOW` in the script), and red when it is further right.

Each try is scored on its **best R moment**: the lowest F3 that holds for about a tenth of a second. The R is a small part of a word and the vowels around it have a high F3, so an average over the word would be red even for a perfect R. While recording, the light only shows yellow or green; the result and one tip appear when the recording stops. The CSV has the best moment (`best_f3_hz`), its color (`light`), and the whole-word median (`f3_hz`). Rows without a `best_f3_hz` were scored the old way, on the median.

Grown-up settings: speaker preset for the R zone line (child 5–9 is 2800 Hz; pick the preset for whoever is talking), a slider to make it harder, mic sensitivity, and "show mirror" (every word, every other word, off) so the visual help can fade as the R gets steady. Works in Chrome, Edge and Safari; use a quiet room.

## Keeping it fun

Daily goal bar (2 rounds a day, plus a 3rd bonus round), day streak, a star for every "good R" rating, and a sticker book with a new sticker for every finished round. A "Tips for grown-ups" section on the page sums up the practice principles.

## Practice timer and stoplight tally

The bar at the top shows this session's practice time, number of tries, and how many tries came out 🟢 green, 🟡 yellow and 🔴 red on the stoplight, plus today's totals. The timer only runs while the page is open and something happened in the last 90 seconds (a tap or voice on the mirror), so breaks don't count. A session carries over a reload; a new one starts after 30 minutes away or with **New session**. The round summary lists the round's greens and yellows.
