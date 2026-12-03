# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Chayisara Puntana |
| **Nickname** | Jane |
| **Student ID** | 692115011 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](lab03/screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: why does `fetch` need `await` twice? What does your page show while it waits, and when it fails?_
`fetch` needs `await` twice because the first waits for the server's response headers and the second waits to parse the response body into JSON, while my page shows "Loading menu..." as it waits and displays a red error message if the request fails.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
Today I use AI tool a lots because I have problem on why my lab03 starter files doesn't show on GitHub and I cannot use git push but rightnow I had fixed, And I using AI to help me explain new function I am very confused.
