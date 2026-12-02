# Agent Shelf Simulator

A clickable prototype for the DaVinci Commerce PM case. It demonstrates item 1 of the memo: turning reviews and service logs into approved product facts, publishing them in the formats agents read, and testing whether a shopping agent finds and recommends Ridgeline before and after.

Everything is in one file, `index.html`, with inline CSS and JavaScript and no build step.

## Open it locally

Double-click `index.html`, or drag it into any modern browser. It works from `file://` with no server and no login. Fonts load from Google Fonts when online and fall back to system fonts offline.

## Host it

**Netlify Drop**

1. Put `index.html` (and this README, if you like) in a folder.
2. Go to https://app.netlify.com/drop and drag the folder onto the page.
3. Netlify gives you a public link in a few seconds.

**GitHub Pages**

1. Create a public repository and upload `index.html` to the root.
2. In the repository, open Settings, then Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. The site appears at `https://<your-username>.github.io/<repository-name>/` within a minute or two.

## Run the live test

Open Step 5 and expand "Run the test yourself".

- **Inside Claude (the published artifact):** choose "Claude, built in". No key is needed. Claude asks for your consent on the first call. Hosts like this block outside APIs, so the key-based options only work outside Claude.
- **From disk or a static host:** choose "Anthropic API", paste an API key, and keep the model as `claude-sonnet-5-5` (or type another). The page calls `https://api.anthropic.com/v1/messages` directly from the browser with the `anthropic-dangerous-direct-browser-access` header. The key is held in memory for the run only. It is never stored or logged.
- **OpenAI-compatible endpoint:** choose it, enter the base URL (for example `https://api.openai.com/v1`), a key and a model name. The page posts to `<base URL>/chat/completions`.

Choose 1, 3 or 5 runs per question (default 3). A run makes 8 questions × 2 conditions × N agent calls, plus one grading call per condition. With N = 3 that is 48 agent calls and 2 grading calls. Calls run three at a time, with backoff on rate limits.

By default the "after" condition uses the demo approval set. Tick "Use current approvals" to test your own Step 3 choices instead.

When the run finishes, the page shows the results, and you can use **Download results.json** or **Copy results JSON**.

## Make a run the page's default

1. Copy the results JSON (or open the downloaded `results.json`).
2. Replace every `<` in it with `<`. This stops the browser from reading `</script>` inside a reply as the end of the tag. The JSON still parses to the same data.
3. In `index.html`, find this line near the end:

   ```html
   <script id="saved-results" type="application/json">null</script>
   ```

4. Replace `null` with the escaped JSON, keeping the tags around it.

To do steps 2 to 4 in one go (Node.js):

```bash
node -e "const fs=require('fs');const j=fs.readFileSync('results.json','utf8').replace(/</g,'\\\\u003c');const h=fs.readFileSync('index.html','utf8').replace(/(<script id=\"saved-results\" type=\"application\/json\">)[\s\S]*?(<\/script>)/,(m,a,b)=>a+j+b);fs.writeFileSync('index.html',h)"
```

Reload the page. Steps 1 and 5 and the summary bar now render from that run.

## What is simulated

- **Ridgeline Outdoor, its rivals (Northvale, Cairnworks, Peakform, Fjellmark) and every product, review and service ticket are fictional.**
- **Fact extraction is pre-computed.** In the product, an extraction model proposes the facts. Here they were prepared in advance from the sample reviews and tickets shown. One fact (F-106) is a deliberate extraction error for the reviewer to reject.
- **Personal data removal is shown, not performed.** The tickets already carry "[name removed]" and "[order # removed]".
- **The shopping agent is a general AI model given a test catalog.** It is not connected to ChatGPT, Gemini or Muse. Its answers and every number on the page come from real model calls in a saved or live run. Nothing is hand-written.
- **Accuracy is checked by an automated grader** (a second model call). The memo's version uses two human reviewers on a sample.
- **The browsing-agent access check is simulated.** Its first item turns to "Not yet" when no facts are approved for the jacket.
- **The output formats are illustrative.** The feed entry's field names are illustrative, and the Poppy file is simplified. The JSON-LD uses real schema.org types (`Product`, `Brand`, `Offer`, `PropertyValue`).

## How scoring works

- **Found rate:** the share of runs on the 6 fit questions (Q1 to Q6) where a Ridgeline product is in the agent's top 3.
- **Recommended rate:** the share of those runs where a Ridgeline product is the top pick.
- **Correctly left out:** the share of runs on the 2 bad-fit questions (Q7, Q8) where no Ridgeline product appears.
- **Accuracy:** the share of agent statements about Ridgeline products that the grader finds fully supported by the data the agent saw.
- **Repeated facts:** in the "after" runs, the share of Ridgeline mentions whose reason contains a keyword from one of that product's approved facts.

Failed runs are never dropped. They are shown and counted as misses. Product order is shuffled on every run and recorded in `order`. All displayed numbers are computed from `results.json` when the page renders.
