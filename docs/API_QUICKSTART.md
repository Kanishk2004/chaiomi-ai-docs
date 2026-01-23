# API Quick Start Guide

A practical guide for frontend developers to quickly integrate with the Tea Recommendation API. This guide covers common use cases and integration patterns.

## Table of Contents

- [Getting Started](#getting-started)
- [Common Integration Patterns](#common-integration-patterns)
- [Chat Flow Integration](#chat-flow-integration)
- [User Conversations](#user-conversations)
- [Admin Operations](#admin-operations)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)

---

## Getting Started

### Base URL

```
Production: https://your-api-domain.com
Development: http://localhost:8000
```

### Authentication

All endpoints (except health check) require authentication.

**User Endpoints:**
```http
Authorization: Bearer <user-token>
```

**Admin Endpoints:**
```http
x-admin-api-key: <admin-api-key>
```

### Test API Health

```bash
curl http://localhost:8000/api/v1/healthcheck
```

**Expected Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "API is healthy",
  "data": {
    "status": "healthy",
    "database": "connected",
    "uptime": "2h 34m 12s",
    "memory": { "used": "245 MB", "total": "4096 MB" },
    "cache": { ... }
  }
}
```

---

## Common Integration Patterns

### Pattern 1: Complete Chat Conversation Flow

**Use Case**: User wants a tea recommendation through conversational interface.

#### Step 1: Start Conversation

```bash
POST /api/v1/chat/start
Authorization: Bearer <user-token>
Content-Type: application/json

{
  "pincode": "110001",
  "dispensor_id": "DISP-001",
  "warehouse_id": "WH-001"
}
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Conversation started successfully",
  "data": {
    "conversationId": "674a1b2c3d4e5f6789012345",
    "question": "Hey there! How are you feeling right now?",
    "options": ["Great, really energetic!", "Okay, just regular", "Tired and need a boost", "Stressed and need to relax"],
    "questionType": "mood_check",
    "phase": "mood_analysis",
    "questionCount": 1
  }
}
```

**⏱️ Expected Time**: 2-5 seconds (fetches weather, inventory, preferences)

#### Step 2: Send User Response

```bash
POST /api/v1/chat/message
Authorization: Bearer <user-token>
Content-Type: application/json

{
  "conversation_id": "674a1b2c3d4e5f6789012345",
  "message": "Tired and need a boost"
}
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Message processed successfully",
  "data": {
    "conversationId": "674a1b2c3d4e5f6789012345",
    "question": "Got it! What's been keeping you busy lately?",
    "options": ["Work/Study", "Physical activity", "Social events", "Just the day-to-day"],
    "questionType": "energy_level",
    "phase": "mood_analysis",
    "questionCount": 2
  }
}
```

**⏱️ Expected Time**: 3-8 seconds (AI processing)

#### Step 3: Continue Until Recipe

Repeat Step 2 until you receive a recipe response:

```json
{
  "statusCode": 200,
  "success": true,
  "message": "Recipe generated successfully",
  "data": {
    "conversationId": "674a1b2c3d4e5f6789012345",
    "question": "Here's your personalized tea recipe...",
    "recipe": {
      "name": "Energizing Ginger Chai",
      "cup_size": "M",
      "brew_type": "Milk+Water",
      "sweetener": "Normal Sugar",
      "spices": ["Ginger", "Cardamom"],
      "temperature": "Hot",
      "mood_alignment": "Energy boost with warming spices"
    },
    "options": ["Yes, make my tea", "Cancel"],
    "phase": "finalized",
    "questionCount": 7
  }
}
```

#### Step 4: Confirm or Cancel

```bash
POST /api/v1/chat/message
Authorization: Bearer <user-token>
Content-Type: application/json

{
  "conversation_id": "674a1b2c3d4e5f6789012345",
  "message": "Yes, make my tea"
}
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Conversation completed successfully",
  "data": {
    "conversationId": "674a1b2c3d4e5f6789012345",
    "status": "completed",
    "finalRecipe": { ... }
  }
}
```

---

### Pattern 2: Retrieve Conversation Details

**Use Case**: User navigates away and comes back, need to restore conversation state.

```bash
GET /api/v1/chat/:conversationId
Authorization: Bearer <user-token>
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Conversation retrieved successfully",
  "data": {
    "conversationId": "674a1b2c3d4e5f6789012345",
    "userId": "user123",
    "status": "active",
    "questionCount": 4,
    "messageCount": 8,
    "conversationPhase": "mood_confirmation",
    "messages": [
      {
        "role": "assistant",
        "content": {
          "question": "Hey there! How are you feeling right now?",
          "options": ["Great, really energetic!", "Okay, just regular", ...]
        },
        "timestamp": "2025-12-24T10:30:00.000Z"
      },
      {
        "role": "user",
        "content": "Tired and need a boost",
        "timestamp": "2025-12-24T10:30:15.000Z"
      }
    ],
    "context": {
      "weather": {
        "temperature": 22,
        "condition": "Clear",
        "humidity": 65,
        "pincode": "110001",
        "lastUpdated": "2025-12-24T10:29:50.000Z"
      },
      "availableInventory": {
        "available_cup_size": ["S", "M", "L"],
        "available_brew_type": ["Full Milk", "Milk+Water"],
        "available_sweetners": ["Normal Sugar", "Less Sugar"],
        "available_spices": ["Ginger", "Cardamom"],
        "available_tempratures": ["Hot", "Warm"]
      },
      "userPreferences": {
        "preferences": {},
        "hasPreferences": false
      }
    },
    "moodAnalysis": {
      "emotionalTone": "tired",
      "energyLevel": "low",
      "seeking": "energy",
      "confidence": 8
    },
    "suggestedRecipe": null,
    "createdAt": "2025-12-24T10:30:00.000Z",
    "updatedAt": "2025-12-24T10:32:45.000Z"
  }
}
```

**Use This To**:
- Display conversation history
- Show current question and options
- Resume conversation from where user left off
- Check if conversation is still active (not abandoned)

---

### Pattern 3: List User's Conversations

**Use Case**: Show user their conversation history with filters.

```bash
GET /api/v1/user/conversations/:user_id?page=1&limit=10&status=completed
Authorization: Bearer <user-token>
```

**Query Parameters:**
- `page` (optional): Page number, default 1
- `limit` (optional): Items per page, default 10, max 100
- `status` (optional): Filter by status (`active`, `completed`, `abandoned`)

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Conversations retrieved successfully",
  "data": {
    "conversations": [
      {
        "conversationId": "674a1b2c3d4e5f6789012345",
        "status": "completed",
        "questionCount": 7,
        "messageCount": 14,
        "context": {
          "weather": {
            "temperature": 22,
            "condition": "Clear",
            "humidity": 65,
            "pincode": "110001",
            "lastUpdated": "2025-12-24T10:29:50.000Z"
          },
          "moodAnalysis": {
            "emotionalTone": "tired",
            "energyLevel": "low",
            "seeking": "energy",
            "confidence": 8
          }
        },
        "conversationPhase": "finalized",
        "suggestedRecipe": {
          "name": "Energizing Ginger Chai",
          "cup_size": "M",
          "brew_type": "Milk+Water",
          "sweetener": "Normal Sugar",
          "spices": ["Ginger", "Cardamom"],
          "temperature": "Hot",
          "mood_alignment": "Energy boost with warming spices"
        },
        "createdAt": "2025-12-24T10:30:00.000Z",
        "updatedAt": "2025-12-24T10:35:00.000Z"
      }
    ],
    "userId": "user123",
    "totalConversations": 27,
    "processingTime": "15ms",
    "timestamp": "2025-12-24T12:00:00.000Z"
  }
}
```

