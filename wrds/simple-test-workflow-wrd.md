# Workflow Resource Document (WRD)

## Workflow Overview
**Workflow Name:** Simple Data Logger Test
**Author:** test
**Date Created:** 2025-11-08
**Version:** 1.0 (Test/Demo)

## Business Objective
Create a simple test workflow to verify n8n workflow generation from Claude Desktop is working correctly. This workflow demonstrates basic n8n concepts: manual trigger, data manipulation, conditional logic, and output formatting.

## Workflow Summary
A manual trigger workflow that accepts user input (name and message), generates a timestamp, formats the data into a structured message, and outputs the result. No external APIs or credentials required - perfect for testing the workflow generation and import process.

---

## Node Architecture

### 1. Manual Trigger
- **Type:** Manual Trigger
- **Purpose:** Start workflow with a button click
- **Configuration:**
  - Add form fields for user input:
    - Field 1: "name" (text) - Your name
    - Field 2: "message" (text, multiline) - Your message
- **n8n Node:** `n8n-nodes-base.manualTrigger`

### 2. Set Timestamp
- **Node Type:** Set (Data Transformation)
- **Purpose:** Add current timestamp and format data
- **Fields to Add:**
  - `timestamp`: `{{ $now.toISO() }}` (current time in ISO format)
  - `timestampFormatted`: `{{ $now.toFormat('MMMM dd, yyyy HH:mm:ss') }}` (human-readable)
  - `dayOfWeek`: `{{ $now.toFormat('EEEE') }}` (e.g., "Monday")
- **Keep Existing Fields:** Yes (keep name and message from trigger)
- **n8n Node:** `n8n-nodes-base.set`

### 3. Check Message Length
- **Node Type:** IF (Conditional)
- **Purpose:** Branch based on message length
- **Condition:**
  - If `{{ $json.message.length }}` > 50 (long message)
  - Else (short message)
- **Outputs:**
  - True branch: Long messages
  - False branch: Short messages
- **n8n Node:** `n8n-nodes-base.if`

### 4A. Format Long Message (True Branch)
- **Node Type:** Set
- **Purpose:** Add a label for long messages
- **Fields to Add:**
  - `messageType`: "Long Message"
  - `characterCount`: `{{ $json.message.length }}`
  - `formattedOutput`: Template string:
```
📝 LONG MESSAGE from {{ $json.name }}
Received on: {{ $json.timestampFormatted }} ({{ $json.dayOfWeek }})
Character count: {{ $json.characterCount }}

Message:
{{ $json.message }}
```
- **n8n Node:** `n8n-nodes-base.set`

### 4B. Format Short Message (False Branch)
- **Node Type:** Set
- **Purpose:** Add a label for short messages
- **Fields to Add:**
  - `messageType`: "Short Message"
  - `characterCount`: `{{ $json.message.length }}`
  - `formattedOutput`: Template string:
```
💬 SHORT MESSAGE from {{ $json.name }}
Received on: {{ $json.timestampFormatted }} ({{ $json.dayOfWeek }})
Character count: {{ $json.characterCount }}

Message: {{ $json.message }}
```
- **n8n Node:** `n8n-nodes-base.set`

### 5. Merge Results
- **Node Type:** Merge
- **Purpose:** Combine both branches back together
- **Mode:** Append (combine all results)
- **Inputs:**
  - Input 1: Long message results (from 4A)
  - Input 2: Short message results (from 4B)
- **n8n Node:** `n8n-nodes-base.merge`

### 6. Add Summary Statistics
- **Node Type:** Code (JavaScript)
- **Purpose:** Add some final computed fields
- **Code:**
```javascript
// Get the input item
const item = $input.item.json;

// Calculate some stats
const wordCount = item.message.split(/\s+/).length;
const uppercaseCount = (item.message.match(/[A-Z]/g) || []).length;
const lowercaseCount = (item.message.match(/[a-z]/g) || []).length;

// Return enhanced item
return {
  ...item,
  stats: {
    wordCount,
    uppercaseCount,
    lowercaseCount,
    totalCharacters: item.characterCount
  },
  processed: true,
  processingTime: new Date().toISOString()
};
```
- **n8n Node:** `n8n-nodes-base.code`

### 7. Final Output
- **Node Type:** Set
- **Purpose:** Create final structured output for display
- **Fields to Set:**
  - `success`: true
  - `workflow`: "Simple Data Logger Test"
  - `summary`: Template:
```
✅ Workflow Complete!

Name: {{ $json.name }}
Message Type: {{ $json.messageType }}
Received: {{ $json.timestampFormatted }}

Statistics:
- Total Characters: {{ $json.stats.totalCharacters }}
- Word Count: {{ $json.stats.wordCount }}
- Uppercase Letters: {{ $json.stats.uppercaseCount }}
- Lowercase Letters: {{ $json.stats.lowercaseCount }}

Original Message:
{{ $json.message }}
```
- **Mode:** Keep only set fields + stats
- **n8n Node:** `n8n-nodes-base.set`

