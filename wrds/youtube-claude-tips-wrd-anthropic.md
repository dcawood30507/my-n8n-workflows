# Workflow Resource Document (WRD)

## Workflow Overview
**Workflow Name:** YouTube Claude Tips Daily Digest (Claude API Version)
**Author:** test
**Date Created:** 2025-11-08
**Version:** 2.0 (Using Claude Haiku)

## Business Objective
Automatically monitor YouTube subscriptions daily for new videos containing Claude-specific "how to" content, analyze video titles and descriptions using **Claude API (Haiku)** to identify relevant tutorials, and send a curated email digest with only the most useful Claude tips and summaries.

## Workflow Summary
This workflow runs daily at 9:00 AM, fetches the latest videos from YouTube subscriptions using the YouTube Data API v3, filters for videos containing "Claude" keywords, uses **Anthropic's Claude API (Haiku model)** to analyze video content relevance and generate summaries of Claude-specific how-to content, and sends an email digest containing only videos that meet the criteria with AI-generated summaries.

**Cost:** ~$0.09/month (using Claude Haiku instead of GPT-4)

---

## Node Architecture

### 1. Trigger Node
- **Type:** Schedule Trigger
- **Configuration:**
  - Run once per day at 9:00 AM
  - Timezone: Local system time
  - **n8n Node:** `n8n-nodes-base.scheduleTrigger`

### 2. Fetch YouTube Subscriptions Activity
- **Node Type:** HTTP Request
- **Purpose:** Fetch latest videos from user's YouTube subscriptions
- **API Endpoint:** `https://www.googleapis.com/youtube/v3/activities`
- **Method:** GET
- **Authentication:** OAuth2 (YouTube Data API v3)
- **Query Parameters:**
  - `part=snippet,contentDetails`
  - `mine=true`
  - `maxResults=50` (last 50 videos from subscriptions)
  - `publishedAfter={{ $now.minus({ days: 1 }).toISO() }}` (only videos from last 24 hours)
- **n8n Node:** `n8n-nodes-base.httpRequest`

### 3. Extract Video Data
- **Node Type:** Code (JavaScript)
- **Purpose:** Parse YouTube API response and extract video details
- **Code:**
```javascript
// Parse YouTube API response
const items = $input.item.json.items || [];

// Extract video data
const videos = items
  .filter(item => item.snippet?.type === 'upload') // Only uploads
  .map(item => {
    const snippet = item.snippet;
    const videoId = item.contentDetails?.upload?.videoId;

    return {
      videoId,
      title: snippet.title || '',
      description: snippet.description || '',
      channelName: snippet.channelTitle || '',
      publishedAt: snippet.publishedAt,
      thumbnailUrl: snippet.thumbnails?.high?.url || '',
      videoUrl: `https://www.youtube.com/watch?v=${videoId}`
    };
  });

return videos.map(video => ({ json: video }));
```
- **Output:** Array of video objects
- **n8n Node:** `n8n-nodes-base.code`

### 4. Filter for Claude-Related Videos
- **Node Type:** Filter
- **Purpose:** Only keep videos that mention "Claude" in title or description
- **Filter Logic:**
  - Title contains "Claude" OR "claude" (case-insensitive)
  - OR Description contains "Claude" OR "claude"
- **Expression:**
```
{{ $json.title.toLowerCase().includes('claude') || $json.description.toLowerCase().includes('claude') }}
```
- **n8n Node:** `n8n-nodes-base.filter`

### 5. AI Content Analyzer (Claude Haiku)
- **Node Type:** Anthropic Chat Model
- **Purpose:** Analyze if video is a Claude "how to" tutorial and generate summary
- **Model:** claude-3-haiku-20240307 (fastest, cheapest)
- **System Prompt:**
```
You are a video content analyzer specializing in Claude AI tutorials. Analyze the video title and description to determine:

1. Is this a "how to" tutorial about Claude? (yes/no)
2. Does it contain actionable Claude tips or tutorials? (yes/no)
3. What specific Claude features or techniques does it cover?

Respond ONLY with valid JSON in this exact format:
{
  "is_claude_howto": true,
  "relevance_score": 8,
  "topics_covered": ["Claude Projects", "Custom Instructions"],
  "summary": "Learn how to set up Claude Projects with custom instructions for software development."
}

Rules:
- is_claude_howto: true only if it's specifically a tutorial about USING Claude
- relevance_score: 1-10, where 10 is highly relevant Claude tutorial
- topics_covered: array of 1-4 specific topics
- summary: 1-2 sentences about what you'll learn
- Only mark videos about Claude AI assistant, not other topics named "Claude"
```
- **User Message (per video):**
```
Video Title: {{ $json.title }}

Video Description: {{ $json.description }}

