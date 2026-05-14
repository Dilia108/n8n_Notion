# LAB | Personal Productivity Tool - arXiv Research Summarizer (n8n + Notion)

* Lab steps and evidence can be found in: `Lab_steps.md`
* arXiv Paper Summarizer workflow to be found in: `arXiv Paper Summarizer.json`
---

## What This Workflow Does

Automatically fetches, summarizes, and stores arXiv research papers in a Notion database. Send an arXiv URL to a webhook and the workflow handles everything — no manual copy-paste, no reading abstracts, no formatting.

```
Webhook → Code (extract ID) → HTTP Request (arXiv API) → Code (parse XML) → OpenAI (summarize) → Notion (create page) → Respond to Webhook
```

---

## Notion Database Schema

**Database:** `Research Papers Table`

| Column | Type | Filled by |
|---|---|---|
| Title | Title | Automation |
| Authors | Text | Automation |
| arXiv URL | URL | Automation |
| Category | Select | Automation |
| Summary | Text | Automation (AI-generated) |
| Date Added | Date | Automation |
| Read? | Checkbox | Manual |

**Category select options:** Machine Learning, Physics, CS, Math, AI, Data Science, Other

---

## Workflow Nodes

### 1. Webhook
- **Method:** POST
- **Path:** `arxiv-summarizer`
- **Respond:** Using 'Respond to Webhook' Node
- **Test URL:** `https://your-n8n-instance/webhook-test/arxiv-summarizer`
- **Production URL:** `https://your-n8n-instance/webhook/arxiv-summarizer`

**Expected input:**
```json
{
  "arxiv_url": "https://arxiv.org/abs/1706.03762"
}
```

### 2. Code — Extract Paper ID
Extracts the arXiv paper ID from the URL.

```javascript
const url = $json.body.arxiv_url;
const paperId = url.split('/abs/')[1];
return [{ json: { paper_id: paperId } }];
```

**Output:** `{ "paper_id": "1706.03762" }`

### 3. HTTP Request — Fetch from arXiv API
- **Method:** GET
- **URL:** `https://arxiv.org/api/query?id_list={{ $json.paper_id }}&start=0&max_results=1`
- **Response Format:** Text
- **Output field:** `data`
- **Headers:** `User-Agent: n8n-arxiv-bot/1.0 (student project)`

### 4. Code — Parse XML
Extracts structured fields from the arXiv XML response.

```javascript
const xmlData = $json.data;

const titleMatches = [...xmlData.matchAll(/<title>([^<]+)<\/title>/g)];
const title = titleMatches.length > 1 ? titleMatches[1][1].trim() : 'Unknown Title';

const summaryMatch = xmlData.match(/<summary>([^<]+)<\/summary>/);
const abstract = summaryMatch ? summaryMatch[1].trim() : 'No abstract available';

const authorMatches = xmlData.matchAll(/<name>([^<]+)<\/name>/g);
const authors = [...authorMatches].map(m => m[1]).join(', ');

const categoryMatch = xmlData.match(/term="([^"]+)"/);
const category = categoryMatch ? categoryMatch[1] : 'Other';

return [{ json: { title, authors, abstract, category } }];
```

**Output:** `{ title, authors, abstract, category }`

### 5. OpenAI — Message a Model
- **Model:** `gpt-4o-mini`
- **Temperature:** 0.7
- **Max Tokens:** 150
- **System prompt:** `You are a research assistant. Summarize research papers in 2-3 sentences for non-experts.`
- **User prompt:** `Summarize this research paper abstract: {{ $json.abstract }}`

### 6. Notion — Create a Database Page
- **Resource:** Database Page
- **Operation:** Create
- **Database:** Research Papers Table

| Property | Expression |
|---|---|
| Title | `{{ $('Code in JavaScript1').item.json.title }}` |
| Authors | `{{ $('Code in JavaScript1').item.json.authors }}` |
| arXiv URL | `{{ $('Webhook').item.json.body.arxiv_url }}` |
| Category | `{{ $('Code in JavaScript1').item.json.category }}` |
| Summary | `{{ $json.output[0].content[0].text }}` |
| Date Added | `{{ $now }}` |

### 7. Respond to Webhook
- **Respond With:** JSON
- **Response Body:**
```json
{
  "success": true,
  "message": "Paper added successfully",
  "title": "{{ $('Code in JavaScript1').item.json.title }}",
  "notion_url": "{{ $json.url }}"
}
```

---

## How to Test

**Test mode (during development):**
```bash
curl -X POST https://your-n8n-instance/webhook-test/arxiv-summarizer \
  -H "Content-Type: application/json" \
  -d "{\"arxiv_url\": \"https://arxiv.org/abs/2301.12345\"}"
```

**Production mode (after publishing):**
```bash
curl -X POST https://your-n8n-instance/webhook-test/arxiv-summarizer \
  -H "Content-Type: application/json" \
  -d "{\"arxiv_url\": \"https://arxiv.org/abs/1706.03762\"}"
```

---

## Notes

- arXiv enforces rate limits — wait 3-5 seconds between requests to avoid 429/503 errors
- The first `<title>` tag in arXiv XML is the feed title, not the paper title — the parser skips it and uses the second one
- The arXiv XML response is stored in `$json.data` (set by the HTTP Request node's "Put Output in Field" setting)
- The OpenAI summary is nested at `$json.output[0].content[0].text`
- The Notion integration must be explicitly connected to the database page via the "Connections" menu in Notion
- A retry setting to the HTTP Request node is in place.
