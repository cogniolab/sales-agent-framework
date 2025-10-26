# Sales Agent Framework API Documentation

## Base URL
```
https://api.salesagent.io/v1
```

## Authentication
All requests require an API key in the `Authorization` header:
```
Authorization: Bearer YOUR_API_KEY
```

## Endpoints

### Agents

#### Create Agent
```
POST /agents
Content-Type: application/json

{
  "name": "Enterprise Sales Agent",
  "type": "sales",
  "config": {
    "model": "gpt-4",
    "temperature": 0.7,
    "max_tokens": 2048
  },
  "capabilities": ["lead_scoring", "email_generation", "meeting_scheduling"]
}
```

**Response:**
```
201 Created
{
  "id": "agent_abc123",
  "name": "Enterprise Sales Agent",
  "status": "active",
  "created_at": "2024-01-15T10:30:00Z"
}
```

#### List Agents
```
GET /agents?limit=20&offset=0
```

#### Get Agent
```
GET /agents/{agent_id}
```

#### Update Agent
```
PATCH /agents/{agent_id}
Content-Type: application/json

{
  "config": {
    "temperature": 0.5
  }
}
```

#### Delete Agent
```
DELETE /agents/{agent_id}
```

### Leads

#### Create Lead
```
POST /agents/{agent_id}/leads
Content-Type: application/json

{
  "email": "john@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "company": "Acme Corp",
  "title": "CTO",
  "phone": "+1-555-0123",
  "source": "linkedin"
}
```

**Response:**
```
201 Created
{
  "id": "lead_xyz789",
  "email": "john@example.com",
  "score": 85,
  "status": "qualified",
  "processed_at": "2024-01-15T10:35:00Z"
}
```

#### Execute Action
```
POST /agents/{agent_id}/leads/{lead_id}/actions
Content-Type: application/json

{
  "action": "send_email",
  "template": "initial_outreach",
  "data": {
    "personalization": {
      "company_challenge": "scaling infrastructure"
    }
  }
}
```

**Response:**
```
200 OK
{
  "action_id": "action_def456",
  "status": "completed",
  "result": {
    "email_sent": true,
    "message_id": "msg_123"
  }
}
```

### Campaigns

#### Create Campaign
```
POST /campaigns
Content-Type: application/json

{
  "agent_id": "agent_abc123",
  "name": "Q1 Expansion Campaign",
  "leads_filter": {
    "min_score": 70,
    "industries": ["technology", "finance"]
  },
  "actions": [
    {
      "type": "email",
      "template": "personalized_intro"
    },
    {
      "type": "followup",
      "delay_days": 3
    }
  ]
}
```

**Response:**
```
201 Created
{
  "id": "campaign_ghi012",
  "status": "running",
  "leads_count": 245,
  "conversion_rate": 0
}
```

#### Get Campaign Metrics
```
GET /campaigns/{campaign_id}/metrics
```

**Response:**
```
200 OK
{
  "sent": 245,
  "opened": 156,
  "clicked": 89,
  "replied": 34,
  "conversion_rate": 0.139
}
```

## Error Handling

All errors follow this format:
```
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Missing required field: email",
    "details": {
      "field": "email"
    }
  }
}
```

**Common Status Codes:**
- 400: Bad Request
- 401: Unauthorized
- 404: Not Found
- 429: Rate Limited
- 500: Server Error

## Rate Limiting
- 1000 requests per minute per API key
- Headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`

## Webhooks

Subscribe to events:
```
POST /webhooks
Content-Type: application/json

{
  "url": "https://your-domain.com/webhook",
  "events": ["lead.qualified", "campaign.completed", "email.opened"]
}
```

## SDKs
- Python: `pip install salesagent-sdk`
- Node.js: `npm install @salesagent/sdk`
- Go: `go get github.com/salesagent/sdk-go`