**Use This For**:
- Conversation history page
- "Your past recommendations" feature
- Reorder previous recipes

---

### Pattern 4: Delete Conversation

**Use Case**: User wants to clear conversation history or remove a specific conversation.

**Delete Single Conversation:**
```bash
DELETE /api/v1/chat/:conversationId
Authorization: Bearer <user-token>
```

**Delete All User Conversations:**
```bash
DELETE /api/v1/user/conversations/:user_id
Authorization: Bearer <user-token>
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Conversation(s) deleted successfully",
  "data": {
    "deletedCount": 5
  }
}
```

---

### Pattern 5: Regenerate Recipe Variation

**Use Case**: User completed a conversation but wants a different recipe variation with the same mood/context.

**Features:**
- Max 3 total recipes (1 original + 2 regenerations)
- AI generates different variations using different spices, ratios, or brew types
- Only works on completed conversations
- Returns metadata about remaining attempts

**Regenerate Recipe:**
```bash
POST /api/v1/chat/regenerate
Authorization: Bearer <user-token>
Content-Type: application/json

{
  "conversation_id": "674a1b2c3d4e5f6789012345"
}
```

**Response (Success):**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Recipe regenerated successfully",
  "data": {
    "conversationId": "674a1b2c3d4e5f6789012345",
    "recipe": {
      "name": "Aromatic Cardamom Chai",
      "spices": [
        { "spice1": "Cardamom", "ratio": 70 },
        { "spice2": "Ginger", "ratio": 30 },
        { "reasoning": "Cardamom for aromatic warmth, ginger for subtle energy" }
      ],
      "chaiStrength": "Medium",
      "brewType": "Full Milk",
      "temperature": {
        "value": "80°C",
        "reasoning": "Warm but not too hot for comfort"
      },
      "sweetness": "Medium Sugar",
      "sweeteners": [
        { "sweetener1": "Sugar", "ratio": 100 },
        { "sweetener2": "Jaggery", "ratio": 0 },
        { "reasoning": "Classic sugar for clean sweetness" }
      ],
      "logic": "A soothing cardamom-forward blend perfect for your calm mood"
    },
    "attemptNumber": 2,
    "maxAttempts": 3,
    "remainingAttempts": 1
  }
}
```

**Response (Limit Reached):**
```json
{
  "statusCode": 400,
  "success": false,
  "message": "Maximum recipe regeneration limit (3) reached",
  "data": null
}
```

**Response (Not Completed):**
```json
{
  "statusCode": 400,
  "success": false,
  "message": "Cannot regenerate recipe for active conversation. Only completed conversations can be regenerated.",
  "data": null
}
```

**⏱️ Expected Time**: 3-6 seconds (AI processing)

**Use This To**:
- Let users request alternative recipes without restarting conversation
- Show "Try another variation" button after recipe confirmation
- Display remaining attempts (e.g., "2 variations remaining")
- Handle gracefully when limit is reached

---

## Chat Flow Integration

### Frontend State Management

```javascript
// Example state structure
const chatState = {
  conversationId: null,
  status: 'idle', // 'idle' | 'loading' | 'active' | 'completed' | 'abandoned'
  currentQuestion: '',
  currentOptions: [],
  questionType: '',
  phase: '',
  messages: [],
  recipe: null,
  error: null,
  inactivityTimer: null
};
```

### Handling Conversation Phases

| Phase | Question Count | User Experience |
|-------|----------------|-----------------|
| `mood_analysis` | 1-3 | Open-ended mood questions |
| `mood_confirmation` | 4-6 | Confirming mood interpretation |
| `tea_preference` | 6-7 | Tea suggestion or sensory preferences |
| `finalized` | 7 | Recipe confirmation |

**Key Points**:
- Questions are sequential - wait for previous response before next
- Each phase has a purpose - don't skip or rush
- Options must be presented as selectable UI elements (buttons, chips)
- **Never allow freeform text input for option-based responses**

### Recommended UI Flow

1. **Start Screen**
   - Location input (pincode)
   - Dispenser & warehouse selection
   - "Start Chat" button

2. **Chat Screen**
   - Message history (scrollable)
   - Current question display
   - Option buttons (NOT text input)
   - Loading indicators
   - Inactivity timer warning (at 25+ minutes)

3. **Recipe Screen**
   - Full recipe display
   - "Confirm" and "Cancel" buttons
   - Option to start new conversation

4. **History Screen**
   - List of past conversations
   - Filter by status
   - Pagination
   - Delete options

---

## Admin Operations

### Get Conversation Analytics

```bash
GET /api/v1/admin/analytics
x-admin-api-key: <admin-api-key>
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "data": {
    "overview": {
      "totalConversations": 1247,
      "activeConversations": 23,
      "completedConversations": 892,
      "abandonedConversations": 332
    },
    "byPhase": {
      "mood_analysis": 15,
      "mood_confirmation": 5,
      "tea_preference": 2,
      "finalized": 1
    },
    "averageQuestions": 6.4,
    "completionRate": "71.5%",
    "abandonmentRate": "26.6%"
  }
}
```

### List All Conversations with Filters

```bash
GET /api/v1/admin/conversations?status=active&page=1&limit=20&startDate=2025-12-01
x-admin-api-key: <admin-api-key>
```

**Available Filters:**
- `status`: `active`, `completed`, `abandoned`
- `conversationPhase`: `mood_analysis`, `mood_confirmation`, `tea_preference`, `finalized`
- `pincode`: 6-digit pincode
- `userId`: User ID
- `dispenserId`: Dispenser ID
- `warehouseId`: Warehouse ID
- `startDate`: ISO date string (conversations after this date)
- `endDate`: ISO date string (conversations before this date)
- `page`: Page number (default 1)
- `limit`: Items per page (default 20)

### Bulk Delete with Preview

**Preview Mode** (shows count without deleting):
```bash
DELETE /api/v1/admin/conversations/bulk-delete?status=abandoned
x-admin-api-key: <admin-api-key>
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Preview mode: No conversations deleted",
  "data": {
    "preview": true,
    "matchCount": 45,
    "filters": { "status": "abandoned" }
  }
}
```

**Execute Deletion** (confirm=true):
```bash
DELETE /api/v1/admin/conversations/bulk-delete?status=abandoned&confirm=true
x-admin-api-key: <admin-api-key>
```

**Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "45 conversations deleted successfully",
  "data": {
    "deletedCount": 45,
    "filters": { "status": "abandoned" }
  }
}
```

