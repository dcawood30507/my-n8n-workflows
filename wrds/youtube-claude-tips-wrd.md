# Workflow Resource Document (WRD)

## Workflow Overview
**Workflow Name:** YouTube Claude Tips Daily Digest
**Author:** test
**Date Created:** 2025-11-08
**Version:** 1.0

## Business Objective
Automatically monitor YouTube subscriptions daily for new videos containing Claude-specific "how to" content, analyze video titles and descriptions using AI to identify relevant tutorials, and send a curated email digest with only the most useful Claude tips and summaries.

## Workflow Summary
This workflow runs daily at 9:00 AM, fetches the latest videos from YouTube subscriptions using the YouTube Data API v3, filters for videos containing "Claude" keywords, uses OpenAI to analyze video content relevance and generate summaries of Claude-specific how-to content, and sends an email digest containing only videos that meet the criteria with AI-generated summaries.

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
- **Extracted Fields:**
  - Video ID
  - Video Title
  - Video Description
  - Channel Name
  - Published Date
  - Thumbnail URL
  - Video URL (construct from ID)
- **Output:** Array of video objects
- **n8n Node:** `n8n-nodes-base.code`

### 4. Filter for Claude-Related Videos
- **Node Type:** Filter
- **Purpose:** Only keep videos that mention "Claude" in title or description
- **Filter Logic:**
  - Title contains "Claude" OR "claude" (case-insensitive)
  - OR Description contains "Claude" OR "claude"
- **n8n Node:** `n8n-nodes-base.filter`

### 5. AI Content Analyzer (OpenAI)
- **Node Type:** OpenAI Chat Model
- **Purpose:** Analyze if video is a Claude "how to" tutorial and generate summary
- **Model:** GPT-4 or GPT-4-turbo
- **System Prompt:**
```
You are a video content analyzer specializing in Claude AI tutorials. Analyze the video title and description to determine:

1. Is this a "how to" tutorial about Claude? (yes/no)
2. Does it contain actionable Claude tips or tutorials? (yes/no)
3. What specific Claude features or techniques does it cover?

Respond in JSON format:
{
  "is_claude_howto": boolean,
  "relevance_score": number (1-10),
  "topics_covered": ["topic1", "topic2"],
  "summary": "2-3 sentence summary of what you'll learn"
}

Only mark is_claude_howto as true if the video is specifically a tutorial/how-to about using Claude, not just mentioning Claude.
```
- **User Prompt (per video):**
```
Title: {{ $json.title }}
Description: {{ $json.description }}
Channel: {{ $json.channelName }}
```
- **n8n Node:** `n8n-nodes-base.openAi`
- **Response Format:** JSON

### 6. Parse AI Response
- **Node Type:** Code (JavaScript)
- **Purpose:** Parse OpenAI JSON response and merge with video data
- **Logic:**
  - Parse JSON from AI response
  - Combine with original video data
  - Add fields: is_claude_howto, relevance_score, topics_covered, summary
- **n8n Node:** `n8n-nodes-base.code`

### 7. Filter High-Quality Claude How-To Videos
- **Node Type:** Filter
- **Purpose:** Only keep videos marked as Claude how-to content
- **Filter Conditions:**
  - `is_claude_howto === true`
  - AND `relevance_score >= 6` (out of 10)
- **n8n Node:** `n8n-nodes-base.filter`

### 8. Check if Videos Exist
- **Node Type:** IF (Conditional)
- **Purpose:** Only send email if there are relevant videos
- **Condition:** Check if array has items
- **True Path:** Continue to email
- **False Path:** End workflow (no email sent)
- **n8n Node:** `n8n-nodes-base.if`

### 9. Format Email Body
- **Node Type:** Code (JavaScript)
- **Purpose:** Create HTML email with video summaries
- **Output Format:**
```html
<h2>🎥 Your Daily Claude Tips Digest - {{ $now.toFormat('MMMM dd, yyyy') }}</h2>
<p>Found {{ $items().length }} Claude tutorials from your subscriptions:</p>

<!-- For each video -->
<div style="margin: 20px 0; padding: 15px; border-left: 4px solid #4CAF50;">
  <h3><a href="VIDEO_URL">VIDEO_TITLE</a></h3>
  <p><strong>Channel:</strong> CHANNEL_NAME | <strong>Published:</strong> DATE</p>
  <p><strong>Topics:</strong> topic1, topic2, topic3</p>
  <p><strong>Summary:</strong> AI_GENERATED_SUMMARY</p>
  <p><strong>Relevance Score:</strong> X/10</p>
  <p><a href="VIDEO_URL">Watch Now →</a></p>
</div>
```
- **n8n Node:** `n8n-nodes-base.code`

