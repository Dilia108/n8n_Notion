## Step 1: Create Notion Database

Data base called: Research Papers Table created:

![Research_Papers_Table](screenshots/image.png)

**LINK:**
https://www.notion.so/7e6e7f1c46c04aa6938b2732a7a79d80?v=16ad3ff896454ed889558aabd5eb779e&source=copy_link


## Step 2: Create n8n Workflow Structure

![workflow](screenshots/image-1.png)

**Note:** Today the node Function is called: Code


## Step 3: Configure Webhook Node

**Setup:** ![webhook](screenshots/image-2.png)

**URL:** https://dilia-n.n8n.irn.hk/webhook-test/arxiv-summarizer

**Notes:**
* POST: We'll be sending data (the arXiv URL) to the webhook in the request body. POST is the right method when submitting a payload.
* Using 'Respond to Webhook' Node":  Waits and sends whatever is configure in the Respond to Webhook node at the end.

**Testing**

* Run in bash terminal:

curl -X POST https://dilia-n.n8n.irn.hk/webhook-test/arxiv-summarizer \
  -H "Content-Type: application/json" \
  -d "{\"arxiv_url\": \"https://arxiv.org/abs/2301.12345\"}"


* Webhook is listening:

![Webhook_test](screenshots/image-3.png)

* Part of the JSON Output:

"body": {
  "arxiv_url": "https://arxiv.org/abs/2301.12345"
}

**Note:**

* The arXiv URL is nested under $json.body.arxiv_url


## Step 4: Extract Paper ID

Code Node:

Java script:
const url = $json.body.arxiv_url;
const paperId = url.split('/abs/')[1];

return [{ json: { paper_id: paperId } }];

* const url = $json.body.arxiv_urlGrabs the arXiv URL from the webhook payload
* const url.split('/abs/')[1]Splits the URL at /abs/ and takes the part after it — so https://arxiv.org/abs/2301.12345 becomes 2301.12345
* return [{ json: { paper_id: paperId } }]Passes the extracted ID to the next node

**Setup:**
![Code_extract_paper_ID](screenshots/image-4.png)


**JSON Output:**

{
  "paper_id": "2301.12345"
}

## Step 5: Fetch Paper from arXiv API

**HTTP Request node:** This is where we call the arXiv API using the paper_id we just extracted. The API will return paper metadata (title, authors, abstract) as an XML response.

**setup**
![Http_setup](screenshots/image-7.png)

* Method: GET ✓
* URL with {{ $json.paper_id }} expression ✓
* Response Format: Text ✓
* Put Output in Field: data ✓

**Note:** The data field name is important — it means the XML response will be stored in $json.data in the next node.

* URL: **https://arxiv.org/api/query?id_list={{ $json.paper_id }}&start=0&max_results=1**

* For now, I'm getting the error:
![429_rate_exceeded](screenshots/image-6.png)

* Testing again:
![Http_node_testing](screenshots/image-5.png)

**429 Rate Exceeded error** — It means the URL is correct and arXiv is responding, but we've hit their rate limit from testing too many times in a short period.


## Step 6: Parse XML Response

* **Second code node script (regex in JavaScript):**

const xmlData = $json.data;

// Extract paper title (second <title> tag, skip the feed title)
const titleMatches = [...xmlData.matchAll(/<title>([^<]+)<\/title>/g)];
const title = titleMatches.length > 1 ? titleMatches[1][1].trim() : 'Unknown Title';

// Extract abstract/summary
const summaryMatch = xmlData.match(/<summary>([^<]+)<\/summary>/);
const abstract = summaryMatch ? summaryMatch[1].trim() : 'No abstract available';

// Extract authors
const authorMatches = xmlData.matchAll(/<name>([^<]+)<\/name>/g);
const authors = [...authorMatches].map(m => m[1]).join(', ');

// Extract category
const categoryMatch = xmlData.match(/term="([^"]+)"/);
const category = categoryMatch ? categoryMatch[1] : 'Other';

return [{ json: {
  title,
  authors,
  abstract,
  category
}}];

* titleMatchFinds text between <title> tags
* summaryMatchFinds text between <summary> tags
* authorMatchesFinds all <name> tags and joins them with commas
* categoryMatchFinds the first term= attribute for the category

