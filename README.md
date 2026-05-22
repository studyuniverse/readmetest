# CommentReply — YouTube Comment Auto-Reply Chrome Extension

Automatically reply to YouTube comments that contain your trigger keyword.
Send a link, file URL, or custom message to every viewer who comments the right word.

---

## How It Works

1. Creator installs the extension
2. Opens any YouTube video or Short they own
3. Clicks the extension icon → popup opens
4. Signs in with their Google account
5. Sets a **trigger keyword** (e.g. `"link"`, `"send pdf"`, `"RESOURCE"`)
6. Enters a **reply message** or pastes a **file URL**
7. Clicks **Start Watching**
8. Extension polls comments every 2 minutes and auto-replies to any matching comment

---

## Project Structure

```
commentreply/
├── extension/          ← Chrome extension (load this in chrome://extensions)
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   ├── background.js   ← service worker (polls + replies)
│   ├── content.js      ← detects video ID from current tab
│   └── icons/          ← add icon16.png, icon48.png, icon128.png
│
└── backend/            ← Optional Node.js server for file uploads to Cloudflare R2
    ├── server.js
    ├── package.json
    └── .env.example
```

---

## Extension Setup

### Step 1 — Google Cloud Project

1. Go to https://console.cloud.google.com/
2. Create a new project (e.g. `commentreply`)
3. Go to **APIs & Services → Library**
4. Enable **YouTube Data API v3**
5. Go to **APIs & Services → Credentials**
6. Click **Create Credentials → OAuth 2.0 Client ID**
7. Application type: **Chrome Extension**
8. Enter your extension ID (see Step 2 first)
9. Copy the **Client ID** → paste into `manifest.json` → `oauth2.client_id`

### Step 2 — Load the Extension

1. Open Chrome → go to `chrome://extensions`
2. Enable **Developer mode** (top right)
3. Click **Load unpacked** → select the `extension/` folder
4. Copy the **Extension ID** shown on the card
5. Go back to Google Cloud → update your OAuth client with this ID

### Step 3 — Add Icons

Add three PNG icons to `extension/icons/`:
- `icon16.png` (16×16)
- `icon48.png` (48×48)
- `icon128.png` (128×128)

You can use any icon generator or create simple ones.

---

## Backend Setup (for File Uploads)

Only needed if you want to let creators upload files and get a public URL.
Creators can also use any file hosting (Google Drive, Dropbox, etc.) and paste the URL directly.

### Step 1 — Cloudflare R2

1. Sign up at https://cloudflare.com (free)
2. Go to **R2** → **Create bucket** → name it `commentreply-files`
3. Enable **Public Access** on the bucket (or set a custom domain)
4. Go to **R2 → Manage R2 API tokens** → Create a token with `Object Read & Write`
5. Copy Account ID, Access Key ID, Secret Access Key

### Step 2 — Run the Backend

```bash
cd backend
cp .env.example .env
# Fill in your R2 credentials in .env

npm install
npm start
```

### Step 3 — Upload a File

```bash
curl -X POST http://localhost:3000/upload \
  -F "file=@/path/to/your/file.pdf"
# Returns: { "ok": true, "url": "https://..." }
```

Paste the returned URL into the extension's **Link / File URL** field.

---

## YouTube API Quota

The YouTube Data API gives **10,000 units/day** per Google Cloud project.

| Operation | Cost |
|---|---|
| Fetch comments (`commentThreads.list`) | 1 unit |
| Post a reply (`comments.insert`) | 50 units |

With 10,000 units/day:
- You can post up to **~200 replies/day** (if you only reply and don't fetch much)
- Real usage: ~100–150 replies/day with normal polling

**To get more quota:**
1. Go to https://console.cloud.google.com/iam-admin/quotas
2. Search for YouTube Data API
3. Click **Edit Quotas** and submit a request (usually approved in 1–2 days)

**Important:** Each creator who installs your extension uses YOUR Google Cloud project's quota.
For a public product, each creator should set up their own Google Cloud project and provide their own Client ID, OR you apply for a large quota increase.

---

## Credits System (Current)

- Each new install gets **200 free credits**
- 1 credit = 1 auto-reply sent
- Credits are stored locally in `chrome.storage.local`

**Future billing plan (to implement later):**
- Move credits to a backend database (Cloudflare D1 is free)
- 10 INR = 1,000 credits
- Payment via Razorpay (India) or Stripe
- Add a `/buy-credits` page
- Extension checks remaining credits from backend on each open

---

## Edge Cases Handled

- **Duplicate replies**: Every replied comment ID is stored → same comment never replied to twice
- **Expired token**: 401 error from YouTube API removes cached token → user re-authenticates on next popup open
- **Not the creator's video**: Extension works on any video — but YouTube API will reject replies if the authenticated user doesn't own the video → handled gracefully
- **No credits**: Stops replying, shows warning in popup
- **Rate limiting**: 600ms delay between replies to avoid hammering the API
- **Pagination**: Fetches up to 500 comments per poll (5 pages × 100)
- **Max replies per poll**: Capped at 10 per video per 2-minute cycle to conserve quota
- **Service worker restart**: `chrome.alarms` re-fires even if service worker restarts (MV3 safe)

---

## Limitations

- YouTube API won't allow replying to comments on videos you don't own
  (the authenticated user must be the video owner/channel owner)
- YouTube doesn't support push notifications for new comments — polling is the only option
- If a video gets 10,000 comments in 2 minutes, the extension can only process the first 500

---

## Adding More Platforms (Later)

The same pattern works for:
- **LinkedIn** (LinkedIn API — `socialActions.comments`, OAuth 2.0)
- **Instagram** (Meta Graph API — `/{media-id}/replies`)
- **Twitter/X** (X API v2 — `tweets/{id}/replies`, though limited on free tier)

Each platform needs its own OAuth flow and comment API — same extension architecture applies.