### Export Conversations

```bash
GET /api/v1/admin/conversations/export?status=completed&startDate=2025-12-01
x-admin-api-key: <admin-api-key>
```

**Response**: JSON file download with array of conversations

---

## Error Handling

### Common Error Responses

#### 400 Bad Request
```json
{
  "statusCode": 400,
  "success": false,
  "message": "Invalid pincode format",
  "error": "Pincode must be a 6-digit Indian pincode"
}
```

**Causes**:
- Invalid input format
- Missing required fields
- User response doesn't match provided options

#### 401 Unauthorized
```json
{
  "statusCode": 401,
  "success": false,
  "message": "Unauthorized - Invalid or missing token"
}
```

**Causes**:
- Missing Authorization header
- Invalid Bearer token
- Expired token (after cache TTL)

#### 404 Not Found
```json
{
  "statusCode": 404,
  "success": false,
  "message": "Conversation not found or has been abandoned"
}
```

**Causes**:
- Conversation ID doesn't exist
- Conversation was auto-abandoned (30+ minutes inactive)
- Conversation was deleted

#### 429 Too Many Requests
```json
{
  "statusCode": 429,
  "success": false,
  "message": "Too many requests from this IP, please try again later",
  "error": "Rate limit exceeded"
}
```

**Response Headers**:
- `Retry-After`: 45 (seconds)
- `X-RateLimit-Reset`: 1640000000 (Unix timestamp)

