# 庖丁 · 层次分析练习

A gamified practice web app for 层次分析 (IC analysis) of Chinese and English sentences, built for the linguistics module (3-4 语法学) of a Singapore JC H2 Translation course.

> 依乎天理，批大郤，导大窾，因其固然。——《庄子·养生主》
> Find the natural joints of a sentence and cut there.

## What students do

| Area | What happens |
|---|---|
| **练习** | Tap the gap between words to cut, pick the relation, confirm. The diagram builds layer by layer in the same bracket-and-label format as the answer keys. Feedback is given at every layer: wrong cut position, missing cut, cut too deep, or right cut with the wrong relation (with a 小窍门 from 《五大基本语法关系》). After two misses, students can reveal the answer. |
| **概念卡** | 13 cards: IC basics, house cutting rules, the five relations plus 连动 / 介宾 / 方位 / 数量, and Chinese–English contrast. Each has worked diagrams and a 2-question check. |
| **辨析挑战** | Timed boss round (6 items, 4 min): same words, different structures (狐狸狡猾 vs 狐狸的狡猾, 进口汽车, 咬死了猎人的狗…). Combos and a time bonus. |
| **错题本** | Any sentence finished with a mistake, hint or reveal lands here. It is cleared by a clean redo. |
| **为你推荐** | Tracks each student's first-try accuracy per relation (last 20 cuts each) and the pairs they confuse. Builds a 5-sentence round from the bank that targets weak relations, at a difficulty just above what they last completed cleanly. Mastery bars and top confusions show on 我的. |
| **Targeted feedback** | Wrong cut: names the unit that was cut into, the layer where that cut actually belongs, and why the student's piece is not a valid constituent. Wrong relation: runs the chosen relation's test on the actual words (e.g. 「我了不认识……」 for 述宾); on a second miss, it explains the real relationship. |
| **学习记录 PDF** | 我的 → 生成学习记录 PDF: students enter name and class and choose a range (all / last 7 days / since last export). The PDF has a 老师速览 summary, accuracy per relation, error types, common confusions, and every attempt with the student's cuts and relations next to the correct answer. On phones it opens the share sheet (email, Teams, WhatsApp); otherwise it downloads. The PDF tools load from cdnjs the first time, then work offline. |
| **句意** | Every sentence shows its meaning in the other language (English under Chinese sentences, Chinese under English ones), with a reminder that the cut still follows the sentence's own structure. For ambiguous items the meaning pins down the intended reading. |
| **问老师** | Button in the header, under feedback, and on the completion card. It sends the student's question with their name and class, the sentence, the layer, every attempt, the correct answer, the feedback they saw, and a screenshot, all to your Google Sheet. Setup: [`apps-script/README-问老师.md`](apps-script/README-问老师.md). Hidden until `askUrl` is set in `data/config.js`. Questions typed offline are sent when the phone reconnects. |
| **Gamification** | XP and five levels from 庖丁解牛 (学徒 → 族庖 → 良庖 → 庖丁 → 游刃有余), a daily goal of 5 sentences, a streak, 9 badges, and per-sentence verdicts (刀刃若新 / 良庖之刀 / 族庖之刀). |

Progress (XP, mistakes, mastery) is kept in each student's browser (`localStorage`). Clearing browser data resets it.

**Personal data (PDPA).** When `askUrl` is set in `data/config.js` (as it is on the live site), students enter their name and class on first use, and the app sends these to the teacher's Google Sheet:
- name, class and a random device ID;
- practice activity: each sentence attempted, first-try accuracy and the relations confused, concept cards collected, challenge scores, PDF reports made, and the days the app was opened;
- anything sent through 问老师: the question, the attempts on that sentence and, if the student leaves the box ticked, a screenshot of the screen.

The sign-in screen tells students this. Only the H2 Translation teaching team can open the Sheet, and records are deleted once the cohort finishes the course (end of JC2). The 学习记录 PDF is made on the student's own device and leaves it only if the student shares it. With `askUrl` empty, nothing leaves the device.

## Deploy on GitHub Pages (about 5 minutes)

1. Create a new **public** repository on GitHub, e.g. `paoding`.
2. Upload every file in this folder (keep the folder structure: `index.html`, `css/`, `js/`, `data/`, `icons/`, `manifest.webmanifest`, `sw.js`). You can drag the whole folder onto the "Add file → Upload files" page.
3. Go to **Settings → Pages**, set *Source* to "Deploy from a branch", choose `main` and `/ (root)`, then save.
4. After a minute the app is live at `https://<your-username>.github.io/paoding/`. Share that link or a QR code.
5. On phones: Safari → Share → **Add to Home Screen** (iOS), or Chrome → ⋮ → **Install app** (Android). It then opens full-screen and works offline.

## Editing the question bank

All questions live in **`data/bank.js`**. Concept cards live in **`data/concepts.js`**. No build step is needed: edit, commit, done.

**After changing any file, also change `VERSION` at the top of `sw.js`** (e.g. to today's date). Installed copies on students' phones then fetch the update.

### Notation

```
[述宾 学习 汉语]                         relation first, words separated by spaces
[主谓 他 [述补 长^得 [述宾 像 [定中 他 爸]]]]   brackets nest; ^ marks a grey particle that is never cut
[定中 [述宾 咬死^了 猎人]^的 狗]             ^的 after a bracket: particle belongs to the block on its left
[并列 loudly and^ merrily]                and^ / 和^ / that^ / whom^: particle attaches to the RIGHT
[定中* [定中 The boy] [介宾 with [定中 red shorts]]]   * = head first → labels 中｜定 / 中｜状
```

Relations: `主谓 述宾 述补 定中 状中 并列 连动 介宾 方位 数量` (aliases accepted: 动宾 联合 连谓 中补).

House conventions encoded (taken from the answer keys):

- 兼语句 is cut as 述宾 + 主谓: `[述宾 叫 [主谓 他 来]]`.
- 能愿动词 take a 宾语: `[述宾 敢 [述宾 肯定 …]]`.
- 数量词 is always cut to 数｜量.
- The English object complement is labelled 述｜补.
- In 并列, the conjunction goes with the second conjunct.

**Use the built-in 教师工具 (我的 → 教师工具)**: type a tree, see the diagram, catch format errors, and copy a ready-made line for `bank.js`.

Item fields: `id` (unique), `lang` (`zh` / `en`), `tree`, and optionally `hint` (提示 button), `note` (shown after completion), `gloss` (meaning, for the 辨析 round), `src`, `key: true` (from a marked answer key), `review: true` (analysed by Claude; please vet).

## Files

```
index.html             app shell
css/app.css            styles (light + dark)
js/app.js              engine: parser, cutter, feedback, XP, badges, views
data/bank.js           question bank   ← edit this
data/concepts.js       concept cards   ← and this
data/config.js         问老师 Sheet URL
apps-script/           Google Apps Script for 问老师 + setup guide
manifest.webmanifest   install-to-home-screen metadata
sw.js                  offline cache (bump VERSION after edits)
icons/                 app icons
```
