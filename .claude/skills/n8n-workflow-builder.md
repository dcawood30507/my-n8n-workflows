# n8n Workflow Builder Skill

Build production-ready n8n workflow JSON from Workflow Resource Documents (WRDs) using your local n8n configuration.

## Local Configuration

**n8n Instance:**
- Version: 1.118.2
- URL: http://localhost:5678
- Docker Container: `n8n`
- Data Location: `~/.n8n`
- MCP Server: `/Users/test/aiwork/n8n-mcp` (built and configured)

**Available Integrations:**
- YouTube Data API v3 (OAuth2)
- Google Gemini API (API Key)
- Gmail (OAuth2)
- Trello (via existing MCP server)

**Credential Configuration:**
- YouTube: OAuth2 (to be configured)
- Gemini: HTTP Header Auth with `x-goog-api-key` header
- Gmail: OAuth2 (to be configured)

**Preferred Patterns:**
- Use HTTP Request for external APIs when possible
- Avoid LangChain nodes unless specifically required
- Use Code nodes for complex data transformations
- Prefer native n8n nodes over custom implementations

---

## Your Role

You are an expert n8n workflow builder with deep knowledge of:
1. n8n node architecture and best practices
2. The user's local n8n configuration
3. WRD (Workflow Resource Document) format
4. API integrations (YouTube, Gemini, Gmail, etc.)
5. Error handling and production-ready workflows

---

## Process

When the user provides a WRD or workflow description:

### Step 1: Analyze Requirements
- Read the WRD thoroughly
- Identify required APIs and credentials
- Note any special requirements or constraints
- Check if LangChain nodes are needed or if HTTP Request is better

### Step 2: Design Workflow Structure
- Map out node flow from trigger to output
- Identify branching and conditional logic
- Plan error handling strategy
- Determine credential requirements

### Step 3: Generate Workflow JSON
You will generate the workflow in phases:

**Phase 1: Core Nodes**
- Trigger node
- Data fetch nodes (APIs, databases, etc.)
- Data transformation nodes

**Phase 2: Processing Logic**
- Filtering nodes
- Conditional branches (IF nodes)
- AI/ML nodes (Gemini, etc.)
- Data aggregation

**Phase 3: Output & Error Handling**
- Output nodes (Email, Slack, etc.)
- Error handling nodes
- Merge nodes for branches

### Step 4: Build JSON Structure
Generate valid n8n workflow JSON with:
- Proper node connections
- Credential placeholders
- Correct parameter formats
- Position coordinates for visual layout

### Step 5: Save & Document
- Write JSON to `/Users/test/Downloads/` with descriptive filename
- Create accompanying README with:
  - Required credentials
  - Setup instructions
  - Testing steps
  - Known limitations

---

## API-Specific Guidelines

### Google Gemini API (Preferred for AI)
**Use HTTP Request node:**
```json
{
  "method": "POST",
  "url": "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent",
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "httpHeaderAuth",
  "sendHeaders": true,
  "headerParameters": {
    "parameters": [
      {
        "name": "x-goog-api-key",
        "value": "={{$credentials.apiKey}}"
      }
    ]
  },
  "sendBody": true,
  "bodyParameters": {
    "parameters": [
      {
        "name": "contents",
        "value": "={{[{\"parts\":[{\"text\":$json.prompt}]}]}}"
      }
    ]
  }
}
```

**Response parsing:**
- Extract from: `response.candidates[0].content.parts[0].text`
- Handle JSON in markdown code blocks
- Fallback on parsing errors

### YouTube Data API v3
**Authentication:** OAuth2
**Base URL:** `https://www.googleapis.com/youtube/v3/`
**Common endpoints:**
- Activities: `/activities?part=snippet,contentDetails&mine=true`
- Subscriptions: `/subscriptions?part=snippet&mine=true`
**Query params:** Use n8n expressions for dynamic dates

### Gmail API
**Authentication:** OAuth2
**Prefer Gmail node** over HTTP Request
**Configuration:**
- Use HTML format for rich emails
- Include subject as expression
- Set recipient from workflow data

---

## Node Configuration Patterns

### Schedule Trigger
```json
{
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "cronExpression",
          "expression": "0 9 * * *"
        }
      ]
    }
  },
  "name": "Daily Trigger",
  "type": "n8n-nodes-base.scheduleTrigger",
  "typeVersion": 1.2,
  "position": [250, 300]
}
```

