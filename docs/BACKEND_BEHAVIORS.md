# Backend Behaviors & System Configuration

This document details the critical backend behaviors, configurations, and constraints that frontend developers need to be aware of when integrating with the Tea Recommendation API.

## Table of Contents

- [Rate Limiting](#rate-limiting)
- [Request Timeouts](#request-timeouts)
- [Caching Mechanisms](#caching-mechanisms)
- [Conversation Lifecycle](#conversation-lifecycle)
- [Input Validation Rules](#input-validation-rules)
- [Response Compression](#response-compression)
- [Database Configuration](#database-configuration)
- [Background Jobs](#background-jobs)

---

## Rate Limiting

The API implements in-memory rate limiting to prevent abuse and ensure fair usage. Rate limits are enforced per IP address.

### Rate Limit Configuration

| Endpoint Category | Window | Max Requests | Applied To |
|-------------------|--------|--------------|------------|
| **Standard** | 60 seconds | 100 requests | GET/DELETE user & chat endpoints |
| **AI Operations** | 60 seconds | 20 requests | POST chat endpoints (start, message) |
| **Admin** | 60 seconds | 30 requests | All admin endpoints |
| **Auth** | 15 minutes | 5 requests | Authentication endpoints (if used) |

### Rate Limit Headers

When a request is made, the following headers are included in the response:

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 15
X-RateLimit-Reset: 1640000000
```

### Rate Limit Exceeded Response

When rate limit is exceeded, the API returns:

```json
{
  "statusCode": 429,
  "success": false,
  "message": "Too many requests from this IP, please try again later",
  "error": "Rate limit exceeded"
}
```

**Response Headers:**
- `Retry-After`: Seconds until the rate limit resets
- `X-RateLimit-Reset`: Unix timestamp when the limit resets

### Important Notes

- Rate limits are **per IP address**
- Rate limit counters reset automatically after the window expires
- Old IP entries are cleaned up every 60 seconds
- No Redis required - all rate limiting is in-memory

---

## Request Timeouts

All API requests have timeout protection to prevent hanging requests.

### Timeout Configuration

| Timeout Type | Duration | Description |
|--------------|----------|-------------|
| **Global Request Timeout** | 30 seconds | Applied to all API endpoints |
| **OpenAI API Timeout** | 20 seconds | AI operations timeout before global timeout |

### Timeout Response

When a request times out, the API returns:

```json
{
  "statusCode": 503,
  "success": false,
  "message": "Request timeout - operation took too long",
  "error": "Service Unavailable"
}
```

### Why This Matters

- AI operations (chat start, message) can take 15-20 seconds during peak times
- If OpenAI doesn't respond within 20s, the request fails gracefully
- Frontend should implement loading states for chat operations
- Consider showing timeout warnings for operations > 15 seconds

---

## Caching Mechanisms

The system uses intelligent in-memory caching to improve performance and reduce external API calls.

### Token Validation Cache

**Purpose**: Cache user token validation results to avoid repeated external API calls

| Property | Value |
|----------|-------|
| **TTL (Time To Live)** | 3 minutes |
| **Cleanup Interval** | Every 5 minutes |
| **Cache Key** | Token string |
| **Cached Data** | `{ userId, ...userData }` |

**Behavior**:
- First request with a token validates against `API_BASE_URL`
- Validation result cached for 3 minutes
- Subsequent requests use cached result (instant validation)
- After 3 minutes, token is revalidated

**Impact**:
- First request: ~200-500ms (external validation)
- Cached requests: <5ms (memory lookup)
- Tokens are revalidated every 3 minutes for security

### Weather Data Cache

**Purpose**: Reduce OpenWeather API calls and improve response times

| Property | Value |
|----------|-------|
| **TTL (Time To Live)** | 15 minutes |
| **Cleanup Interval** | Every 16 minutes |
| **Cache Key** | `weather:${pincode}` |
| **Cached Data** | `{ temperature, condition, humidity, pincode, lastUpdated }` |

**Behavior**:
- Weather data fetched when conversation starts
- Cached by pincode for 15 minutes
- Multiple users in same area share cached weather data
- Cache miss triggers new API call to OpenWeather

**OpenWeather Rate Limit**:
- Max 60 calls/minute (tracked in-memory)
- Counter resets every 60 seconds
- If limit reached, returns cached data or gracefully degrades

**Impact**:
- First request for pincode: ~300-800ms (OpenWeather API call)
- Cached requests: <5ms (memory lookup)
- Weather updates every 15 minutes (adequate for tea recommendations)

### Cache Statistics

View cache statistics via the health check endpoint:

```bash
GET /api/v1/healthcheck
```

**Response includes**:
```json
{
  "cache": {
    "tokenCache": {
      "size": 45,
      "estimatedMemory": "27 KB",
      "ttl": "3 minutes"
    },
    "weatherCache": {
      "size": 12,
      "estimatedMemory": "12 KB",
      "ttl": "15 minutes",
      "rateLimitRemaining": 58
    }
  }
}
```

---

## Conversation Lifecycle

Understanding conversation lifecycle is critical for building a reliable frontend experience.

### Conversation States

| Status | Description | Transitions |
|--------|-------------|-------------|
| `active` | Conversation in progress | → `completed` or `abandoned` |
| `completed` | User confirmed recipe | Terminal state |
| `abandoned` | User cancelled or timed out | Terminal state |

### Conversation Phases

| Phase | Question Range | Purpose |
|-------|----------------|---------|
| `mood_analysis` | Questions 1-3 | Understand emotional state and energy |
| `mood_confirmation` | Questions 4-6 | Confirm and clarify mood interpretation |
| `tea_preference` | Questions 6-7 | Gather sensory preferences |
| `finalized` | - | Recipe confirmed or cancelled |

### Auto-Abandonment Rules

**Critical Behavior**: Active conversations are automatically abandoned after inactivity.

| Property | Value |
|----------|-------|
| **Inactivity Threshold** | 30 minutes |
| **Check Interval** | Every 5 minutes |
| **Abandonment Criteria** | `status = 'active'` AND `updatedAt < (now - 30 minutes)` |
| **Background Job** | Runs on server start, then every 5 minutes |

**What This Means**:
- User has 30 minutes to respond to each question
- If no response for 30+ minutes, conversation status → `abandoned`
- Frontend should warn users at ~25 minutes of inactivity
- After abandonment, user must start a new conversation

**`updatedAt` Timestamp**:
- Updated on every user message
- Updated on every AI response
- Used to calculate inactivity duration

### Conversation Limits

| Limit | Value | Enforced By |
|-------|-------|-------------|
| **Max Mood Analysis Questions** | 3 | Phase transition logic |
| **Max Mood Confirmation Questions** | 3 | Phase transition logic |
| **Max Tea Preference Questions** | 2 | Phase transition logic |
| **Absolute Max Questions** | 8 | Emergency failsafe across all phases |
| **Max Message Length** | 500 characters | Input validation |
| **Max Messages in Conversation** | 50 | Database schema |
| **Max Message Content Length** | 2000 characters | Database schema |

---

## Input Validation Rules

The API enforces strict validation rules to ensure data quality and prevent errors.

### Bearer Token Validation

| Rule | Requirement |
|------|-------------|
| **Format** | `Authorization: Bearer <token>` |
| **Min Length** | 10 characters |
| **Required** | Yes (for all protected endpoints) |
| **Validation** | Against external API at `API_BASE_URL` |
| **Cache** | 3 minutes after successful validation |

**Error Response**:
```json
{
  "statusCode": 401,
  "success": false,
  "message": "Unauthorized - Invalid or missing token"
}
```

### Pincode Validation

| Rule | Requirement |
|------|-------------|
| **Format** | 6-digit Indian pincode |
| **Regex** | `/^[1-8][0-9]{5}$/` |
| **Example** | `110001`, `560001`, `400001` |
| **Invalid** | `900000` (starts with 9), `12345` (5 digits) |

### User Message Validation

| Rule | Requirement |
|------|-------------|
| **Required** | Yes, non-empty after trim |
| **Max Length** | 500 characters |
| **Must Match Options** | ⚠️ **CRITICAL**: Must exactly match one of the provided options (case-insensitive) |

**Example**:
```json
// AI provides options:
"options": ["Yes", "No", "Maybe"]

// Valid user responses:
"yes"     // ✅ Matches (case-insensitive)
"YES"     // ✅ Matches
"No"      // ✅ Matches

// Invalid responses:
"yeah"    // ❌ Doesn't match exactly
"nope"    // ❌ Doesn't match exactly
"Yes!"    // ❌ Extra character
```

**Why This Matters**:
- Prevents ambiguous responses that AI can't process
- Ensures conversation stays on track
- Frontend must present options as clickable buttons or constrained inputs
- **Do not allow freeform text input** unless it's the initial conversation start

### Conversation Start Validation

```json
{
  "pincode": "110001",      // Required: 6-digit Indian pincode
  "dispensor_id": "DISP-1", // Required: Non-empty string
  "warehouse_id": "WH-001"  // Required: Non-empty string
}
```

### Conversation Message Validation

```json
{
  "conversation_id": "674a1b2c...",  // Required: Valid MongoDB ObjectId
  "message": "Yes"                    // Required: Must match provided option
}
```

---

## Response Compression

The API automatically compresses responses to reduce bandwidth usage.

### Compression Configuration

| Property | Value |
|----------|-------|
| **Algorithm** | Gzip |
| **Compression Level** | 6 (balanced speed/ratio) |
| **Min Response Size** | 1 KB |
| **Compression Ratio** | ~70% reduction for JSON responses |

### How It Works

1. Client sends request (optionally with `Accept-Encoding: gzip` header)
2. API processes request
3. If response > 1KB, automatically compress with gzip
4. Response includes `Content-Encoding: gzip` header
5. Modern browsers/HTTP clients automatically decompress

### Disable Compression

If needed, send this header to disable compression:

```http
Accept-Encoding: identity
```

**Note**: Most HTTP clients (axios, fetch) handle gzip automatically.

---

## Database Configuration

Understanding database configuration helps explain system behavior and performance.

### MongoDB Connection Pool

| Setting | Value | Impact |
|---------|-------|--------|
| **Max Pool Size** | 50 | Max 50 concurrent DB connections |
| **Min Pool Size** | 10 | Always keep 10 connections ready |
| **Max Idle Time** | 30 seconds | Close idle connections after 30s |
| **Socket Timeout** | 45 seconds | MongoDB operation timeout |
| **Server Selection Timeout** | 5 seconds | Fail fast if DB is down |

### Compression

| Setting | Value |
|---------|-------|
| **Compressor** | zlib |
| **Compression Level** | 6 |
| **Bandwidth Reduction** | ~70% |

### Write Safety

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Write Concern** | `majority` | Wait for replica confirmation |
| **Journal** | `true` | Wait for journal write (durability) |
| **Auto Index** | Development only | Production indexes created manually |

### Why This Matters

- **Connection pooling** means faster response times (<5ms vs 50-200ms)
- **Compression** reduces network traffic between API and MongoDB
- **Write concern** ensures data is safely persisted before responding
- **Connection limits** prevent database overload during traffic spikes

---

## Background Jobs

The system runs automated background jobs for maintenance.

### Conversation Abandonment Job

**Purpose**: Automatically mark stale conversations as abandoned

| Property | Value |
|----------|-------|
| **First Run** | Immediately on server startup |
| **Interval** | Every 5 minutes (300,000ms) |
| **Criteria** | `status = 'active'` AND `updatedAt < (now - 30 minutes)` |
| **Action** | Update matching conversations to `status = 'abandoned'` |
| **Logging** | Logs count of abandoned conversations |

**What Gets Updated**:
```javascript
{
  status: 'active' → 'abandoned'
}
```

**Performance**:
- Typically updates 0-10 conversations per run
- Runs asynchronously (doesn't block API requests)
- Uses MongoDB bulk update for efficiency

### Cache Cleanup Jobs

**Token Cache Cleanup**:
- **Interval**: Every 5 minutes
- **Action**: Remove expired token entries (>3 minutes old)
- **Impact**: Prevents memory bloat from old tokens

**Weather Cache Cleanup**:
- **Interval**: Every 16 minutes
- **Action**: Remove expired weather entries (>15 minutes old)
- **Impact**: Keeps weather data fresh and memory usage low

---

## Summary for Frontend Developers

### Critical Behaviors to Handle

1. **✅ Rate Limits**
   - Implement retry logic with exponential backoff
   - Show user-friendly messages when rate limited
   - Monitor `X-RateLimit-Remaining` header

2. **✅ Timeouts**
   - Show loading indicators for AI operations
   - Implement 30-second timeout warnings
   - Handle timeout errors gracefully

3. **✅ Auto-Abandonment**
   - Warn users at 25+ minutes of inactivity
   - Handle "conversation not found" errors (abandoned mid-session)
   - Provide "start new conversation" option

4. **✅ Option Matching**
   - **ALWAYS use provided options exactly** (buttons, dropdowns, radio buttons)
   - **Never allow freeform text** for option-based questions
   - Use case-insensitive matching if implementing autocomplete

5. **✅ Caching Awareness**
   - Token validation may take 200-500ms on first request
   - Weather data refreshes every 15 minutes
   - Don't expect real-time weather updates

### Testing Tips

- Test with expired conversations (wait 30+ minutes)
- Test rate limits (make 21 chat requests in 60 seconds)
- Test with invalid options ("yes!" instead of "yes")
- Monitor response headers for rate limit info
- Check health endpoint for cache statistics

---

## Related Documentation

- [API Quick Start Guide](API_QUICKSTART.md) - Integration examples
- [Chat Functionality](CHAT_FUNCTIONALITY.md) - Detailed conversation flow
- [Admin Routes](ADMIN_ROUTES.md) - Admin-specific behaviors
- [Architecture](ARCHITECTURE.md) - System design and components
