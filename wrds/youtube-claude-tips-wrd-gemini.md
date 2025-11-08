# Workflow Resource Document (WRD)

## Workflow Overview
**Workflow Name:** YouTube Claude Tips Daily Digest (Gemini Flash - FREE)
**Author:** test
**Date Created:** 2025-11-08
**Version:** 3.0 (Using Google Gemini Flash)

## Business Objective
Automatically monitor YouTube subscriptions daily for new videos containing Claude-specific "how to" content, analyze video titles and descriptions using **Google Gemini Flash** (FREE) to identify relevant tutorials, and send a curated email digest with only the most useful Claude tips and summaries.

## Workflow Summary
This workflow runs daily at 9:00 AM, fetches the latest videos from YouTube subscriptions using the YouTube Data API v3, filters for videos containing "Claude" keywords, uses **Google Gemini 1.5 Flash** to analyze video content relevance and generate summaries of Claude-specific how-to content, and sends an email digest containing only videos that meet the criteria with AI-generated summaries.

**Total Cost:** $0/month (completely FREE using Gemini Flash free tier)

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

### 5. AI Content Analyzer (Gemini Flash)
- **Node Type:** Google Gemini Chat Model
- **Purpose:** Analyze if video is a Claude "how to" tutorial and generate summary
- **Model:** gemini-1.5-flash (fastest, FREE)
- **System Instruction:**
```
You are a video content analyzer specializing in Claude AI tutorials. Analyze the video title and description to determine:

1. Is this a "how to" tutorial about Claude? (yes/no)
2. Does it contain actionable Claude tips or tutorials? (yes/no)
3. What specific Claude features or techniques does it cover?

Respond ONLY with valid JSON in this exact format (no markdown, no code blocks):
{
  "is_claude_howto": true,
  "relevance_score": 8,
  "topics_covered": ["Claude Projects", "Custom Instructions"],
  "summary": "Learn how to set up Claude Projects with custom instructions for software development."
}

Rules:
- is_claude_howto: true only if it's specifically a tutorial about USING Claude AI assistant
- relevance_score: 1-10, where 10 is highly relevant Claude tutorial
- topics_covered: array of 1-4 specific topics/features covered
- summary: 1-2 sentences about what you'll learn from this video
- Only mark videos about Claude AI assistant (Anthropic), not other topics named "Claude"
- Ignore videos that just mention Claude briefly - must be a tutorial/how-to
```
- **User Message (per video):**
```
Analyze this YouTube video:

Title: {{ $json.title }}

Description: {{ $json.description }}

Channel: {{ $json.channelName }}

Is this a Claude AI tutorial? Respond with JSON only.
```
- **n8n Node:** `@n8n/n8n-nodes-langchain.lmChatGoogleGemini`
- **Temperature:** 0.1 (more consistent JSON output)
- **Response Format:** text (we'll parse JSON from it)

### 6. Parse Gemini Response
- **Node Type:** Code (JavaScript)
- **Purpose:** Parse Gemini JSON response and merge with video data
- **Code:**
```javascript
const item = $input.item.json;

// Get Gemini's response (could be in different fields)
let geminiResponse = item.response || item.output || item.text || '';

// If it's an object with a text field, extract it
if (typeof geminiResponse === 'object' && geminiResponse.text) {
  geminiResponse = geminiResponse.text;
}

// Parse JSON from response
let analysis;
try {
  // Remove markdown code blocks if present
  let jsonStr = geminiResponse.trim();

  // Remove ```json and ``` wrappers
  jsonStr = jsonStr.replace(/```json\s*/g, '').replace(/```\s*/g, '');

  // Find JSON object
  const jsonMatch = jsonStr.match(/\{[\s\S]*\}/);
  if (jsonMatch) {
    jsonStr = jsonMatch[0];
  }

  analysis = JSON.parse(jsonStr);

  // Validate required fields
  if (typeof analysis.is_claude_howto !== 'boolean') {
    throw new Error('Invalid is_claude_howto field');
  }

} catch (e) {
  // Fallback if parsing fails
  console.error('Failed to parse Gemini response:', e.message);
  analysis = {
    is_claude_howto: false,
    relevance_score: 0,
    topics_covered: [],
    summary: 'Failed to analyze - parsing error'
  };
}

// Merge with original video data
return {
  json: {
    videoId: item.videoId,
    title: item.title,
    description: item.description,
    channelName: item.channelName,
    publishedAt: item.publishedAt,
    thumbnailUrl: item.thumbnailUrl,
    videoUrl: item.videoUrl,
    is_claude_howto: analysis.is_claude_howto,
    relevance_score: analysis.relevance_score || 0,
    topics_covered: analysis.topics_covered || [],
    summary: analysis.summary || 'No summary available'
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
  const topics = (data.topics_covered || []).join(', ');
  const publishDate = new Date(data.publishedAt).toLocaleDateString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric'
  });

  return `
    <div style="margin: 20px 0; padding: 15px; border-left: 4px solid #4285f4; background: #f8f9fa;">
      <h3 style="margin-top: 0;">
        <a href="${data.videoUrl}" style="color: #1a73e8; text-decoration: none;">
          ${data.title}
        </a>
      </h3>
      <p style="color: #5f6368; font-size: 14px; margin: 8px 0;">
        <strong>Channel:</strong> ${data.channelName} |
        <strong>Published:</strong> ${publishDate}
      </p>
      ${topics ? `<p style="margin: 8px 0;">
        <strong style="color: #1967d2;">Topics:</strong> ${topics}
      </p>` : ''}
      <p style="margin: 8px 0; line-height: 1.5; color: #202124;">
        ${data.summary}
      </p>
      <p style="margin: 12px 0 0 0; font-size: 14px;">
        <strong>Relevance:</strong> ${data.relevance_score}/10 |
        <a href="${data.videoUrl}" style="color: #1967d2; text-decoration: none; font-weight: bold;">
          Watch Now →
        </a>
      </p>
    </div>
  `;
}).join('');

const emailHtml = `
  <div style="font-family: 'Google Sans', Arial, sans-serif; max-width: 600px; margin: 0 auto;">
    <h2 style="color: #202124; border-bottom: 3px solid #4285f4; padding-bottom: 10px;">
      🎥 Your Daily Claude Tips Digest
    </h2>
    <p style="color: #5f6368; font-size: 16px;">
      ${date} - Found ${items.length} Claude tutorial${items.length > 1 ? 's' : ''} from your subscriptions
    </p>
    ${videoBlocks}
    <hr style="margin: 30px 0; border: none; border-top: 1px solid #dadce0;">
    <p style="color: #80868b; font-size: 12px; text-align: center;">
      Generated by n8n workflow | Powered by Google Gemini Flash ✨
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
- **Setup:** Google Cloud Console
- **Documentation:** https://developers.google.com/youtube/v3/docs

### 2. Google Gemini API
- **Authentication:** API Key
- **Model:** gemini-1.5-flash (recommended)
- **Cost:** **FREE** ✅
- **Free Tier Limits:**
  - 15 requests per minute
  - 1 million requests per day
  - 1,500 requests per day (free tier)
- **This workflow uses:** ~5-50 requests/day (well within limits)
- **Get API Key:** https://aistudio.google.com/apikey
- **Documentation:** https://ai.google.dev/gemini-api/docs
- **Alternative models:**
  - gemini-1.5-pro: More accurate, still FREE (2 RPM limit)
  - gemini-1.0-pro: Older, still FREE

### 3. Gmail API (Option A - Recommended)
- **Authentication:** OAuth2
- **Required Scopes:** `https://www.googleapis.com/auth/gmail.send`
- **Cost:** FREE
- **Setup:** Same Google Cloud project as YouTube
- **Documentation:** https://developers.google.com/gmail/api

### 4. SMTP Email (Option B - Alternative)
- **Authentication:** Username/Password or App Password
- **Cost:** FREE (using existing email)
- **Gmail SMTP:** smtp.gmail.com:587 (need App Password)

---

## Cost Comparison

| Component | Cost/Month | Notes |
|-----------|-----------|-------|
| **YouTube API** | $0 | Free tier (10k quota/day) |
| **Gemini Flash** | $0 | FREE tier (1,500 requests/day) |
| **Gmail API** | $0 | Free |
| **TOTAL** | **$0/month** | **100% FREE! 🎉** |

**vs Claude API:** $0.09/month
**vs OpenAI GPT-4:** $1-3/month

---

## Setup Instructions

### 1. Get Gemini API Key (5 minutes)

1. Go to: https://aistudio.google.com/apikey
2. Sign in with Google account
3. Click **"Create API Key"**
4. Select Google Cloud project (or create new one)
   - If creating new: Name it "n8n-workflows"
5. Copy the API key (starts with `AIza...`)
6. **Important:** Keep this key secure!

### 2. Add Gemini to n8n

1. In your n8n workflow, add a **Google Gemini** node
2. Click **"Create New Credential"**
3. Paste your API key
4. Save credential
5. Test connection ✅

---

## Error Handling Strategy

### Validation
1. **YouTube API Response:**
   - Check if API returns 200 status
   - Verify `items` array exists
   - Handle rate limits gracefully (10k quota/day)

2. **Gemini API:**
   - Handle rate limits (15 requests/minute)
   - Retry on timeout (max 2 attempts with 5s delay)
   - Fallback to relevance_score: 0 if JSON parsing fails
   - Log parsing errors for debugging

3. **Email Send:**
   - Retry 2 times on failure with 5s delay
   - Log errors to workflow execution

### Retry Logic
- **YouTube API:** Retry 3 times with 5-second delay
- **Gemini API:** Retry 2 times with 5-second delay (respects rate limits)
- **Email Send:** Retry 2 times with 5-second delay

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
  → Gemini Flash Analysis (is it how-to? relevance? topics? summary)
  → Parse Gemini Response (extract JSON, merge with video data)
  ↓
Filter (is_claude_howto === true AND relevance >= 6)
  ↓
IF (videos exist?)
  → YES: Format HTML Email → Send via Gmail
  → NO: End (silent)
```

### Field Evolution Table

| Stage | Fields Available |
|-------|-----------------|
| **YouTube API** | `items` (raw API response) |
| **Extract Video Data** | `videoId`, `title`, `description`, `channelName`, `publishedAt`, `thumbnailUrl`, `videoUrl` |
| **Filter Claude** | (same fields, filtered subset) |
| **Gemini Analysis** | + `response` (Gemini text output) |
| **Parse Response** | + `is_claude_howto`, `relevance_score`, `topics_covered`, `summary` |
| **Filter Quality** | (same fields, high-quality subset) |
| **Format Email** | + `subject`, `html`, `videoCount` |

---

## Deployment & Monitoring

### Schedule
- **Frequency:** Daily at 9:00 AM local time
- **Expected Duration:** 1-2 minutes
- **Gemini API calls:** ~5-50 per day (only Claude-related videos)

### Free Tier Monitoring
- **Gemini Flash Limits:**
  - 15 requests per minute (workflow uses ~1-10/minute)
  - 1,500 requests per day (workflow uses ~5-50/day)
  - **You're well within limits!** ✅

### Performance Estimates
- **YouTube API:** 1-2 seconds
- **Extract & Filter:** < 1 second
- **Gemini Analysis (10 videos):** 5-10 seconds
- **Email Format & Send:** 1-2 seconds
- **Total:** ~10-20 seconds per run

---

## Testing Strategy

### Phase 1: Manual Testing
1. Change trigger to **Manual Trigger** initially
2. Set `publishedAfter` to last 7 days (more test data)
3. Run workflow manually
4. Check each node's output:
   - YouTube fetch: Got videos?
   - Filter: Found Claude mentions?
   - Gemini: Valid JSON responses?
   - Email: Formatted correctly?

### Phase 2: Dry Run
1. Disable email node
2. Run with real schedule (9 AM)
3. Monitor for 2-3 days
4. Verify Gemini analyses are accurate
5. Adjust relevance threshold if needed (currently 6/10)

### Phase 3: Production
1. Enable email node
2. Monitor for first week
3. Fine-tune:
   - Relevance score threshold (6/10 is good starting point)
   - Email formatting preferences
   - Schedule time if needed

---

## Advantages of Gemini Flash

✅ **Cost:** 100% FREE (vs $0.09-3/month for alternatives)
✅ **Speed:** Very fast responses (< 1 second per video)
✅ **Quality:** Excellent at text classification and summarization
✅ **JSON Mode:** Reliable structured output
✅ **Context:** Can handle long video descriptions (1M token context)
✅ **Rate Limits:** Very generous for this use case (1,500/day)
✅ **Integration:** Native n8n support via LangChain
✅ **Google Ecosystem:** Same account as YouTube API

---

## Troubleshooting

### Common Issues

**Issue 1: Gemini returns markdown code blocks**
- **Symptom:** JSON wrapped in ```json ... ```
- **Solution:** Parse code handles this (removes markdown)
- **Already fixed in node 6**

**Issue 2: Rate limit hit**
- **Symptom:** 429 error from Gemini
- **Solution:** Add 1-second delay between videos
- **Fix:** Modify workflow to batch process with delays

**Issue 3: Invalid JSON from Gemini**
- **Symptom:** Parse error in node 6
- **Solution:** Fallback to relevance_score: 0 (already handled)
- **Debug:** Check Gemini response in execution log

**Issue 4: No videos found**
- **Symptom:** Email never sent
- **Cause:** No Claude-related videos in last 24 hours (normal!)
- **Test:** Change `publishedAfter` to last 7 days for testing

---

## Configuration Variables

### Adjustable Parameters

1. **Fetch Window:** Default 24 hours
   - Change: `$now.minus({ days: 1 })` to `$now.minus({ days: 7 })`
   - Use for testing or weekly digest

2. **Max Videos:** Default 50
   - Change: `maxResults=50` to `maxResults=100`
   - More videos = more Gemini calls

3. **Relevance Threshold:** Default 6/10
   - Change in Filter node: `{{ $json.relevance_score >= 6 }}`
   - Lower = more results, higher = stricter filtering

4. **Schedule Time:** Default 9 AM
   - Change in Schedule Trigger node
   - Pick your preferred time

5. **Gemini Model:** Default gemini-1.5-flash
   - Alternative: gemini-1.5-pro (more accurate, still FREE)
   - Change in Gemini node settings

---

## Next Steps After Building

Once this workflow is running:

1. **Monitor First Week:**
   - Check email quality
   - Verify relevance scores are accurate
   - Adjust threshold if needed

2. **Optional Enhancements:**
   - Add videos to YouTube Watch Later playlist
   - Send to Slack channel
   - Create Trello cards for videos to watch
   - Store in database for later review

3. **Build Similar Workflows:**
   - Monitor for other topics (AI tools, coding tips, etc.)
   - Adapt for different platforms (Twitter, Reddit, etc.)
   - Create custom news aggregators

---

## Quick Reference: Required Setup

**Before generating workflow, ensure you have:**

✅ **YouTube Data API:**
- [ ] Google Cloud project created
- [ ] YouTube Data API v3 enabled
- [ ] OAuth2 credentials configured

✅ **Gemini API:**
- [ ] API key from aistudio.google.com
- [ ] API key saved securely

✅ **Gmail:**
- [ ] OAuth2 configured OR
- [ ] SMTP app password ready

---

## Notes for Claude Desktop

When you paste this WRD into Claude Desktop with n8n-mcp:

**Prompt to use:**
```
Build this workflow according to the WRD above.
Use the Google Gemini Chat Model node for AI analysis.
Use native n8n nodes where possible.
Generate the complete workflow JSON that I can import into n8n.
```

**Claude Desktop will:**
1. Search for correct n8n nodes
2. Configure Gemini node with proper prompts
3. Set up all connections
4. Generate importable JSON

**You will:**
1. Import JSON to n8n
2. Add credentials (YouTube OAuth, Gemini API key, Gmail)
3. Test manually first
4. Deploy to production schedule

---

**Version:** 3.0 (Google Gemini Flash)
**Last Updated:** 2025-11-08
**Estimated Build Time:** 30-40 minutes
**Estimated Monthly Cost:** **$0 (100% FREE!)** 🎉
**Recommended for:** Anyone wanting full AI-powered analysis at zero cost