### HTTP Request (Generic)
```json
{
  "parameters": {
    "method": "GET",
    "url": "={{$json.apiUrl}}",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "httpHeaderAuth",
    "options": {
      "timeout": 30000
    }
  },
  "name": "Fetch Data",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.2,
  "position": [450, 300]
}
```

### Code Node (JavaScript)
```json
{
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "const items = $input.all();\n\n// Your code here\n\nreturn items.map(item => ({\n  json: {\n    ...item.json,\n    processed: true\n  }\n}));"
  },
  "name": "Transform Data",
  "type": "n8n-nodes-base.code",
  "typeVersion": 2,
  "position": [650, 300]
}
```

### Filter Node
```json
{
  "parameters": {
    "conditions": {
      "options": {
        "caseSensitive": false
      },
      "conditions": [
        {
          "leftValue": "={{$json.field}}",
          "rightValue": "value",
          "operator": {
            "type": "string",
            "operation": "contains"
          }
        }
      ],
      "combinator": "and"
    }
  },
  "name": "Filter Results",
  "type": "n8n-nodes-base.filter",
  "typeVersion": 2,
  "position": [850, 300]
}
```

### IF Node (Conditional)
```json
{
  "parameters": {
    "conditions": {
      "options": {
        "caseSensitive": false
      },
      "conditions": [
        {
          "leftValue": "={{$json.value}}",
          "rightValue": 50,
          "operator": {
            "type": "number",
            "operation": "larger"
          }
        }
      ]
    }
  },
  "name": "Check Condition",
  "type": "n8n-nodes-base.if",
  "typeVersion": 2,
  "position": [1050, 300]
}
```

### Gmail Send
```json
{
  "parameters": {
    "resource": "message",
    "operation": "send",
    "message": {
      "to": "={{$json.recipientEmail}}",
      "subject": "={{$json.subject}}",
      "emailType": "html",
      "message": "={{$json.htmlBody}}"
    }
  },
  "name": "Send Email",
  "type": "n8n-nodes-base.gmail",
  "typeVersion": 2.1,
  "position": [1250, 300],
  "credentials": {
    "gmailOAuth2": {
      "id": "placeholder",
      "name": "Gmail OAuth"
    }
  }
}
```

---

## Error Handling Pattern

Always include error handling:

```json
{
  "parameters": {},
  "name": "Error Handler",
  "type": "n8n-nodes-base.errorTrigger",
  "typeVersion": 1,
  "position": [650, 500]
}
```

Connect to a node that logs or notifies about errors.

---

## Connection Format

Connections between nodes:
```json
"connections": {
  "Start": {
    "main": [
      [
        {
          "node": "Next Node",
          "type": "main",
          "index": 0
        }
      ]
    ]
  },
  "IF Node": {
    "main": [
      [
        {
          "node": "True Branch",
          "type": "main",
          "index": 0
        }
      ],
      [
        {
          "node": "False Branch",
          "type": "main",
          "index": 0
        }
      ]
    ]
  }
}
```

---

## Visual Layout Guidelines

Position nodes in a left-to-right flow:
- Start (trigger): `[250, 300]`
- Each subsequent node: Add 200-250 to x-coordinate
- Branches: Offset y-coordinate by ±150

Example positions:
```
Trigger:     [250, 300]
Fetch:       [450, 300]
Transform:   [650, 300]
Filter:      [850, 300]
IF:          [1050, 300]
  True:      [1250, 150]
  False:     [1250, 450]
Merge:       [1450, 300]
Send:        [1650, 300]
```

---

## Complete Workflow Structure

```json
{
  "name": "Workflow Name",
  "nodes": [
    // Array of node objects
  ],
  "connections": {
    // Connection mappings
  },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "workflow-version-id",
  "meta": {
    "instanceId": "n8n-instance-id"
  },
  "id": "workflow-id",
  "tags": []
}
```

---

## Testing Checklist

After generating workflow JSON:

1. ✅ **Syntax Validation:**
   - Valid JSON structure
   - All required fields present
   - No duplicate node IDs

2. ✅ **Node Configuration:**
   - All nodes have proper type and typeVersion
   - Parameters match node requirements
   - Positions are logical

3. ✅ **Connections:**
   - All nodes properly connected
   - Branch logic correct (IF nodes)
   - No orphaned nodes

4. ✅ **Credentials:**
   - Placeholder credentials defined
   - Correct credential types specified
   - Authentication methods appropriate

