# Sales Agent Framework API Documentation

## Base URL
```
https://api.salesagent.io/v1
```

## Authentication

All API requests require an API key passed in the `Authorization` header:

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
  "type": "outbound",
  "config": {
    "model": "gpt-4",
    "temperature": 0.7,
    "max_tokens": 2000
  },
  "capabilities": ["lead_qualification", "email_outreach", "meeting_scheduling"]
}

Response: 201 Created
{
  "id": "agent_abc123",
  "name": "Enterprise Sales Agent",
  "status": "active",
  "created_at": "2024-01-15T10:30:00Z"
}
```

#### Get Agent
```
GET /agents/{agent_id}

Response: 200 OK
{
  "id": "agent_abc123",
  "name": "Enterprise Sales Agent",
  "type": "outbound",
  "status": "active",
  "config": {...},
  "capabilities": [...]
}
```

### Leads

#### Batch Import Leads
```
POST /leads/import
Content-Type: application/json

{
  "agent_id": "agent_abc123",
  "leads": [
    {
      "email": "john@company.com",
      "name": "John Doe",
      "company": "Acme Corp",
      "industry": "Technology",
      "custom_fields": {
        "budget": "$50k-$100k",
        "timeline": "Q2 2024"
      }
    }
  ]
}

Response: 202 Accepted
{
  "job_id": "job_xyz789",
  "total_leads": 1,
  "status": "processing"
}
```

#### Get Lead Status
```
GET /leads/{lead_id}

Response: 200 OK
{
  "id": "lead_123",
  "email": "john@company.com",
  "name": "John Doe",
  "status": "contacted",
  "agent_interactions": 3,
  "last_interaction": "2024-01-15T14:22:00Z",
  "conversion_score": 0.78
}
```

### Conversations

#### Create Conversation
```
POST /conversations
Content-Type: application/json

{
  "agent_id": "agent_abc123",
  "lead_id": "lead_123",
  "channel": "email",
  "initial_context": "Follow-up on previous proposal"
}

Response: 201 Created
{
  "id": "conv_xyz789",
  "status": "active",
  "created_at": "2024-01-15T15:00:00Z"
}
```

#### Send Message
```
POST /conversations/{conversation_id}/messages
Content-Type: application/json

{
  "content": "Can we schedule a demo for next week?",
  "type": "agent_generated"
}

Response: 200 OK
{
  "id": "msg_abc123",
  "content": "Can we schedule a demo for next week?",
  "timestamp": "2024-01-15T15:05:00Z",
  "status": "sent"
}
```

### Analytics

#### Get Campaign Metrics
```
GET /analytics/campaigns/{campaign_id}?start_date=2024-01-01&end_date=2024-01-31

Response: 200 OK
{
  "campaign_id": "camp_123",
  "total_leads": 500,
  "contacted": 425,
  "interested": 87,
  "qualified": 34,
  "conversion_rate": 0.068,
  "avg_response_time": "2.3h",
  "revenue_generated": "$125000"
}
```

## Error Handling

All errors follow this format:

```
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Agent configuration is missing required fields",
    "details": {
      "missing_fields": ["capabilities"]
    }
  }
}
```

## Rate Limiting

- 1000 requests per minute per API key
- Headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`

## Webhooks

Subscribe to events:

```
POST /webhooks
{
  "url": "https://your-app.com/webhook",
  "events": ["lead.contacted", "conversation.completed"]
}
```