# Bütçe Pusulam · Budgetkompass

A personal budget planner that answers one question: how much can I still spend this week? The interface is available in Turkish and German.

## Why

A monthly budget does not help much in front of a shelf. This app subtracts income, fixed costs and the savings goal first and then shows what is left for the week.

## Features

- Overview with the remaining amount for the month and the week
- Weekly limit, calculated automatically or set by hand
- Check before buying: does this amount still fit the weekly and monthly limit?
- Expenses by category, recurring costs and a savings goal
- Backup as a file

## Decisions

- **Weekly view first:** the automatic limit is (net income − fixed costs − savings) × 12 ÷ 52.
- **Data stays on the device:** everything is stored in the browser. There is no account and no server.
- **Friendly wording:** the app points out when a limit is exceeded, without blaming the user.

## Run it locally

```bash
python3 -m http.server 8000
```

Open http://127.0.0.1:8000. Everything is in `index.html`.
