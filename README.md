# The Comeback Callback 🎬

A full trivia game covering all three seasons of HBO's *The Comeback* — the shows Valerie starred in, the characters, and the real-world details behind the series.

**[▶ Play it live →](https://YOUR-USERNAME.github.io/comeback-callback)**  
*(replace `YOUR-USERNAME` with your GitHub username after deploying)*

---

## What's in the game

- **20 randomized questions** per round, drawn from a 27-question bank
- **Three categories:** The Shows Within the Show · Valerie's World · Creation & Real World
- **All three seasons covered:** *Room and Bored* (S1) · *Seeing Red* (S2) · *How's That?* (S3)
- Season badge + category label on every question
- Score + streak tracking
- *"Well, I got it!"* / *"I don't wanna see that!"* feedback after every answer
- Explanations that add context whether you got it right or wrong
- YouTube links to real clips on select questions
- Gold star confetti on correct answers
- Five-tier Valerie verdict screen at the end
- Fully mobile-responsive

---

## Deploy to GitHub Pages

This is a single HTML file — no build step, no dependencies, no Node. Just upload and go.

---

### Option A — GitHub website (easiest, no terminal needed)

**Step 1: Create a new repository**

1. Go to [github.com/new](https://github.com/new)
2. Name it `comeback-callback`
3. Set visibility to **Public**
4. Leave everything else as-is
5. Click **Create repository**

**Step 2: Upload the file**

1. On your new repo's main page, click **Add file → Upload files**
2. Drag `index.html` into the upload area
3. Click **Commit changes**

**Step 3: Enable GitHub Pages**

1. Go to your repo's **Settings** tab
2. In the left sidebar, click **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Set **Branch** to `main` and folder to `/ (root)`
5. Click **Save**

**Step 4: Get your link**

Wait about 60 seconds, then refresh the Pages settings. Your live URL will appear:

```
https://YOUR-USERNAME.github.io/comeback-callback
```

Share that with friends. No login required, works in any browser.

---

### Option B — Terminal (if you prefer Git)

```bash
# Navigate to where you saved the files
cd /path/to/comeback-callback

git init
git add index.html
git commit -m "Initial commit"
git branch -M main

# Replace YOUR-USERNAME with your GitHub username
git remote add origin https://github.com/YOUR-USERNAME/comeback-callback.git
git push -u origin main
```

Then follow **Step 3** above to enable GitHub Pages in repo Settings.

---

## Adding more questions

All questions live in the `TRIVIA` array near the top of the `<script>` block in `index.html`. Each entry follows this format:

```js
{
  season: 1,                          // 1, 2, 3, or "1–3" for all-seasons
  cat: "The Shows Within the Show",   // category label shown on the card
  q: "Your question here?",
  choices: ["Correct answer", "Wrong A", "Wrong B", "Wrong C"],
  answer: "Correct answer",           // must exactly match one of the choices
  explanation: "Context shown after the answer is revealed.",
  yt: null                            // or: { label: "Watch: Scene Name", url: "https://youtube.com/..." }
}
```

The game randomly picks 20 questions per round from however many you add — so keep building the bank and the variety takes care of itself.

---

## File structure

```
comeback-callback/
├── index.html   ← the entire game (one self-contained file)
└── README.md    ← this file
```

---

*"This is my comeback. All right, let me take that again."*  
— Valerie Cherish
