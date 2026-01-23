# Admin Routes Documentation

Comprehensive guide to admin endpoints for conversation management, analytics, and monitoring.

## Overview

Admin routes provide privileged access to manage conversations, view analytics, and monitor system operations. All admin endpoints require authentication via API key and are subject to rate limiting.

### Key Capabilities
- List and filter conversations with advanced queries
- View detailed analytics and statistics
- Bulk delete operations with preview mode
- Export conversations to JSON
- Audit logging of all admin actions

## Authentication

All admin routes require the `x-admin-api-key` header:

```http
x-admin-api-key: tea-admin-2025-secure-key
```

**Default API Key**: `tea-admin-2025-secure-key`

**Production**: Override via `ADMIN_API_KEY` environment variable with a strong, unique key.

⚠️ **Security**: Keep this key confidential - it provides full admin access to all conversations and system data.

## Rate Limiting

| Property | Value |
|----------|-------|
| **Window** | 60 seconds |
| **Max Requests** | 30 requests |
| **Applied To** | All admin endpoints |

**Response Headers**:
- `X-RateLimit-Limit`: 30
- `X-RateLimit-Remaining`: Remaining requests in window
- `X-RateLimit-Reset`: Unix timestamp when limit resets

When exceeded, returns `429 Too Many Requests` with `Retry-After` header.

## Base URL


All admin routes are prefixed with `/api/v1/admin`

## Request Timeout

All admin requests have a **30-second timeout**. Ensure queries are optimized for large datasets.

> 📖 **For detailed request/response schemas, refer to [Swagger Documentation](http://localhost:8000/api-docs)**

---

## Endpoints

### 1. List Conversations
**GET** `/api/v1/admin/conversations`

Retrieve conversations with optional filters and pagination.

**Query Parameters:**
- `status` - Filter by status (active, completed, abandoned)
- `conversationPhase` - Filter by phase (mood_analysis, mood_confirmation, tea_preference, finalized)
- `pincode` - Filter by 6-digit pincode
- `userId` - Filter by user ID
- `dispenserId` - Filter by dispenser ID
- `warehouseId` - Filter by warehouse ID
- `startDate` - Filter conversations created after this date (ISO format)
- `endDate` - Filter conversations created before this date (ISO format)
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 20)

**Example:**
```
GET /api/v1/admin/conversations?status=active&page=1&limit=20
```

**Response:**
```json
{
  "success": true,
  "message": "Conversations retrieved successfully",
  "data": {
    "data": [...conversations],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalItems": 100,
      "itemsPerPage": 20,
      "hasNextPage": true,
      "hasPreviousPage": false
    },
    "filters": {...applied filters}
  }
}
```

---

### 2. Get Single Conversation
**GET** `/api/v1/admin/conversations/:id`

Retrieve details of a specific conversation.

**Example:**
```
GET /api/v1/admin/conversations/conv_12345
```

---

### 3. Delete Single Conversation
**DELETE** `/api/v1/admin/conversations/:id`

Delete a specific conversation by ID.

**Example:**
```
DELETE /api/v1/admin/conversations/conv_12345
```

---

### 4. Bulk Delete Conversations (with Preview)
**DELETE** `/api/v1/admin/conversations/bulk-delete`

Delete multiple conversations based on filters. **Preview mode enabled by default** to prevent accidental data loss.

**Query Parameters:**
- All filter parameters from List Conversations endpoint
- `confirm` - **Required**: Set to `true` to execute deletion (default: `false` = preview only)

**Important**: At least one filter parameter is required to prevent deleting all conversations.

**Preview Mode** (without confirm or confirm=false):
```bash
DELETE /api/v1/admin/conversations/bulk-delete?status=abandoned
# OR
DELETE /api/v1/admin/conversations/bulk-delete?status=abandoned&confirm=false
```

**Response (Preview):**
```json
{
  "success": true,
  "message": "Bulk delete preview",
  "data": {
    "preview": true,
    "matchingConversations": 45,
    "filters": { "status": "abandoned" },
    "message": "This is a preview. Add ?confirm=true to proceed with deletion"
  }
}
```

**Execute Mode** (with confirm=true):
```bash
DELETE /api/v1/admin/conversations/bulk-delete?status=abandoned&confirm=true
```

**Response (Execute):**
```json
{
  "success": true,
  "message": "45 conversation(s) deleted successfully",
  "data": {
    "deletedCount": 45,
    "filters": { "status": "abandoned" }
  }
}
```

⚠️ **Warning**: Bulk delete is permanent and cannot be undone. Always use preview mode first.

---

### 5. Get Analytics
**GET** `/api/v1/admin/analytics`

Retrieve comprehensive conversation analytics and statistics.

**Response:**
```json
{
  "success": true,
  "message": "Analytics retrieved successfully",
  "data": {
    "overview": {
      "total": 1234,
      "last24Hours": 56
    },
    "byStatus": {
      "active": 234,
      "completed": 890,
      "abandoned": 110
    },
    "byPhase": {
      "mood_analysis": 100,
      "mood_confirmation": 50,
      "tea_preference": 60,
      "finalized": 1024
    },
    "topUsers": [
      {
        "userId": "user123",
        "conversationCount": 15,
        "avgMessages": 8.5,
        "lastActivity": "2025-12-22T10:30:00Z"
      }
    ],
    "dailyTrends": [
      {
        "date": "2025-12-22",
        "total": 45,
        "active": 20,
        "completed": 25
      }
    ]
  }
}
```

