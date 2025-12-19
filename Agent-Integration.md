The n8n-cli is designed for AI agent integration with consistent JSON output.

## Why JSON Output?

JSON output (the default) is ideal for agents because:
- Structured data that's easy to parse
- Consistent field names across commands
- No formatting artifacts to strip

## Example: List and Filter Workflows

```bash
# Agent prompt: "List all active workflows"
n8n-cli workflows --active
```

**Agent parses response:**
```json
[
  {"id": "1", "name": "Email Notifications", "active": true, "updatedAt": "2024-01-15T10:00:00Z"},
  {"id": "2", "name": "Data Sync", "active": true, "updatedAt": "2024-01-14T15:30:00Z"}
]
```

## Example: Create Workflow from Agent-Generated JSON

```bash
# Agent generates workflow definition
WORKFLOW_JSON='{
  "name": "Agent-Created Workflow",
  "nodes": [
    {
      "parameters": {},
      "name": "Start",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [250, 300]
    }
  ],
  "connections": {}
}'

# Create the workflow
echo "$WORKFLOW_JSON" | n8n-cli create --stdin --activate
```

**Response:**
```json
{
  "id": "123",
  "name": "Agent-Created Workflow",
  "active": true,
  "createdAt": "2024-01-15T12:00:00Z",
  "updatedAt": "2024-01-15T12:00:00Z"
}
```

## Example: Trigger Workflow and Parse Response

```bash
# Trigger with data and wait for result
n8n-cli trigger 123 --data '{"customer_id": "C001", "action": "notify"}' --wait --timeout 60
```

**Response:**
```json
{
  "id": "456",
  "workflowId": "123",
  "status": "success",
  "startedAt": "2024-01-15T12:05:00Z",
  "stoppedAt": "2024-01-15T12:05:03Z",
  "data": {
    "resultData": {
      "runData": {
        "Send Email": [{"data": {"main": [[{"json": {"success": true}}]]}}]
      }
    }
  }
}
```

## Example: Monitor Execution Status

```bash
# Get execution ID from trigger
EXEC_ID=$(n8n-cli trigger 123 | jq -r '.executionId')

# Poll for completion
while true; do
  STATUS=$(n8n-cli execution "$EXEC_ID" | jq -r '.status')
  echo "Status: $STATUS"

  if [[ "$STATUS" == "success" || "$STATUS" == "error" ]]; then
    break
  fi

  sleep 2
done

# Get final result
n8n-cli execution "$EXEC_ID"
```

## Example: Multi-Step Workflow Automation

```bash
#!/bin/bash
# Agent automation script

# Step 1: Find target workflow by tag
WORKFLOW_ID=$(n8n-cli workflows --tag automation | jq -r '.[0].id')

if [ -z "$WORKFLOW_ID" ]; then
  echo "No automation workflow found"
  exit 1
fi

# Step 2: Check if workflow is active
IS_ACTIVE=$(n8n-cli workflow "$WORKFLOW_ID" | jq -r '.active')

if [ "$IS_ACTIVE" != "true" ]; then
  echo "Activating workflow..."
  n8n-cli enable "$WORKFLOW_ID"
fi

# Step 3: Trigger with data and wait
RESULT=$(n8n-cli trigger "$WORKFLOW_ID" \
  --data '{"source": "agent", "timestamp": "'$(date -Iseconds)'"}' \
  --wait \
  --timeout 120)

# Step 4: Check result status
STATUS=$(echo "$RESULT" | jq -r '.status')
echo "Execution completed with status: $STATUS"

if [ "$STATUS" == "error" ]; then
  echo "Error details:"
  echo "$RESULT" | jq '.data'
  exit 1
fi

echo "Success!"
```

## Exit Codes for Agents

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error (API error, validation, etc.) |
| 2 | Configuration error (missing credentials) |

Agents can check exit codes to determine success/failure:

```bash
n8n-cli workflows
if [ $? -eq 0 ]; then
  echo "Success"
elif [ $? -eq 2 ]; then
  echo "Need to run: n8n-cli configure"
else
  echo "API or validation error"
fi
```