---

## Credentials & APIs

**None required!** This workflow is completely self-contained and requires no external API credentials.

---

## Error Handling Strategy

### Validation
1. **Manual Trigger Form:**
   - Ensure "name" field is not empty
   - Ensure "message" field is not empty

2. **Message Length Check:**
   - Handle edge case where message might be undefined
   - Default to empty string if needed

### Error Nodes
**For this simple test workflow, error handling is minimal:**
- Built-in n8n error handling will catch any issues
- No custom error nodes needed

### Retry Logic
Not applicable for this test workflow (no external APIs)

---

## Data Flow & Field Mapping

### Flow Diagram
```
Manual Trigger (with form: name, message)
  ↓
Set Timestamp (add timestamp, timestampFormatted, dayOfWeek)
  ↓
IF (message.length > 50?)
  ↓
  TRUE → Format Long Message (add messageType, characterCount, formattedOutput)
  ↓                ↓
  FALSE → Format Short Message (add messageType, characterCount, formattedOutput)
  ↓
Merge (combine both branches)
  ↓
Add Summary Statistics (add stats object with word/character counts)
  ↓
Final Output (create summary field with all info)
```

### Field Mapping Table

| Stage | Fields Available |
|-------|-----------------|
| **1. Manual Trigger** | `name`, `message` |
| **2. Set Timestamp** | + `timestamp`, `timestampFormatted`, `dayOfWeek` |
| **3. IF Check** | (no new fields, just routing) |
| **4A/4B. Format** | + `messageType`, `characterCount`, `formattedOutput` |
| **5. Merge** | (all previous fields combined) |
| **6. Add Stats** | + `stats` object, `processed`, `processingTime` |
| **7. Final Output** | + `success`, `workflow`, `summary` |

---

## Deployment & Monitoring

### Execution
- **Trigger Type:** Manual (click "Test workflow" button in n8n)
- **Expected Duration:** < 1 second
- **Test Data Examples:**
  - Short message: "Hello, this is a test!"
  - Long message: "This is a much longer message that should trigger the long message branch because it contains more than fifty characters in total."

### Testing Strategy
1. **First Test - Short Message:**
   - Name: "Test User"
   - Message: "Hello world!"
   - Expected: Should go through FALSE branch (short message)

2. **Second Test - Long Message:**
   - Name: "Test User"
   - Message: "This is a really long test message that definitely has more than fifty characters to ensure it triggers the correct branch."
   - Expected: Should go through TRUE branch (long message)

3. **Verify Output:**
   - Check that all fields are populated
   - Verify stats calculations are correct
   - Ensure formatted output looks good

---

## What This Tests

✅ **Manual Trigger:** With custom form fields
✅ **Data Transformation:** Using Set nodes
✅ **Expressions:** n8n expression syntax (`{{ $json.field }}`, `$now`, etc.)
✅ **Conditional Logic:** IF node branching
✅ **Merging:** Combining different data paths
✅ **Code Node:** JavaScript execution
✅ **String Templates:** Multi-line formatted outputs

---

## Success Criteria

This test workflow is successful if:
1. ✅ Claude Desktop generates valid n8n workflow JSON
2. ✅ JSON imports into n8n without errors
3. ✅ Workflow executes without errors when triggered
4. ✅ Output contains all expected fields (name, message, stats, summary)
5. ✅ Conditional logic works (short vs long message branches)
6. ✅ All expressions evaluate correctly

---

## After This Test Works

Once this simple workflow is working, you'll have confidence that:
- n8n-mcp integration is working correctly
- Claude can generate valid n8n workflows
- You can import and run workflows
- Basic n8n concepts are understood

**Then you can move on to:**
- The full YouTube Claude Tips workflow (with APIs)
- Other custom workflows with external integrations
- More complex automation scenarios

---

## Notes for Claude Desktop

When you paste this WRD into Claude Desktop:

**Prompt to use:**
```
Build this simple test workflow according to the WRD above.
Use native n8n nodes - no complex code unless specified in the WRD.
Generate the complete workflow JSON that I can import into n8n.
```

**Claude will:**
1. Search for the correct n8n nodes
2. Build the workflow with proper connections
3. Set up the conditional branching
4. Add the JavaScript code node
5. Generate importable JSON

**You will:**
1. Copy the JSON Claude generates
2. Go to n8n (http://localhost:5678)
3. Click "New Workflow"
4. Click the "⋮" menu → "Import from JSON"
5. Paste and import
6. Click "Test Workflow"
7. Fill in the form (name + message)
8. Click "Execute Workflow"
9. See the results!

---

**Version:** 1.0 (Test)
**Complexity:** Beginner
**Estimated Setup Time:** 5 minutes
**External Dependencies:** None
**Cost:** $0 (completely free)
