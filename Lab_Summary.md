# Lab Summary — arXiv to Notion Research Paper Summarizer

---

## Real-World Justification

Researchers, students, and engineers who follow academic literature face a common problem: they discover interesting papers on arXiv but have no structured way to save, summarize, or track them. The typical workflow is manual — copy the title, paste the URL into a spreadsheet or note, read the abstract, write a summary, and tag it by topic. This is slow, inconsistent, and often abandoned under time pressure. By connecting arXiv's public API to OpenAI and Notion via n8n, this workflow eliminates every manual step. A single curl command (or later, a browser extension or mobile shortcut) triggers the entire pipeline: the paper is fetched, its metadata extracted, an AI-generated plain-English summary is produced, and a structured record lands in Notion — timestamped, categorized, and ready for triage. The people who benefit most are PhD students managing large reading lists, engineers tracking ML research, and anyone building a personal knowledge base from academic sources. arXiv fits the source role because it has a free, open API with rich metadata. Notion fits the destination because it is flexible, searchable, and easy to share with a team.

---

## Integration Reflection

**Pair:** arXiv API (data source via HTTP Request) + OpenAI (AI summarization) + Notion (destination database), all triggered by a Webhook and connected in n8n.

**Field mapping:** The webhook receives a JSON body containing `arxiv_url`. The first Code node splits the URL at `/abs/` to extract the paper ID (e.g. `1706.03762`), which is injected into the arXiv API URL as a query parameter. The API returns an XML string stored in `$json.data`. The second Code node uses regex to parse four fields from the XML — title (skipping the feed's own title tag to grab the paper title), authors (joining all `<name>` tags), abstract (from `<summary>`), and category (from the first `term=` attribute). These fields are passed to OpenAI, which returns a 2-3 sentence plain-English summary nested at `$json.output[0].content[0].text`. The Notion node then references fields from multiple upstream nodes using `$('Code in JavaScript1').item.json.*` and `$('Webhook').item.json.body.arxiv_url` to write the complete record.

**Hardest part:** Two challenges stood out. First, the arXiv API rate limiting (429/503 errors) made testing slow — the fix was waiting between requests and adding a retry setting to the HTTP Request node. Second, the XML title extraction initially grabbed the feed's own title instead of the paper title, because the XML contains two `<title>` tags — the fix was using `matchAll` to find all title matches and taking the second one.

**Extension idea:** Add an **IF node** after the XML parsing step that checks the category field. If the category contains `cs.LG`, `cs.AI`, or `stat.ML`, route it to a separate Notion database called "ML Papers" and send a Telegram notification with the title and summary. Papers in other categories go to the general Research Papers table. This turns the workflow into a smart router that organizes papers automatically by topic without any manual tagging.

---

## Practice Checklist

| Item | Status |
|---|---|
| Created Notion database with correct schema | ✓ |
| Built 7-node workflow skeleton | ✓ |
| Configured Webhook with POST method and correct path | ✓ |
| Extracted paper ID from URL using Code node | ✓ |
| Fetched arXiv XML via HTTP Request node | ✓ |
| Parsed XML fields (title, authors, abstract, category) | ✓ |
| Configured OpenAI to summarize abstract | ✓ |
| Created Notion page with all mapped fields | ✓ |
| Configured Respond to Webhook with JSON confirmation | ✓ |

---

## Key Technical Lessons

**1. Reading nested JSON paths**
Different nodes store data at different depths. The webhook wraps the body under `$json.body.arxiv_url`, while OpenAI nests the response at `$json.output[0].content[0].text`. Always inspect the execution panel to find the exact path before writing expressions.

**2. Cross-node references**
When a downstream node needs data from a non-adjacent upstream node, use `$('Node Name').item.json.field` syntax. This was needed in Notion to reference the title and authors from the XML parser while also referencing the arXiv URL from the Webhook.

**3. XML parsing with regex**
arXiv returns XML, not JSON. The Code node uses JavaScript regex (`match`, `matchAll`) to extract fields — equivalent to Python's `re.search()`. The key lesson was that XML can have duplicate tag names (two `<title>` tags), so you need `matchAll` to get all matches and select the right one by index.

**4. API rate limiting**
Public APIs like arXiv enforce rate limits. A 503 or 429 error doesn't mean your configuration is wrong — it means you're sending requests too fast. The fix is waiting between requests and enabling retry logic in n8n's HTTP Request node settings.

---

## Workflow Diagram

```
POST /webhook/arxiv-summarizer
  { "arxiv_url": "https://arxiv.org/abs/1706.03762" }
           │
           ▼
   Code: Extract paper ID
      paper_id: "1706.03762"
           │
           ▼
   HTTP Request → arXiv API
      Returns XML with metadata
           │
           ▼
   Code: Parse XML
      title, authors, abstract, category
           │
           ▼
   OpenAI: Summarize abstract
      2-3 sentence plain-English summary
           │
           ▼
   Notion: Create database page
      All fields written to Research Papers Table
           │
           ▼
   Respond to Webhook
      { success: true, title: "...", notion_url: "..." }
```