### 10. Send Email
- **Node Type:** Gmail (or SMTP)
- **Purpose:** Send formatted email digest
- **Configuration:**
  - To: Your email address
  - Subject: `🎓 Daily Claude Tips - {{ $now.toFormat('MMM dd') }} - {{ $items().length }} new tutorials`
  - Body: HTML formatted (from previous node)
  - Authentication: OAuth2 (Gmail) or SMTP credentials
- **n8n Node:** `n8n-nodes-base.gmail` or `n8n-nodes-base.emailSend`

### 11. Error Handler (Optional but Recommended)
- **Node Type:** Error Trigger
- **Purpose:** Catch any workflow errors and send notification
- **Action:** Send simple error email or log to file
- **n8n Node:** `n8n-nodes-base.errorTrigger`

---

## Credentials & APIs

### 1. YouTube Data API v3
- **Authentication:** OAuth2
- **Required Scopes:**
  - `https://www.googleapis.com/auth/youtube.readonly`
- **Setup:**
  1. Go to Google Cloud Console
  2. Enable YouTube Data API v3
  3. Create OAuth2 credentials
  4. Add to n8n credentials manager
- **Documentation:** https://developers.google.com/youtube/v3/docs

### 2. OpenAI API
- **Authentication:** API Key
- **Required:** OpenAI account with API access
- **Model:** GPT-4 or GPT-4-turbo
- **Cost Estimate:** ~$0.01-0.03 per run (50 videos analyzed)
- **Documentation:** https://platform.openai.com/docs

### 3. Gmail API (Option A - Recommended)
- **Authentication:** OAuth2
- **Required Scopes:**
  - `https://www.googleapis.com/auth/gmail.send`
- **Setup:** Use existing Google OAuth (same as YouTube)
- **Documentation:** https://developers.google.com/gmail/api

### 4. SMTP Email (Option B - Alternative)
- **Authentication:** Username/Password or App Password
- **Required:** SMTP server details
- **Common Providers:**
  - Gmail SMTP: smtp.gmail.com:587
  - Outlook: smtp.office365.com:587
  - SendGrid, Mailgun, etc.

---

## Error Handling Strategy

### Validation
1. **YouTube API Response:**
   - Check if API returns 200 status
   - Verify `items` array exists and has data
   - Handle rate limits (quota: 10,000 units/day)

2. **Video Data Extraction:**
   - Ensure required fields exist (title, description, videoId)
   - Handle missing descriptions gracefully

3. **OpenAI API:**
   - Retry on timeout (max 3 attempts)
   - Handle malformed JSON responses
   - Fallback to simplified summary if parsing fails

### Error Nodes
- **Primary Error Handler:**
  - Catch any workflow error
  - Log error details to file or database
  - Send simplified email: "Claude Tips workflow failed - check logs"

- **API Failure Handling:**
  - YouTube API down: Skip to end, send notification
  - OpenAI API down: Send videos without AI summaries (basic filter only)

### Retry Logic
- **YouTube API:** Retry 3 times with 5-second delay on failure
- **OpenAI API:** Retry 2 times with 10-second delay on timeout
- **Email Send:** Retry 2 times with 5-second delay

### Notifications
- **Success:** Daily email digest (only if videos found)
- **No Videos:** Silent (no notification needed)
- **Critical Error:** Email to admin address with error details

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
  → OpenAI Analysis (is it how-to? relevance? topics? summary)
  → Parse AI Response (JSON to fields)
  ↓
Filter (is_claude_howto === true AND relevance >= 6)
  ↓
IF (videos exist?)
  → YES: Format HTML Email → Send via Gmail
  → NO: End (silent)
```

### Field Mapping Table

| Source (YouTube API) | Intermediate | Final (Email) |
|---------------------|--------------|---------------|
| `snippet.title` | `title` | Email heading |
| `snippet.description` | `description` | Used for AI analysis |
| `contentDetails.upload.videoId` | `videoId` | Construct watch URL |
| `snippet.channelTitle` | `channelName` | Channel name in email |
| `snippet.publishedAt` | `publishedDate` | Formatted date |
| `snippet.thumbnails.high.url` | `thumbnailUrl` | Email thumbnail (optional) |
| - | `videoUrl` | `https://youtube.com/watch?v={videoId}` |
| AI Response: `is_claude_howto` | `is_claude_howto` | Filter criteria |
| AI Response: `relevance_score` | `relevance_score` | Display in email |
| AI Response: `topics_covered` | `topics_covered` | Display as tags |
| AI Response: `summary` | `summary` | Main content in email |

---

## Deployment & Monitoring

### Schedule
- **Frequency:** Daily
- **Time:** 9:00 AM local time
- **Timezone:** System default (or specify: America/New_York, etc.)
- **Execution Window:** Should complete in 2-5 minutes

