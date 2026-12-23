# Pairwise Ranker

Rank anything by answering one question a few times: which is better, 1 or 2?

**Use it:** https://nagy354.github.io/pairwise-ranker/

Built December 2026.

![The question screen: two items on a red and a green half, numbered 1 and 2](og-image.jpg)

It's designed as an eye test, because an optician asks exactly the same question. The two choices sit on the red and green halves of a duochrome test, and the finished ranking is a letter chart with number 1 at the top in the biggest letters.

## How it works

1. Paste your list, one item per line. Bullets like `- ` or `1.` are removed, and blank lines and duplicates are skipped.
2. For each question, pick 1 or 2.
3. Get your ranking and copy it.

It uses binary insertion sort, so each new item is placed by halving the ranking so far. 20 items take about 60 to 70 questions, not all 190 pairs.

## Features

- **Keyboard:** 1 or ← for the first, 2 or → for the second, = for "about the same", Backspace to go back
- **Ties:** "About the same" puts two items next to each other with the same rank
- **Go back:** as many questions as you like, even from the finished ranking
- **Saved progress:** your list and answers stay in your browser, so you can close the tab and continue later
- **Copy:** copies the finished ranking as a numbered list

One `index.html` and one font file ([Archivo](https://github.com/Omnibus-Type/Archivo), SIL Open Font License). No build step.