Channel: {{ $json.channelName }}
```
- **n8n Node:** `@n8n/n8n-nodes-langchain.lmChatAnthropic`
- **Alternative:** `n8n-nodes-base.httpRequest` to Anthropic API directly
- **Response Format:** JSON

### 6. Parse Claude Response
- **Node Type:** Code (JavaScript)
- **Purpose:** Parse Claude JSON response and merge with video data
- **Code:**
```javascript
const item = $input.item.json;

// Get Claude's response (might be in different fields depending on node used)
const claudeResponse = item.response || item.output || item.text || '';

// Try to parse JSON from Claude's response
let analysis;
try {
  // If response is wrapped in markdown code blocks, extract JSON
  const jsonMatch = claudeResponse.match(/```json\n?(.*?)\n?```/s) ||
                    claudeResponse.match(/\{.*\}/s);
  const jsonStr = jsonMatch ? jsonMatch[1] || jsonMatch[0] : claudeResponse;
  analysis = JSON.parse(jsonStr);
} catch (e) {
  // Fallback if parsing fails
  analysis = {
    is_claude_howto: false,
    relevance_score: 0,
    topics_covered: [],
    summary: 'Failed to analyze'
  };
}

// Merge with original video data
return {
  json: {
    ...item,
    is_claude_howto: analysis.is_claude_howto,
    relevance_score: analysis.relevance_score,
    topics_covered: analysis.topics_covered,
    summary: analysis.summary
  }
};
```
- **n8n Node:** `n8n-nodes-base.code`

### 7. Filter High-Quality Claude How-To Videos
- **Node Type:** Filter
- **Purpose:** Only keep videos marked as Claude how-to content
- **Filter Conditions:**
  - `{{ $json.is_claude_howto === true }}`
  - AND `{{ $json.relevance_score >= 6 }}` (out of 10)
- **n8n Node:** `n8n-nodes-base.filter`

### 8. Check if Videos Exist
- **Node Type:** IF (Conditional)
- **Purpose:** Only send email if there are relevant videos
- **Condition:** `{{ $items().length > 0 }}`
- **True Path:** Continue to email
- **False Path:** End workflow (no email sent)
- **n8n Node:** `n8n-nodes-base.if`

### 9. Format Email Body
- **Node Type:** Code (JavaScript)
- **Purpose:** Create HTML email with video summaries
- **Code:**
```javascript
const items = $input.all();
const date = new Date().toLocaleDateString('en-US', {
  month: 'long',
  day: 'numeric',
  year: 'numeric'
});

const videoBlocks = items.map(item => {
  const data = item.json;
  const topics = data.topics_covered.join(', ');

  return `
    <div style="margin: 20px 0; padding: 15px; border-left: 4px solid #4CAF50; background: #f9f9f9;">
      <h3 style="margin-top: 0;">
        <a href="${data.videoUrl}" style="color: #1a73e8; text-decoration: none;">
          ${data.title}
        </a>
      </h3>
      <p style="color: #666; font-size: 14px; margin: 8px 0;">
        <strong>Channel:</strong> ${data.channelName} |
        <strong>Published:</strong> ${new Date(data.publishedAt).toLocaleDateString()}
      </p>
      <p style="margin: 8px 0;">
        <strong style="color: #4CAF50;">Topics:</strong> ${topics}
      </p>
      <p style="margin: 8px 0; line-height: 1.5;">
        ${data.summary}
      </p>
      <p style="margin: 12px 0 0 0; font-size: 14px;">
        <strong>Relevance:</strong> ${data.relevance_score}/10 |
        <a href="${data.videoUrl}" style="color: #4CAF50; text-decoration: none; font-weight: bold;">
          Watch Now →
        </a>
      </p>
    </div>
  `;
}).join('');

const emailHtml = `
  <div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
    <h2 style="color: #333; border-bottom: 3px solid #4CAF50; padding-bottom: 10px;">
      🎥 Your Daily Claude Tips Digest
    </h2>
    <p style="color: #666; font-size: 16px;">
      ${date} - Found ${items.length} Claude tutorial${items.length > 1 ? 's' : ''} from your subscriptions
    </p>
    ${videoBlocks}
    <hr style="margin: 30px 0; border: none; border-top: 1px solid #ddd;">
    <p style="color: #999; font-size: 12px; text-align: center;">
      Generated by n8n workflow | Powered by Claude Haiku
    </p>
  </div>
`;