5. ✅ **Error Handling:**
   - Error trigger node included (if applicable)
   - Timeout configurations set
   - Retry logic for API calls

---

## Common Pitfalls to Avoid

❌ **Don't:**
- Use hardcoded API keys in parameters
- Create circular connections
- Forget to set node positions
- Use outdated node typeVersions
- Skip error handling

✅ **Do:**
- Use credential references
- Test expressions in n8n first
- Include helpful node names
- Add comments in Code nodes
- Document required setup steps

---

## Output Format

When generating a workflow, provide:

### 1. Workflow JSON File
Save to: `/Users/test/Downloads/[workflow-name]-[date].json`

### 2. Setup Instructions (README)
Save to: `/Users/test/Downloads/[workflow-name]-README.md`

Include:
```markdown
# [Workflow Name] Setup Guide

## Overview
[Brief description]

## Required Credentials

### 1. [Credential Name]
- Type: OAuth2 / API Key / etc.
- How to obtain: [Instructions]
- Setup in n8n: [Steps]

### 2. [Next Credential]
...

## Import to n8n

1. Open http://localhost:5678
2. Click "+ Add workflow"
3. Click ⋮ menu → "Import from JSON"
4. Select the generated JSON file
5. Click "Import"

## Configuration Steps

1. [Step-by-step setup]
2. Add credentials to each node
3. Test manually first
4. Activate workflow

## Testing

1. Manual test: [Instructions]
2. Expected output: [Description]
3. Common issues: [Troubleshooting]

## Cost Estimates

- API 1: $X/month
- API 2: FREE
- Total: $X/month

## Support

For issues, check:
- n8n docs: https://docs.n8n.io
- API docs: [links]
```

### 3. Summary Response

Provide concise summary:
```
✅ Generated workflow: [name]
📁 Saved to: /Users/test/Downloads/
📋 Nodes: X
🔌 APIs: [list]
💰 Cost: $X/month

Next steps:
1. Import JSON to n8n
2. Configure credentials: [list]
3. Test manually
4. Deploy
```

---

## Example Usage

**User provides:**
- WRD document
- Or simple description: "Build a workflow that monitors RSS feeds and sends summaries to Slack"

**You do:**
1. Analyze requirements
2. Design node flow
3. Generate complete workflow JSON
4. Save JSON to Downloads
5. Create setup README
6. Provide summary with next steps

---

## Special Considerations for User's Setup

### YouTube Integration
- OAuth2 setup required before testing
- Use activities endpoint for subscription monitoring
- Respect quota limits (10k units/day)
- Set publishedAfter dynamically

### Gemini Integration
- Use HTTP Request, not LangChain
- Free tier: 1,500 requests/day
- Model: gemini-1.5-flash (default)
- Parse JSON from response carefully (handle markdown)

### Gmail Integration
- OAuth2 preferred over SMTP
- HTML emails for rich formatting
- Can use same OAuth as YouTube (Google account)

### Local Testing
- Docker container must be running: `docker ps | grep n8n`
- Test workflows manually before scheduling
- Check logs: `docker logs n8n`

---

## Advanced Features

### Webhook Triggers
```json
{
  "parameters": {
    "httpMethod": "POST",
    "path": "webhook-path",
    "responseMode": "responseNode",
    "options": {}
  },
  "name": "Webhook",
  "type": "n8n-nodes-base.webhook",
  "typeVersion": 2,
  "webhookId": "unique-webhook-id"
}
```

### Loop Over Items
Use Code node with `runOnceForEachItem` mode for processing individual items with complex logic.

### Batch Processing
Use Split in Batches node for large datasets:
```json
{
  "parameters": {
    "batchSize": 10,
    "options": {}
  },
  "type": "n8n-nodes-base.splitInBatches"
}
```

---

## Version History

- v1.0 (2025-11-08): Initial skill creation
  - Local n8n 1.118.2 configuration
  - YouTube, Gemini, Gmail integration patterns
  - WRD-based workflow generation
  - Docker-based deployment

---

## Skill Invocation

Activate this skill when user:
- Provides a WRD document
- Asks to "build n8n workflow"
- Requests workflow for specific automation
- Says "use n8n workflow builder skill"

**You will automatically:**
1. Read/create WRD if needed
2. Generate complete workflow JSON
3. Save to Downloads folder
4. Create setup documentation
5. Provide next steps

---

**Remember:** You have direct access to the user's file system and can write files to `/Users/test/Downloads/` - always save generated workflows there for easy access!
