# My n8n Workflows

Personal collection of n8n workflow automations, Workflow Resource Documents (WRDs), and Claude Code skills for building workflows.

## 📁 Repository Structure

```
my-n8n-workflows/
├── .claude/
│   └── skills/
│       └── n8n-workflow-builder.md    # Claude skill for generating workflows
├── workflows/                          # Generated n8n workflow JSON files
├── wrds/                              # Workflow Resource Documents
│   ├── simple-test-workflow-wrd.md
│   ├── youtube-claude-tips-wrd.md     # OpenAI version
│   ├── youtube-claude-tips-wrd-anthropic.md  # Claude API version
│   └── youtube-claude-tips-wrd-gemini.md     # Gemini version (FREE)
├── docs/                              # Setup guides and documentation
└── README.md                          # This file
```

## 🚀 Quick Start

### Prerequisites

- **n8n** installed (Docker or npm)
- **Claude Code** or **Claude Desktop** with n8n-mcp configured
- API credentials for integrations you want to use

### Using the n8n Workflow Builder Skill

The `.claude/skills/n8n-workflow-builder.md` skill enables Claude Code to generate production-ready n8n workflows from WRDs.

**To use:**
1. Provide a WRD (Workflow Resource Document) or describe what you want to automate
2. Claude will generate the workflow JSON
3. Import the JSON into your n8n instance

### Local n8n Configuration

- **Version:** 1.118.2
- **URL:** http://localhost:5678
- **Docker Container:** `n8n`
- **Data Location:** `~/.n8n`

## 📋 Available Workflows

### 1. Simple Test Workflow
**WRD:** `wrds/simple-test-workflow-wrd.md`
- **Purpose:** Test n8n workflow generation
- **Features:** Manual trigger, conditional logic, data transformation
- **Cost:** FREE (no external APIs)
- **Complexity:** Beginner

### 2. YouTube Claude Tips Daily Digest
**WRDs:**
- `wrds/youtube-claude-tips-wrd-gemini.md` ⭐ **Recommended (FREE)**
- `wrds/youtube-claude-tips-wrd-anthropic.md` (~$0.09/month)
- `wrds/youtube-claude-tips-wrd.md` (OpenAI - $1-3/month)

**Purpose:** Daily email digest of Claude tutorial videos from YouTube subscriptions

**Features:**
- Fetches latest videos from YouTube subscriptions
- AI analysis to identify Claude "how to" tutorials
- Relevance scoring and topic extraction
- HTML email with summaries
- Runs daily at 9 AM

**APIs Required:**
- YouTube Data API v3 (OAuth2 - FREE)
- Google Gemini API (API Key - FREE)
- Gmail API (OAuth2 - FREE)

**Total Cost:** $0/month using Gemini Flash

## 🔧 Setup Instructions

### 1. Import Workflow to n8n

1. Open n8n: http://localhost:5678
2. Click **"+ Add workflow"**
3. Click **⋮** menu → **"Import from JSON"**
4. Select generated workflow JSON
5. Click **"Import"**

### 2. Configure Credentials

After importing, you'll need to add credentials for:

#### YouTube Data API (OAuth2)
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create project → Enable YouTube Data API v3
3. Create OAuth2 credentials
4. Add to n8n credentials

#### Google Gemini API (API Key)
1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Create API Key
3. Add to n8n credentials (HTTP Header Auth with `x-goog-api-key`)

#### Gmail API (OAuth2)
1. Use same Google Cloud project as YouTube
2. Enable Gmail API
3. Add OAuth2 credentials to n8n

### 3. Test Workflow

1. Change trigger to **Manual** initially
2. Click **"Test workflow"**
3. Verify each node executes correctly
4. Check output and email
5. Switch to **Schedule** trigger when ready

## 💡 Creating New Workflows

### Using WRDs (Workflow Resource Documents)

WRDs are structured documents that describe workflow requirements. They include:
- Business objective
- Node architecture
- API credentials needed
- Error handling strategy
- Data flow mapping

**To create a workflow:**

1. Write a WRD (or use Claude to help create one)
2. Use the n8n-workflow-builder skill in Claude Code
3. Claude generates the complete workflow JSON
4. Import to n8n and configure credentials

**Example:**
```
I want to build a workflow that monitors RSS feeds and posts summaries to Slack daily.
```

Claude will:
1. Create a detailed WRD
2. Generate the workflow JSON
3. Provide setup instructions
4. Document required credentials

## 📊 Cost Estimates

| Workflow | Monthly Cost | Notes |
|----------|-------------|-------|
| Simple Test | $0 | No external APIs |
| YouTube Tips (Gemini) | $0 | FREE tier |
| YouTube Tips (Claude) | ~$0.09 | Claude Haiku API |
| YouTube Tips (OpenAI) | ~$1-3 | GPT-4 pricing |

## 🛠️ Troubleshooting

### n8n Not Running
```bash
docker ps | grep n8n
# If not running:
docker start n8n
```

### Credential Errors
- Verify OAuth2 redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
- Check API keys are valid
- Ensure proper scopes are enabled

### Workflow Import Errors
- Validate JSON syntax
- Check n8n version compatibility (1.118.2+)
- Review error messages in n8n UI

## 📚 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n MCP Server](https://github.com/czlonkowski/n8n-mcp)
- [YouTube Data API](https://developers.google.com/youtube/v3)
- [Google Gemini API](https://ai.google.dev/gemini-api/docs)
- [Gmail API](https://developers.google.com/gmail/api)

## 🤝 Contributing

This is a personal repository, but feel free to:
- Fork and adapt workflows for your needs
- Submit suggestions via issues
- Share your own WRDs

## 📝 License

MIT License - Feel free to use and modify for your own projects.

---

**Generated with Claude Code** | Last updated: 2025-11-08
