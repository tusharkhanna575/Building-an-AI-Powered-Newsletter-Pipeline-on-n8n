# A newsletter that writes itself, on n8n

Every Monday: which Python and AI libraries have new releases, and what changed. Built and tested in Python, then exported as an n8n workflow.

## Results

- Watches 16 packages and reported 5 in the saved run
- FastAPI had 7 releases that week. The newsletter mentions it once
- The Python and JavaScript versions give identical results on the same feeds
- The workflow was run from start to finish on n8n 2.50.21, with the email step switched off

## What is inside

- Retries, timeouts and a saved snapshot
- Facts found by comparing versions, not by asking a model
- Nine tests for bad weeks: broken feeds, quiet weeks, hostile text
- Workflow JSON generated from the notebook

## Run it

```bash
git clone https://github.com/tusharkhanna575/Building-an-AI-Powered-Newsletter-Pipeline-on-n8n.git
cd Building-an-AI-Powered-Newsletter-Pipeline-on-n8n
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Import `release_radar.n8n.json` in n8n, choose your SMTP credential, then enable the email node. A `GEMINI_API_KEY` is optional. The saved run did not use one.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `release_radar.n8n.json` | n8n workflow |
| `newsletter.html` | Sample issue |
| `newsletter.txt` | Sample issue, plain text |
| `snapshot.json` | Saved feeds, for repeatable runs |

## Data

PyPI release feeds and package details.

## Limits

The workflow does not remember what it sent, so running it twice in a week repeats the news.

---

Day 21 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