**Causes**:
- Exceeded rate limit (20 chat requests/min or 100 standard requests/min)

#### 503 Service Unavailable
```json
{
  "statusCode": 503,
  "success": false,
  "message": "Request timeout - operation took too long"
}
```

**Causes**:
- OpenAI API timeout (>20 seconds)
- Global request timeout (>30 seconds)
- External service (inventory, weather, preferences) unavailable

### Recommended Error Handling Strategy

```javascript
// Pseudocode example
try {
  const response = await fetch(apiUrl, options);
  const data = await response.json();
  
  if (!data.success) {
    switch (data.statusCode) {
      case 400:
        // Show validation error to user
        showError(data.message);
        break;
      
      case 401:
        // Redirect to login
        redirectToLogin();
        break;
      
      case 404:
        // Conversation not found/abandoned
        if (data.message.includes('abandoned')) {
          showMessage('Your conversation has expired. Starting a new one...');
          startNewConversation();
        }
        break;
      
      case 429:
        // Rate limited - show retry after time
        const retryAfter = response.headers.get('Retry-After');
        showMessage(`Too many requests. Please wait ${retryAfter} seconds.`);
        setTimeout(() => retryRequest(), retryAfter * 1000);
        break;
      
      case 503:
        // Service timeout
        showMessage('Request timed out. Please try again.');
        enableRetryButton();
        break;
      
      default:
        showGenericError();
    }
  }
} catch (error) {
  // Network error
  showMessage('Connection failed. Please check your internet.');
}
```

---

## Best Practices

### 1. Always Use Provided Options

❌ **Don't:**
```javascript
// Freeform text input
<input type="text" placeholder="Type your answer..." />
```

✅ **Do:**
```javascript
// Button/chip selection
options.map(option => (
  <button onClick={() => sendMessage(option)}>
    {option}
  </button>
))
```

### 2. Implement Inactivity Warnings

```javascript
// Start timer when conversation starts
let inactivityTimer;

function resetInactivityTimer() {
  clearTimeout(inactivityTimer);
  
  // Warn at 25 minutes
  inactivityTimer = setTimeout(() => {
    showWarning('Your conversation will expire in 5 minutes due to inactivity.');
  }, 25 * 60 * 1000);
}

// Reset timer on every user action
function sendMessage(message) {
  resetInactivityTimer();
  // ... send message
}
```