return {
  json: {
    subject: `🎓 Daily Claude Tips - ${date} - ${items.length} new tutorial${items.length > 1 ? 's' : ''}`,
    html: emailHtml,
    videoCount: items.length
  }
};
```
- **n8n Node:** `n8n-nodes-base.code`

### 10. Send Email
- **Node Type:** Gmail (or SMTP)
- **Purpose:** Send formatted email digest
- **Configuration:**
  - To: Your email address
  - Subject: `{{ $json.subject }}`
  - Body Type: HTML
  - Body: `{{ $json.html }}`
  - Authentication: OAuth2 (Gmail) or SMTP credentials
- **n8n Node:** `n8n-nodes-base.gmail` or `n8n-nodes-base.emailSend`

---

## Credentials & APIs

### 1. YouTube Data API v3
- **Authentication:** OAuth2
- **Required Scopes:** `https://www.googleapis.com/auth/youtube.readonly`
- **Cost:** FREE (10,000 quota units/day)
- **This workflow uses:** ~100 units/day
- **Documentation:** https://developers.google.com/youtube/v3/docs

### 2. Anthropic Claude API
- **Authentication:** API Key
- **Required:** Anthropic account with API access
- **Model:** claude-3-haiku-20240307 (recommended)
- **Cost:** ~$0.003 per run = ~$0.09/month
- **Alternative models:**
  - claude-3-5-sonnet-20241022: More accurate, ~$0.03/run = ~$0.90/month
  - claude-3-opus-20240229: Most powerful, ~$0.15/run = ~$4.50/month
- **Documentation:** https://docs.anthropic.com/claude/reference/messages_post
- **Get API Key:** https://console.anthropic.com/

### 3. Gmail API (Option A - Recommended)
- **Authentication:** OAuth2
- **Required Scopes:** `https://www.googleapis.com/auth/gmail.send`
- **Cost:** FREE
- **Documentation:** https://developers.google.com/gmail/api

### 4. SMTP Email (Option B - Alternative)
- **Authentication:** Username/Password or App Password
- **Cost:** FREE (using existing email)

---

## Cost Comparison

| Component | Cost/Month | Notes |
|-----------|-----------|-------|
| **YouTube API** | $0 | Free tier (10k quota/day) |
| **Claude Haiku** | ~$0.09 | 30 days × $0.003/day |
| **Gmail API** | $0 | Free |
| **TOTAL** | **~$0.09/month** | **97% cheaper than GPT-4 version!** |

**vs OpenAI GPT-4:** $1-3/month (11-33x more expensive)

---

## Error Handling Strategy

### Validation
1. **YouTube API Response:**
   - Check if API returns 200 status
   - Verify `items` array exists
   - Handle rate limits gracefully

2. **Claude API:**
   - Retry on timeout (max 3 attempts)
   - Handle malformed JSON responses (see Parse Claude Response code)
   - Fallback to relevance_score: 0 if parsing fails

3. **Email Send:**
   - Retry 2 times on failure
   - Log errors to workflow execution log

---

## Data Flow & Field Mapping

### Flow Diagram
```
Schedule Trigger (daily 9am)
  ↓
YouTube API (fetch subscriptions)
  ↓
Extract Video Data (title, description, url, channel, date)
  ↓
Filter (contains "Claude")
  ↓
For Each Video:
  → Claude Haiku Analysis (is it how-to? relevance? topics? summary)
  → Parse Claude Response (JSON to fields)
  ↓
Filter (is_claude_howto === true AND relevance >= 6)
  ↓
IF (videos exist?)
  → YES: Format HTML Email → Send via Gmail
  → NO: End (silent)
```

---

## Deployment & Monitoring

### Schedule
- **Frequency:** Daily at 9:00 AM
- **Expected Duration:** 1-2 minutes
- **Claude API calls:** ~5-50 per day (only videos mentioning "Claude")

### Cost Monitoring
- **Claude Haiku:** $0.25 per 1M input tokens
- **Typical video:** ~200 tokens (title + description)
- **50 videos:** ~10,000 tokens = $0.0025
- **Monthly (30 days):** ~$0.075-0.09

---

## Setup Instructions for Anthropic Claude API

### Get Your Claude API Key:

1. Go to: https://console.anthropic.com/
2. Sign up or log in
3. Click **"Get API Keys"** (or Settings → API Keys)
4. Click **"Create Key"**
5. Name it: `n8n-youtube-workflow`
6. Copy the API key (starts with `sk-ant-...`)

### Add to n8n:

1. In n8n, when you add the Anthropic node
2. Click **"Create New Credential"**
3. Paste your API key
4. Test the connection
5. Save

---

## Why Claude Haiku is Perfect for This:

✅ **Cost:** 90% cheaper than GPT-4
✅ **Speed:** Fastest Claude model (under 1 second per video)
✅ **Quality:** Excellent at text analysis and classification
✅ **JSON:** Reliable structured output
✅ **Context:** Can handle long video descriptions
✅ **Claude analyzing Claude content:** Meta! 🎯

---

**Version:** 2.0 (Anthropic Claude API)
**Last Updated:** 2025-11-08
**Estimated Build Time:** 30-40 minutes
**Estimated Monthly Cost:** ~$0.09 (vs $1-3 with GPT-4)
