# Report, lab 30

**Name: Sobar Danil**
**Group: PO 25-Z**

## Links

- My `web` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab30-Danil-ai-sys/pull/1
- My page on Render: `https://danil-lab34-api.onrender.com/web/`

## In the browser

| # | What | What you saw |
|---|---|---|
| 1 | Log in: the status of `token` in **Network** | 200 |
| 2 | Wrong password: the message on the page | 401: Wrong name or password |
| 3 | An item titled `<b>hi</b>`: how does it look in the list? | As plain text `<b>hi</b>`, not bold |
| 4 | Two windows on one item: "Watching now" | Watching now: 2 |
| 5 | Live Server page before part E: the Console error, first 10 words | Access to fetch at 'http://127.0.0.1:8000/api/v1/users' from origin 'http://127.0.0.1:5500' has been |
| 6 | After part E: the method of the request just before the GET of your items list | OPTIONS |
| 7 | On your phone: did an action from the computer appear? | Yes, it appeared at once |

## Questions

Why does the page send the history with `fetch` but new actions over the WebSocket? Two sentences.

The history is needed once, so one request with one answer is enough. New actions can come at any moment, and the WebSocket lets the server send them to everyone at once without the page asking again and again.

Bruno can call your API from any computer without CORS. So what does CORS protect, and whom? Two sentences.

CORS protects the users of a browser: a page from another address cannot read the answers of my API unless the server allows that address. It does not protect the API from Bruno or curl, which is the job of tokens, owner checks and rate limits.

A classmate says: "Let's use innerHTML, it's shorter." What would a user with the name `<img src=x onerror=...>` be able to do? One sentence.

Their JavaScript would run in the browser of everyone who sees the name, and it could steal the token from `sessionStorage`.
