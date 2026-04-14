# expense-splitter

Group expense splitter — add people, log expenses with flexible split options, and get the minimal list of who pays whom. No sign-up, no server, no install. Works entirely in the browser.

**Live demo:** https://owen-alderson.github.io/expense-splitter

## Features

- **Add people** — build your group, remove anyone not yet in an expense
- **Three split modes:**
  - Equal among everyone
  - Equal among selected people (e.g. only some people shared that Uber)
  - Custom amounts (e.g. someone ordered more)
- **Currency selector** — USD, EUR, GBP, JPY
- **Live balances** — see who's up and who's down as you add expenses
- **Minimal settlement** — calculates the fewest transactions needed to settle all debts (greedy debt simplification algorithm)
- **Delete expenses** — remove any entry and balances update instantly
- No backend, no data stored anywhere — everything lives in the browser tab

## How to use

1. Add everyone in your group
2. Log each expense: description, amount, who paid, and how to split it
3. Check the **Settle Up** section for the minimal payment list

## Run locally

Just open `index.html` in a browser — no server or install needed.

```bash
git clone https://github.com/owen-alderson/expense-splitter.git
cd expense-splitter
open index.html   # Mac
```

Or deploy to GitHub Pages for a shareable link (see below).

## Deploy to GitHub Pages

1. Go to your repo → Settings → Pages
2. Source: Deploy from branch → `main` → `/ (root)`
3. Save — your app is live at `https://owen-alderson.github.io/expense-splitter`
