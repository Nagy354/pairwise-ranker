# Pairwise Ranker

Rank anything by picking between two items at a time.

**Use it:** https://nagy354.github.io/pairwise-ranker/

Built December 2026.

## How it works

1. Paste your list, one item per line. Bullets like `- ` or `1.` are removed, and blank lines and duplicates are skipped.
2. For each matchup, pick the one that ranks higher.
3. Get a numbered ranking you can copy.

It uses binary insertion sort, so each new item is placed by halving the ranking so far. 20 items take about 60–70 choices instead of comparing all 190 pairs.

## Features

- **Keyboard:** ← / 1 for left, → / 2 for right, = for "about equal", Backspace to undo
- **Ties:** "About equal" places items side by side with the same rank
- **Undo:** step back as many matchups as you like
- **Saved progress:** your list and answers stay in your browser, so you can close the tab and continue later
- **Copy:** copy the finished ranking as a numbered list

A single `index.html` with no dependencies.