* **testing:**

![Code_parse_XML](screenshots/image-8.png)

* title: "Chemotactic motility-induced phase separation" ✓
* authors: "Hongbo Zhao, Andrej Košmrlj, Sujit S. Datta" ✓
* abstract: full paper abstract ✓
* category: "physics.bio-ph" ✓


## Step 7: Summarize with OpenAI

* **Setup:**

![OpenAI_setup](screenshots/image-9.png)

* **testing:**

![OpenAI_test](screenshots/image-10.png)

* **JSON output:**


[
  
{  
"output": 
[ 
{ 
"id": 
"msg_09c906faab75fca9006a05f5c4119881a086a4799c9560eee1",  
"type": 
"message",  
"status": 
"completed",  
"content": 
[  
{ 
"type": 
"output_text",  
"annotations": 
[  
],  
"logprobs": 
[
], 
"text": 
"This research explores how groups of actively moving particles, like cells or robots, can separate into dense and dilute areas, a process known as motility-induced phase separation (MIPS). The study shows that when these particles also move towards chemical signals (a behavior called chemotaxis), it can interfere with MIPS, either preventing it or creating new patterns of movement. The findings provide key insights into the complex behaviors of active matter systems that exhibit chemotaxis."  
}
],  
"role": 
"assistant" 
} 
] 
}
]

* **Note:** The summary is nested at $json.output[0].content[0].text 

## Step 8: Create Notion Page

* **setup:**

![database_page_setup](screenshots/image-11.png)

* **Mapping:**

* Title{{ $('Code in JavaScript1').item.json.title }}
* Authors{{ $('Code in JavaScript1').item.json.authors }}
* arXiv URL{{ $('Webhook').item.json.body.arxiv_url }}
* Category{{ $('Code in JavaScript1').item.json.category }}
* Summary{{ $json.output[0].content[0].text }}
* Date Added{{ $now }}

* **testing:**
![database_page](screenshots/image-12.png)

* name: "Chemotactic motility-induced phase separation" ✓
* property_category: "physics.bio-ph" ✓
* property_ar_xiv_url: "https://arxiv.org/abs/2301.12345" ✓
* property_date_added: "2026-05-14T18:39:00" ✓
* property_authors: "Hongbo Zhao, Andrej Košmrlj, Sujit S. Datta" ✓
* property_summary: full AI-generated summary ✓
* property_title: "Chemotactic motility-induced phase separation" ✓
* URL to the new page: https://www.notion.so/Chemotactic-motility-induced-phase-separation-360cc79d691d81c3a2bec86550482237

![ulr_new_page](screenshots/image-13.png)

![Research_Paper_Table](screenshots/image-14.png)

* The row is in Notion with all fields populated:

- Title: "Chemotactic motility-induced phase separ..." ✓
- Authors: "Hongbo Zhao, Andrej Košmrlj, S..." ✓
- arXiv URL: "arxiv.org/abs/...12345" ✓
- Category: "physics.bio-ph" ✓
- Summary: "This research explores how gro..." ✓
- Date Added: "May 14, 2026 6:39 PM" ✓
- Read? checkbox ready for manual use ✓

## Step 9: Respond with Confirmation

* **setup:**

![respond_to_webhook_setup](screenshots/image-15.png)


* **testing:**

![respond_to_webhook_test](screenshots/image-16.png)

# Step 10: Test Complete Workflow

* **Test curl:**

curl -X POST https://dilia-n.n8n.irn.hk/webhook-test/arxiv-summarizer \
  -H "Content-Type: application/json" \
  -d "{\"arxiv_url\": \"https://arxiv.org/abs/1706.03762\"}"

* **End to end test**

![E2E](screenshots/image-17.png)

![E2E_v2](screenshots/image-20.png)


* **Notion table:**

![Notion](screenshots/image-18.png)

* **https://www.notion.so/Attention-Is-All-You-Need-360cc79d691d81f7be63dbd15920afeb**


![Summary](screenshots/image-19.png)


* **The entire workflow ran successfully end-to-end:**
Webhook ✓ → Code ✓ → HTTP Request ✓ → Code ✓ → Message a model ✓ → Create a database page ✓ → Respond to Webhook ✓

