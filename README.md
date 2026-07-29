# AI Content Writer (OpenAI + Image Generation)
<img width="1671" height="827" alt="image" src="https://github.com/user-attachments/assets/98b89d77-df0b-46ab-925d-9c69709e36db" />

An n8n workflow that turns a short brief into publish-ready content. A user submits a topic through a form, and the workflow uses the OpenAI API to generate an outline, write a full article, and create a matching image, then logs everything to Google Sheets, saves it to a database, and emails the draft to an editor.

The workflow file is `AI_Content_Writer_OpenAI.json` (15 nodes).

---

## What it does

```
Content Request Form
  → Prepare Brief (Set)
  → Generate Outline (OpenAI, gpt-4o-mini)
  → Generate Article (OpenAI, gpt-4o)
  → Parse Article (Code)
  → Build Image Prompt (Code)
  → Generate Image (OpenAI, DALL-E 3)
  → Image OK? (IF)
       ├─ true  → Set Image URL (Set)
       └─ false → Fallback Image (Set)
  → Merge Image
  → Assemble Content (Set)
  → Log to Sheet (Google Sheets)
  → Save to DB (Postgres)
  → Email Draft (Gmail)
```

The workflow makes three OpenAI calls: a cheaper model drafts the outline, a stronger model writes the article from that outline, and the image model produces a hero image. Splitting the text into two calls keeps cost down while still using the better model where it matters.

---

## Node reference

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Content Request Form | Form Trigger | Collects topic, content type, tone, keywords, and word count. |
| 2 | Prepare Brief | Set | Normalizes the form input and applies defaults. |
| 3 | Generate Outline | OpenAI (text) | Produces a structured outline with gpt-4o-mini. |
| 4 | Generate Article | OpenAI (text) | Writes the full article from the outline with gpt-4o. |
| 5 | Parse Article | Code | Extracts the title, body, and actual word count. |
| 6 | Build Image Prompt | Code | Crafts an editorial image prompt from the title and topic. |
| 7 | Generate Image | OpenAI (image) | Generates a hero image with DALL-E 3. |
| 8 | Image OK? | IF | Checks whether an image URL was returned. |
| 9 | Set Image URL | Set | Captures the generated image URL. |
| 10 | Fallback Image | Set | Uses a placeholder image if generation failed. |
| 11 | Merge Image | Merge | Recombines the two image branches. |
| 12 | Assemble Content | Set | Packages the final title, body, image, and metadata. |
| 13 | Log to Sheet | Google Sheets | Appends a row to the content log. |
| 14 | Save to DB | Postgres | Stores the full article in the `content` table. |
| 15 | Email Draft | Gmail | Emails the finished draft to an editor. |

---

## Form fields

| Field | Type | Notes |
|-------|------|-------|
| Topic | text | Required. What the content is about. |
| Content Type | dropdown | Blog Post, Product Description, Social Caption, Newsletter. |
| Tone | dropdown | Professional, Casual, Persuasive, Playful. |
| Target Keywords | text | Optional, comma separated. |
| Word Count | text | Optional, defaults to 600. |

---

## Setup

### Prerequisites

An n8n instance, an OpenAI API key, a PostgreSQL database, and (optionally) Google Sheets and Gmail credentials.

### 1. Database

Create the `content` table:

```sql
CREATE TABLE public.content (
  id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title        TEXT,
  body         TEXT,
  topic        TEXT,
  content_type TEXT,
  word_count   INTEGER,
  image_url    TEXT,
  created_at   TIMESTAMPTZ DEFAULT now()
);
```

### 2. Import

In n8n go to Workflows, then the three-dot menu, then Import from File, and select `AI_Content_Writer_OpenAI.json`.

### 3. Reconnect credentials

Imported workflows do not carry credentials. Set them on:

- The three OpenAI nodes (Generate Outline, Generate Article, Generate Image) — credential type `openAiApi`.
- Log to Sheet (Google Sheets), Save to DB (Postgres), Email Draft (Gmail).

### 4. Google Sheets tab

Add a tab named `Content Log` with these headers in row 1:

`created_at, title, topic, content_type, word_count, image_url`

### 5. Activate

Toggle the workflow to Active, then open the form URL to submit a request.

---

## How the pieces connect

The article is written with a `TITLE:` prefix on the first line so the Parse Article node can reliably split the title from the body. If the model ever omits the prefix, the parser falls back to using the first line as the title.

The image prompt is generated in code from the article title and topic, rather than by another LLM call, to keep cost and latency down. You can swap this for an OpenAI text call if you want richer prompts.

The IF and fallback branch mean the workflow still completes and stores a record even if image generation fails, using a placeholder URL instead of stopping.

---

## Notes and limitations

The OpenAI node in n8n is `@n8n/n8n-nodes-langchain.openAi`, and its exact parameter names vary between n8n versions, especially the image node's model and size options and how the image URL is returned. After importing, open each OpenAI node once and confirm the model is selected and the fields populated. You may need to re-pick the model from the dropdown.

DALL-E 3 returns a temporary image URL that expires after roughly one hour. The workflow stores that URL as-is. To keep images permanently, add a step after Generate Image that downloads the file and uploads it to Google Drive, S3, or similar, then store that permanent URL instead.

Costs scale with the models chosen. gpt-4o-mini for the outline and gpt-4o for the article is a reasonable balance. For high volume, consider gpt-4o-mini for both.

Slack, Gmail, and Sheets steps are optional. Remove any you do not need, or replace them with No-Op nodes to run the core generation flow on its own.