### Monitoring
- **Success Metric:** Email delivered with X videos
- **Logs to Check:**
  - YouTube API response (how many videos fetched)
  - Claude filter results (how many matched)
  - AI analysis (how many passed relevance check)
  - Email sent (success/failure)

### Performance Considerations
- **YouTube API Quota:** 10,000 units/day
  - This workflow uses ~100 units per run
  - Can run 100 times/day before hitting quota
- **OpenAI Costs:**
  - Estimate 50 videos/day = ~$0.01-0.03/day = ~$0.90/month
- **Execution Time:**
  - YouTube API: 1-2 seconds
  - AI analysis (50 videos): 30-60 seconds
  - Email send: 1-2 seconds
  - **Total:** ~1-2 minutes

### Testing Strategy
1. **Manual Trigger Test:**
   - Change schedule to manual trigger initially
   - Run with `publishedAfter` set to last 7 days (more test data)
   - Verify email format and content

2. **Dry Run (No Email):**
   - Disable email node
   - Check filtered results and AI summaries
   - Verify relevance scores are accurate

3. **Production Deployment:**
   - Set schedule to daily 9 AM
   - Monitor for 3 days
   - Adjust relevance score threshold if needed (currently 6/10)

---

## Configuration Variables

### Adjustable Parameters
1. **YouTube Fetch Window:** Currently 24 hours, can change to 2-7 days
2. **Max Videos to Fetch:** Currently 50, can increase to 100
3. **Relevance Threshold:** Currently 6/10, adjust based on results
4. **OpenAI Model:** GPT-4-turbo (faster/cheaper) vs GPT-4 (more accurate)
5. **Email Time:** Currently 9 AM, adjust to preference

### Environment Variables (Optional)
```
YOUTUBE_FETCH_DAYS=1
MAX_VIDEOS=50
RELEVANCE_THRESHOLD=6
OPENAI_MODEL=gpt-4-turbo
RECIPIENT_EMAIL=your.email@example.com
```

---

## Sample AI Analysis Output

### Example 1: Relevant Video
```json
{
  "is_claude_howto": true,
  "relevance_score": 9,
  "topics_covered": [
    "Claude Projects",
    "Custom Instructions",
    "Multi-file Editing"
  ],
  "summary": "Learn how to set up Claude Projects with custom instructions for software development. Covers project organization, adding knowledge bases, and multi-file editing workflows."
}
```

### Example 2: Not Relevant
```json
{
  "is_claude_howto": false,
  "relevance_score": 2,
  "topics_covered": ["AI News", "Product Announcements"],
  "summary": "General AI news roundup that briefly mentions Claude among other AI tools. Not a tutorial."
}
```

---

## Future Enhancements (V2)

1. **Smart Deduplication:**
   - Track previously analyzed videos in database
   - Avoid re-analyzing same videos

2. **User Preferences:**
   - Allow specifying topics of interest (coding, writing, productivity)
   - Custom relevance thresholds per topic

3. **Digest Formatting:**
   - Group by topic category
   - Add "Top Pick of the Day" based on highest relevance

4. **Multi-Channel:**
   - Send to Slack in addition to email
   - Create Trello cards for videos to watch later

5. **Watchlist Integration:**
   - Automatically add high-scoring videos to YouTube Watch Later playlist

6. **Analytics:**
   - Track which types of videos score highest
   - Monthly summary of most useful channels

---

## Quick Reference: Required Credentials

Before building this workflow in n8n, ensure you have:

✅ **YouTube Data API v3:**
- [ ] Google Cloud project created
- [ ] YouTube Data API enabled
- [ ] OAuth2 credentials configured
- [ ] Credentials added to n8n

✅ **OpenAI API:**
- [ ] OpenAI account created
- [ ] API key generated
- [ ] Billing/credits set up
- [ ] API key added to n8n

✅ **Gmail/Email:**
- [ ] Gmail OAuth2 configured (recommended)
- [ ] OR SMTP credentials ready
- [ ] Test email sent successfully

---

## Notes for Claude Desktop

When you paste this WRD into Claude Desktop with n8n-mcp enabled:

1. **Ask Claude to:**
   ```
   Build this workflow according to the WRD above. Use native n8n nodes
   where possible instead of code nodes. Generate the complete workflow JSON.
   ```

2. **Claude will:**
   - Search for the correct n8n nodes
   - Build the workflow structure
   - Set up node connections
   - Generate the JSON you can import to n8n

3. **You'll need to:**
   - Import the JSON into n8n
   - Add your API credentials (YouTube, OpenAI, Gmail)
   - Test with manual trigger first
   - Adjust relevance threshold based on results

---

**Version:** 1.0
**Last Updated:** 2025-11-08
**Estimated Build Time:** 20-30 minutes
**Estimated Monthly Cost:** ~$1-3 (OpenAI API usage)