### 3. Handle Loading States

```javascript
// Show loading for AI operations
setState({ loading: true });
const response = await chatAPI.sendMessage(message);
setState({ loading: false });

// Estimated times:
// - Start conversation: 2-5 seconds
// - Send message: 3-8 seconds
// - Get conversation: <1 second (usually cached)
```

### 4. Monitor Rate Limits

```javascript
// Check rate limit headers
const remaining = response.headers.get('X-RateLimit-Remaining');
const reset = response.headers.get('X-RateLimit-Reset');

if (remaining < 5) {
  showWarning('You are approaching the request limit.');
}
```

### 5. Cache Conversation ID

```javascript
// Store conversation ID locally
localStorage.setItem('activeConversationId', conversationId);

// On app reload, check if conversation is still active
const savedId = localStorage.getItem('activeConversationId');
if (savedId) {
  try {
    const conversation = await getConversation(savedId);
    if (conversation.status === 'active') {
      resumeConversation(conversation);
    } else {
      localStorage.removeItem('activeConversationId');
    }
  } catch {
    // Conversation not found or abandoned
    localStorage.removeItem('activeConversationId');
  }
}
```

### 6. Display Recipe Clearly

```javascript
// Show all recipe details to user
const RecipeDisplay = ({ recipe }) => (
  <div className="recipe-card">
    <h2>{recipe.name}</h2>
    <ul>
      <li>Size: {recipe.cup_size}</li>
      <li>Brew: {recipe.brew_type}</li>
      <li>Sweetness: {recipe.sweetener}</li>
      <li>Spices: {recipe.spices.join(', ')}</li>
      <li>Temperature: {recipe.temperature}</li>
    </ul>
    <p className="mood-note">{recipe.mood_alignment}</p>
  </div>
);
```

### 7. Test Edge Cases

- ✅ User navigates away mid-conversation (test resume)
- ✅ Conversation expires while user is viewing it (30+ min)
- ✅ User hits rate limit (make 21 requests in 60 seconds)
- ✅ Network timeout during AI processing (>30 seconds)
- ✅ Invalid token/expired session
- ✅ User tries to send message not matching options

---

## Quick Reference

### Endpoint Cheat Sheet

| Action | Method | Endpoint | Auth |
|--------|--------|----------|------|
| Check health | GET | `/api/v1/healthcheck` | None |
| Start chat | POST | `/api/v1/chat/start` | Bearer |
| Send message | POST | `/api/v1/chat/message` | Bearer |
| Get conversation | GET | `/api/v1/chat/:id` | Bearer |
| Delete conversation | DELETE | `/api/v1/chat/:id` | Bearer |
| List user convos | GET | `/api/v1/user/conversations/:user_id` | Bearer |
| Delete user convos | DELETE | `/api/v1/user/conversations/:user_id` | Bearer |
| Admin analytics | GET | `/api/v1/admin/analytics` | Admin Key |
| Admin list | GET | `/api/v1/admin/conversations` | Admin Key |
| Admin export | GET | `/api/v1/admin/conversations/export` | Admin Key |

### Rate Limits

- **Chat Operations**: 20 requests/minute
- **Standard Operations**: 100 requests/minute  
- **Admin Operations**: 30 requests/minute

### Timeouts

- **Global**: 30 seconds
- **OpenAI**: 20 seconds

### Conversation Lifecycle

- **Active Duration**: 30 minutes of inactivity allowed
- **Status Check**: Every 5 minutes
- **Token Cache**: 3 minutes
- **Weather Cache**: 15 minutes

---

## Next Steps

- 📖 Read [BACKEND_BEHAVIORS.md](BACKEND_BEHAVIORS.md) for detailed system behaviors
- 🔄 Review [CHAT_FUNCTIONALITY.md](CHAT_FUNCTIONALITY.md) for conversation phase details
- 🔧 Check [ADMIN_ROUTES.md](ADMIN_ROUTES.md) for admin-specific features
- 🧪 Test using [Swagger UI](http://localhost:8000/api-docs)

---

## Support

For issues or questions:
- Check the Swagger documentation at `/api-docs`
- Review error messages carefully - they're descriptive
- Monitor rate limit headers to avoid 429 errors
- Test with health check endpoint first