---

### 6. Export Conversations
**GET** `/api/v1/admin/conversations/export`

Export conversations as JSON file. Supports all filter parameters from List Conversations.

**Query Parameters:**
- All filter parameters from List Conversations endpoint

**Example:**
```
GET /api/v1/admin/conversations/export?status=completed&startDate=2025-12-01
```

**Response:**
- Content-Type: `application/json`
- Content-Disposition: `attachment; filename="conversations-export-2025-12-22.json"`
- Body: JSON file with conversations data

---

### 7. Get Admin Action Logs
**GET** `/api/v1/admin/logs`

Retrieve logs of all admin actions performed.

**Query Parameters:**
- `action` - Filter by action type (VIEW_CONVERSATION, DELETE_CONVERSATION, etc.)
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 50)

**Example:**
```
GET /api/v1/admin/logs?action=BULK_DELETE_CONVERSATIONS&page=1
```

**Response:**
```json
{
  "success": true,
  "message": "Admin logs retrieved successfully",
  "data": {
    "data": [
      {
        "_id": "...",
        "action": "BULK_DELETE_CONVERSATIONS",
        "summary": "Bulk deleted 45 conversation(s) with filter(s): status",
        "filters": { "status": "abandoned" },
        "affectedCount": 45,
        "metadata": { "confirmed": true },
        "ipAddress": "127.0.0.1",
        "userAgent": "...",
        "createdAt": "2025-12-22T10:30:00Z"
      }
    ],
    "pagination": {...}
  }
}
```

---

## Admin Action Types

All admin actions are logged for audit purposes. Available action types:

| Action | Description | Logged Data |
|--------|-------------|-------------|
| `VIEW_CONVERSATIONS_LIST` | Viewed conversations list | Filters, page, limit |
| `VIEW_CONVERSATION` | Viewed single conversation | Conversation ID |
| `DELETE_CONVERSATION` | Deleted single conversation | Conversation ID |
| `BULK_DELETE_CONVERSATIONS` | Performed bulk delete | Filters, deleted count |
| `EXPORT_CONVERSATIONS` | Exported conversations | Filters, export count |
| `VIEW_ANALYTICS` | Viewed analytics dashboard | N/A |

**Logged Information**:
- Action type and summary
- Applied filters (if any)
- Affected count (for deletions/exports)
- IP address
- User agent
- Timestamp

---

## Best Practices

### Security
1. ✅ Store admin API key in environment variable (`ADMIN_API_KEY`)
2. ✅ Use a strong, unique key in production (min 32 characters)
3. ✅ Never commit API key to version control
4. ✅ Rotate API key periodically
5. ✅ Monitor admin logs for suspicious activity

### Bulk Operations
1. ✅ Always preview before executing bulk deletes
2. ✅ Use specific filters to avoid unintended deletions
3. ✅ Export data before bulk deletes for backup
4. ✅ Review affected count in preview carefully

### Performance
1. ✅ Use pagination for large datasets (default: 20 items)
2. ✅ Apply filters to reduce result set size
3. ✅ Export in batches if dataset is very large
4. ✅ Monitor rate limits when automating requests

---

## Environment Variables
Add to your `.env` file:

```env
ADMIN_API_KEY=your-secure-admin-key-here
```

If not set, defaults to: `tea-admin-2025-secure-key`

---

## Error Responses

All admin endpoints return standardized error responses:

```json
{
  "statusCode": 401,
  "success": false,
  "message": "Unauthorized - Invalid or missing admin API key"
}
```

### Common Error Codes

| Code | Error | Cause | Solution |
|------|-------|-------|----------|
| `400` | Bad Request | Invalid parameters | Check query parameters |
| `401` | Unauthorized | Missing API key | Add `x-admin-api-key` header |
| `403` | Forbidden | Invalid API key | Verify API key matches `ADMIN_API_KEY` |
| `404` | Not Found | Resource doesn't exist | Check conversation ID |
| `429` | Too Many Requests | Rate limit exceeded | Wait for rate limit reset |
| `500` | Server Error | Internal error | Check server logs |

---

## Related Documentation

- [API Quick Start](API_QUICKSTART.md) - Common integration patterns
- [Backend Behaviors](BACKEND_BEHAVIORS.md) - Rate limits and system behaviors
- [Chat Functionality](CHAT_FUNCTIONALITY.md) - Conversation flow details
- [Swagger UI](http://localhost:8000/api-docs) - Interactive API testing

---

## Quick Reference

### Endpoint Summary

| Method | Endpoint | Purpose |
|--------|----------|----------|
| GET | `/conversations` | List with filters |
| GET | `/conversations/:id` | Get single conversation |
| DELETE | `/conversations/:id` | Delete single conversation |
| DELETE | `/conversations/bulk-delete` | Bulk delete (preview/execute) |
| GET | `/conversations/export` | Export to JSON |
| GET | `/analytics` | Get statistics |
| GET | `/logs` | View admin action logs |

### Required Headers

```http
x-admin-api-key: <your-admin-api-key>
```

### Rate Limit

- **30 requests per 60 seconds**
- Check `X-RateLimit-Remaining` header
- Wait for `X-RateLimit-Reset` if exceeded
