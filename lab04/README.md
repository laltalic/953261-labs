# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Chayisara Puntana |
| **Nickname** | Jane |
| **Student ID** | 692115011 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| _add one row for each of your routes_ | |
| `GET /` (and files in `public/`) | 200, serves `index.html`, `style.css`, `main.js`, and `try.html` |
| `GET /api/shop` | 200, the shop object |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only menu items in that category |
| `GET /api/menu/:id` | 200, one menu item; 404 `{ error: "No menu item with id ..." }` if not found |
| `POST /api/orders` | 201, the new order (`total` calculated by the server); 400 `{ error }` if unknown item or `qty` is not a whole number of 1 or more |
| `GET /api/orders` | 200, array of all orders |
| `DELETE /api/orders/:id` | 204, no body if deleted; 404 `{ error }` if order id is not found |
| Any other `/api` route | 404 `{ error: "No route <METHOD> <URL>" }` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
400 is for when someone sends bad input, like a quantity of 0 or an item that isn't on the menu, while 404 means the route or item just isn't there. My orders disappear every time the server restarts because they're only saved in memory right now instead of a database.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
I used Gemini to explain the Lab 4 instructions step by step. I ran, tested, and checked the code myself.