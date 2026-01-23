# Tea Recommendation API - System Architecture

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Core Components](#core-components)
- [Data Flow](#data-flow)
- [Authentication & Authorization](#authentication--authorization)
- [Database Schema](#database-schema)
- [External Service Integration](#external-service-integration)
- [Caching Strategy](#caching-strategy)
- [API Flows](#api-flows)
- [Error Handling](#error-handling)
- [Security Considerations](#security-considerations)
- [Performance Optimization](#performance-optimization)

---

## Overview

The Tea Recommendation API is an AI-powered conversational tea recommendation system that provides personalized beverage suggestions through a multi-phase chat interface. The system analyzes user mood, preferences, real-time weather, and ingredient availability to suggest the perfect tea recipe.

### Key Capabilities

- **Multi-Phase Chat**: Structured conversation flow through mood analysis, confirmation, and preference gathering
- **Mood-Aware Recommendations**: Analyzes emotional tone, energy level, and user needs
- **Context-Aware**: Integrates weather data, inventory status, and user history
- **Real-time Processing**: Leverages OpenAI GPT-4.1-mini for natural conversation generation
- **Admin Dashboard**: Comprehensive management, analytics, and audit logging
- **Scalable Architecture**: Built with performance optimization through intelligent caching and connection pooling

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Client Applications                         │
│                    (Mobile Apps, Web Dashboards)                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │ HTTPS/REST
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        API Gateway Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   Swagger    │  │  CORS &      │  │  Request Validation &    │  │
│  │    Docs      │  │  Security    │  │  Token Authentication    │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└────────────────────────────────┬────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Application Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   Routes     │  │ Controllers  │  │     Processors           │  │
│  │  - Health    │  │  - Health    │  │  - Chat                  │  │
│  │  - Chat      │  │  - Chat      │  │                          │  │
│  │  - User      │  │  - User      │  │                          │  │
│  │  - Admin     │  │  - Admin     │  │                          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└────────────────────────────────┬────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Service Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   Database   │  │   Weather    │  │   Inventory &            │  │
│  │   Service    │  │   Service    │  │   User Preference        │  │
│  │              │  │  (Cached)    │  │   Services               │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└────────────────────────────────┬────────────────────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Data & External Services                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   MongoDB    │  │  OpenAI API  │  │  External APIs           │  │
│  │   Database   │  │ GPT-4.1-mini │  │  - Weather               │  │
│  │              │  │              │  │  - User Profile          │  │
│  │              │  │              │  │  - Inventory             │  │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Architectural Patterns

- **Layered Architecture**: Clear separation between routes, controllers, processors, and services
- **Service-Oriented**: Modular services for specific business logic
- **Repository Pattern**: Database operations abstracted in service layer
- **Middleware Chain**: Authentication, validation, and error handling
- **Caching Strategy**: In-memory caching for frequently accessed data

---

## Technology Stack

### Core Technologies

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | Node.js | v18+ | JavaScript runtime environment |
| Framework | Express.js | v5.1.0 | Web application framework |
| Database | MongoDB | - | NoSQL document database |
| ODM | Mongoose | v9.0.0 | MongoDB object modeling |
| AI Engine | OpenAI API | GPT-4.1-mini | Natural language processing |

### Supporting Libraries

| Library | Purpose |
|---------|---------|
| Swagger UI Express | API documentation |
| dotenv | Environment variable management |
| cors | Cross-origin resource sharing |
| node-fetch | HTTP client for external APIs |

---

## Core Components

### 1. Routes Layer

**Location**: `src/routes/`

Defines API endpoints and maps them to controller functions.

- `index.js` - Central route aggregator
- `healthCheck.routes.js` - System health monitoring
- `chat.routes.js` - Interactive chat endpoints
- `user.routes.js` - User-specific operations

**Responsibilities**:
- URL path definition
- HTTP method mapping
- Middleware attachment
- Route-level validation

### 2. Middleware Layer

**Location**: `src/middlewares/`

**requestValidator.js** - Token Authentication & Caching

```javascript
Responsibilities:
├── Extract Bearer token from Authorization header
├── Validate token format
├── Check token cache (3-minute TTL)
├── Authenticate via external API if not cached
├── Attach user data to request object
└── Cache validation results
```

**Features**:
- Token validation caching (3-minute duration)
- Automatic cache cleanup (5-minute intervals)
- Memory usage monitoring
- Cache statistics for monitoring

**adminAuth.js** - Admin API Key Authentication
- Validates `x-admin-api-key` header
- Compares against `ADMIN_API_KEY` environment variable
- Blocks unauthorized admin access

**rateLimiter.js** - In-Memory Rate Limiting
- Standard: 100 requests/min (GET/DELETE operations)
- AI Operations: 20 requests/min (POST chat operations)
- Admin: 30 requests/min (all admin endpoints)
- Cleanup old entries every 60 seconds

**timeout.js** - Request Timeout Protection
- Global 30-second timeout for all requests
- Prevents hanging requests
- Returns 503 Service Unavailable on timeout

### 3. Controllers Layer

**Location**: `src/controllers/`

Business logic coordinators that handle request/response flow.

#### healthCheck.controller.js
- System health status
- Database connectivity check
- Memory usage reporting
- Cache statistics (token & weather)

#### chat.controller.js
- Conversation initialization
- Message processing
- Context management
- Conversation retrieval and deletion
- State validation

#### user.controller.js
- User conversation retrieval (paginated with filters)
- Bulk deletion operations
- Query parameter validation

#### admin.controller.js
- List all conversations with advanced filters
- Export conversations to JSON
- Bulk delete with preview mode
- Get conversation analytics and statistics
- View admin action audit logs

### 4. Processors Layer

**Location**: `src/processors/`

Core business logic for complex operations.

#### chat.processor.js

```javascript
Chat Flow:
1. Initialize conversation with context
2. Generate contextual questions based on conversation phase
3. Process user responses and update conversation state
4. Transition between phases (mood_analysis → tea_preference)
5. Generate tea recommendations when user confirms preferences
6. Mark conversation as finalized with suggested recipe
7. Store complete conversation history
```

### 5. Services Layer

**Location**: `src/services/`

External integrations and data access.

#### db.service.js
- CRUD operations for recommendations
- CRUD operations for conversations
- Pagination logic
- Query building
- Error handling

#### weather.service.js
- OpenWeatherMap API integration
- Weather data caching (15-minute TTL)
- Pincode-based lookup
- Rate limiting (60 calls/minute)
- Cache statistics

#### inventory.service.js
- External inventory API integration
- Ingredient availability validation
- Warehouse/dispenser filtering

#### userPreference.service.js
- External user API integration
- User preference retrieval
- Historical data access

#### chat.service.js
- OpenAI chat completions
- Conversation context management
- Recipe generation with retry logic
- JSON response parsing
- Timeout handling (20s default)

### 6. Models Layer

**Location**: `src/models/`

MongoDB schema definitions.

#### Conversations.js
```javascript
Schema:
├── userId: String (required)
├── status: String (active|completed|abandoned)
├── conversationPhase: String (mood_analysis|tea_preference|finalized)
├── messages: Array of Objects
│   ├── role: String (user|assistant)
│   ├── content: String
│   └── timestamp: Date
├── context: Object
│   ├── weather: Object
│   ├── availableInventory: Object
│   └── userPreferences: Object
├── suggestedRecipe: Object (optional)
│   ├── name: String
│   ├── description: String
│   └── ingredients: Array
├── dispensorId: String
├── warehouseId: String
├── pincode: String
├── moodAnalysis: Object
│   ├── emotionalTone: String
│   ├── energyLevel: String
│   ├── seeking: String
│   └── confidence: Number (0-10)
├── createdAt: Date (indexed)
└── updatedAt: Date
```

**Virtuals**:
- `lastMessage`: Returns last message from messages array
- `lastUserMessage`: Returns last user message
- `isExpired`: Returns true if active and updatedAt > 15 minutes ago

**Instance Methods**:
- `addMessage(role, content)`: Add message to conversation
- `incrementQuestionCount()`: Increment question counter
- `getUserMessages()`: Get only user messages
- `getConversationString()`: Get formatted conversation history

**Static Methods**:
- `findByConversationId(id)`: Find by ID
- `findActiveByUserId(userId)`: Get active conversations
- `findByUserIdWithLimit(userId, limit)`: Get user conversations with limit
- `markConversationsAbandoned()`: Auto-abandon stale conversations (30min)

#### AdminLog.js
```javascript
Schema:
├── action: String (enum: VIEW_CONVERSATION, DELETE_CONVERSATION, BULK_DELETE_CONVERSATIONS, etc.)
├── summary: String (max 500 chars)
├── filters: Mixed (applied filters)
├── affectedCount: Number (default: 0)
├── metadata: Mixed (additional data)
├── ipAddress: String
├── userAgent: String
├── createdAt: Date (indexed)
└── updatedAt: Date
```

**Indexes**:
- `action` (ascending)
- `createdAt` (descending)

### 7. Configuration Layer

**Location**: `src/config/`

- `db.js` - MongoDB connection with connection pooling and compression
- `env.js` - Environment variable loading and validation
- `swagger.js` - Swagger/OpenAPI documentation configuration

**MongoDB Connection Pool Settings**:
```javascript
{
  maxPoolSize: 50,        // Max 50 concurrent connections
  minPoolSize: 10,        // Keep 10 connections ready
  maxIdleTimeMS: 30000,   // Close idle connections after 30s
  socketTimeoutMS: 45000,
  serverSelectionTimeoutMS: 5000,
  compressors: ['zlib'], 
  zlibCompressionLevel: 6 // ~70% bandwidth reduction
}
```

---

## Data Flow

### Interactive Chat Flow

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ POST /api/v1/chat/start
       │ { pincode, dispensor_id, warehouse_id }
       ▼
┌────────────────────────┐
│  chat.controller       │
│  - Validate inputs     │
│  - Extract user info   │
└──────────┬─────────────┘
           ▼
┌────────────────────────────────────────┐
│  chat.processor                        │
│  - Fetch weather & preferences         │
│  - Validate inventory                  │
│  - Generate initial question           │
│  - Create conversation record          │
│  - Set phase: mood_analysis            │
└────────────┬───────────────────────────┘
             ▼
      ┌──────────────┐
      │  Returns:    │
      │  - convId    │
      │  - question  │
      │  - phase     │
      └──────┬───────┘
             │
      ┌──────▼───────────────────────┐
      │  User sends messages         │
      │  POST /api/v1/chat/message   │
      │  { conversation_id, message }│
      └──────┬───────────────────────┘
             │ (Repeat through conversation phases)
             ▼
┌────────────────────────────────────────┐
│  chat.processor.processUserMessage     │
│  - Validate conversation state         │
│  - Append user message                 │
│  - Generate AI response based on phase │
│  - Progress phases with safety limits: │
│    * Q3: mood_analysis → mood_confirm  │
│    * Q6: mood_confirm → tea_preference │
│    * Q8/9: Generate recipe → finalized │
└────────────┬───────────────────────────┘
             ▼
      ┌──────────────────────┐
      │  When finalized:     │
      │  - Recipe generated  │
      │  - Status: completed │
      │  - suggestedRecipe   │
      └──────────────────────┘
```

---

## Authentication & Authorization

### Token-Based Authentication Flow

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ Request with Authorization header
       │ Authorization: Bearer <token>
       ▼
┌────────────────────────────────────────┐
│  extractBearerToken Middleware         │
│                                        │
│  1. Extract header                     │
│     ├─> Missing? → 401 Unauthorized    │
│     └─> Invalid format? → 400 Bad Req  │
│                                        │
│  2. Parse Bearer token                 │
│     ├─> Empty? → 401 Unauthorized      │
│     └─> Too short? → 400 Bad Request   │
│                                        │
│  3. Check token cache                  │
│     ├─> Cache hit (< 3 min old)        │
│     │   └─> Use cached user data       │
│     │                                  │
│     └─> Cache miss or expired          │
│         ├─> Call external API          │
│         │   GET /profile/get/{token}   │
│         ├─> Validate response          │
│         └─> Store in cache             │
│                                        │
│  4. Attach to request                  │
│     ├─> req.token = trimmedToken       │
│     ├─> req.user = userData            │
│     │   ├─> user_id                    │
│     │   ├─> name                       │
│     │   └─> other profile data         │
│     └─> next()                         │
└────────────────────────────────────────┘
```

### Cache Management

**Token Cache**:
- **Storage**: In-memory Map
- **TTL**: 3 minutes
- **Cleanup**: Every 5 minutes
- **Purpose**: Reduce external API calls

**Cache Statistics**:
```javascript
{
  totalEntries: 15,
  activeEntries: 12,
  expiredEntries: 3,
  estimatedMemoryKB: 9,
  cacheDurationSeconds: 180
}
```

---

## Database Schema

### Conversations Collection

```javascript
{
  _id: ObjectId,
  userId: "user_12345",
  pincode: "110001",
  dispenserId: "disp_001",
  warehouseId: "wh_mumbai_001",
  status: "completed",  // active | completed | abandoned
  conversationPhase: "finalized",  // mood_analysis | tea_preference | finalized
  messages: [
    {
      role: "assistant",
      content: {
        questionType: "mood_check",
        question: "How are you feeling right now?",
        options: ["Great!", "Okay", "Tired", "Stressed"],
        isComplete: false
      },
      timestamp: "2025-12-24T10:25:00.000Z"
    },
    {
      role: "user",
      content: "Tired",
      timestamp: "2025-12-24T10:25:30.000Z"
    }
  ],
  context: {
    weather: {
      temperature: 22,
      condition: "Clear",
      humidity: 65,
      pincode: "110001",
      lastUpdated: "2025-12-24T10:25:00.000Z"
    },
    availableInventory: {
      available_cup_size: ["S", "M", "L"],
      available_brew_type: ["Full Milk", "Milk+Water"],
      available_spices: ["Ginger", "Cardamom"],
      available_sweetners: ["Normal Sugar", "Less Sugar"],
      available_tempratures: ["Hot", "Warm"]
    },
    userPreferences: {
      preferences: { "Favorite Sip": ["Coffee", "Tea"] },
      hasPreferences: true
    }
  },
  moodAnalysis: {
    emotionalTone: "tired",
    energyLevel: "low",
    seeking: "energy",
    confidence: 8
  },
  suggestedRecipe: {
    name: "Energizing Ginger Chai",
    cup_size: "M",
    brew_type: "Full Milk",
    sweetener: "Normal Sugar",
    spices: ["Ginger", "Cardamom"],
    temperature: "Hot",
    mood_alignment: "Energy boost with warming spices"
  },
  createdAt: ISODate("2025-12-24T10:25:00.000Z"),
  updatedAt: ISODate("2025-12-24T10:30:00.000Z")
}
```

**Indexes**:
- `userId` (ascending) - User-specific queries
- `status` (ascending) - Status filtering
- `{ userId, status }` (compound) - Combined filtering
- `createdAt` (descending) - Chronological sorting

### AdminLog Collection

```javascript
{
  _id: ObjectId,
  action: "BULK_DELETE_CONVERSATIONS",  // enum of admin actions
  summary: "Bulk deleted 45 abandoned conversations",
  filters: {
    status: "abandoned"
  },
  affectedCount: 45,
  metadata: {
    confirm: true,
    deletedIds: ["674a...", "674b..."]
  },
  ipAddress: "192.168.1.1",
  userAgent: "Mozilla/5.0...",
  createdAt: ISODate("2025-12-24T10:30:00.000Z"),
  updatedAt: ISODate("2025-12-24T10:30:00.000Z")
}
```

**Action Types**:
- `VIEW_CONVERSATION`
- `DELETE_CONVERSATION`
- `BULK_DELETE_CONVERSATIONS`
- `EXPORT_CONVERSATIONS`
- `VIEW_ANALYTICS`
- `VIEW_CONVERSATIONS_LIST`

**Indexes**:
- `action` (ascending) - Action type filtering
- `createdAt` (descending) - Chronological sorting

---

## External Service Integration

### Rate Limiting

The API implements in-memory rate limiting to prevent abuse and ensure fair usage across all endpoints.

**Rate Limit Configuration**:

| Endpoint Category | Window | Max Requests | Applied To |
|-------------------|--------|--------------|------------|
| **Standard** | 60 seconds | 100 requests | GET/DELETE operations |
| **AI Operations** | 60 seconds | 20 requests | POST chat endpoints |
| **Admin** | 60 seconds | 30 requests | All admin endpoints |

**Features**:
- Per-IP tracking with automatic cleanup every 60 seconds
- Response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- 429 status code with `Retry-After` header when exceeded
- No external dependencies (Redis) - fully in-memory

---

## External Service Integration

### 1. OpenAI API (GPT-4.1-mini)

**Purpose**: Natural language processing and tea recommendation generation

**Integration Points**:
- Chat conversation management
- Context-aware question generation
- Tea recipe creation

**Configuration**:
- **Timeout**: 20 seconds
- **Model**: gpt-4.1-mini
- **Temperature**: 0.5 (0.3 for mood analysis, 0.7 for retries)
- **Max Tokens**: 800
- **Response Format**: JSON objects for structured data
- **Retry Logic**: 3 attempts for recipe generation with temperature adjustment

**Request Flow**:
```javascript
// Tea Recipe Generation
POST https://api.openai.com/v1/chat/completions
{
  model: "gpt-4.1-mini",
  messages: [
    {
      role: "system",
      content: "You are a tea recommendation expert..."
    },
    {
      role: "user",
      content: "Context: Weather={...}, Preferences={...}, Inventory={...}"
    }
  ],
  response_format: { type: "json_object" },
  timeout: 20000
}
```
) with retry logic
- Invalid/malformed JSON responses (automatic retry)
- Service unavailability (graceful fallback)
- Retry mechanism: 3 attempts for recipe generation with temperature adjustment (0.5 → 0.6 → 0.7
- Invalid/malformed JSON responses
- Service unavailability
- Retry mechanism (3 attempts for recipe generation)

### 2. Weather API (OpenWeatherMap)

**Purpose**: Real-time weather data for location-based recommendations

**Endpoint**: `https://api.openweathermap.org/data/2.5/weather?zip={pincode},IN&appid={apiKey}&units=metric`

**Caching Strategy**:
- Cache duration: 15 minutes
- Key format: `weather:${pincode}`
- Automatic cleanup every 16 minutes
- Rate limit: 60 calls/minute (tracked in-memory)

**Data Retrieved**:
```javascript
{
  temperature: 28,      // Celsius
  condition: "Clear",   // Weather condition
  humidity: 65,         // Percentage
  pincode: "110001",
  lastUpdated: "2025-12-24T10:30:00.000Z"
}
```

### 3. User Profile API

**Purpose**: User authentication and profile data

**Endpoint**: `GET {API_BASE_URL}/profile/get/{token}`

**Response**:
```javascript
{
  data: {
    user_id: "12345",
    name: "John Doe",
    email: "john@example.com",
    // Additional profile fields
  }
}
```

##Endpoint**: `GET {API_BASE_URL}/inventory/get/{dispensorId}/{warehouseId}`
**Authentication**: Bearer token required

**Integration**: Real-time inventory checks per warehouse/dispenser

**Data Retrieved**:
```javascript
{
  available_cup_size: ["XS", "S", "M", "L"],
  available_brew_type: ["Full Milk", "Milk+Water", "Hot Water"],
  available_sweetners: ["No Sugar", "Less Sugar", "Normal Sugar", "Extra Sugar"],
  available_spices: ["Ginger", "Cardamom", "Cinnamon"],
  available_tempratures: ["Hot", "Warm", "Cold"]
}
```

### 5. User Preference API

**Purpose**: Historical preference and order data

**Endpoint**: `GET {API_BASE_URL}/order/history/{token}`
**Authentication**: Bearer token required

**Integration**: User-specific preference retrieval

**Data Retrieved**:
```javascript
{
  preferences: {
    "Favorite Sip": ["Coffee", "Hot Chocolate"],
    "Preferred Temperature": ["Hot"],
    "Spice Preference": ["Ginger", "Cardamom"]
  },
  hasPreferences: true
}
```

**Purpose**: Historical preference and order data

**Integration**: User-specific preference retrieval

---

## Caching Strategy

### Token Authentication Cache

**Implementation**: In-memory Map
```javascript
Map<token, {
  user: userData,
  timestamp: Date
}>
```

**Configuration**:
- TTL: 3 minutes (180 seconds)
- Cleanup interval: 5 minutes
- Eviction: Automatic on expiry

**Benefits**:
- Reduced external API calls
- Improved response time
- Lower network latency
- Decreased authentication overhead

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

### Cache Monitoring

Both caches expose statistics via health check endpoint:
```javascript
{
  cache: {
    tokenCache: {
      size: 15,
      estimatedMemory: "9 KB",
      ttl: "3 minutes"
    },
    weatherCache: {
      size: 8,
      estimatedMemory: "8 KB",
      ttl: "15 minutes",
      rateLimitRemaining: 58
    }
  }
}
```

---

## API Flows

### 1. Health Check Flow

```
GET /api/v1/healthcheck
│
├─> No authentication required
│
├─> Check MongoDB connection status
│   ├─> readyState: 0=disconnected, 1=connected, 2=connecting, 3=disconnecting
│   └─> Return connected boolean
│
├─> Get process metrics
│   ├─> Uptime
│   ├─> Memory usage (heap)
│   └─> Environment
│
├─> Get cache statistics
│   ├─> Token cache stats
│   └─> Weather cache stats
│
└─> Return 200 (healthy) or 503 (unhealthy)
```

### 2. Chat Conversation Flow

#### Start Conversation
```
POST /api/v1/chat/start
│
├─> Authenticate user
│
├─> Validate: pincode, dispensor_id, warehouse_id
│
├─> Fetch context data
│   ├─> Weather (cached)
│   ├─> User preferences
│   └─> Inventory
│
├─> Generate initial question
│   └─> Context-aware AI question
│
├─> Create conversation record
│   ├─> status: "active"
│   ├─> conversationPhase: "mood_analysis"
│   └─> Store context
│
└─> Return conversation_id + initial question
```

#### Send Message
```
POST /api/v1/chat/message
│
├─> Authenticate user
│
├─> Validate conversation_id & message (max 500 chars)
│
├─> Fetch conversation
│   └─> Check status = "active"
│
├─> Append user message
│
├─> Generate AI response based on current phase
│   ├─> Include full conversation history
│   ├─> Include available inventory and weather context
│   └─> Phase-specific question generation with retry logic
│
├─> Progress conversation phases with safety limits:
│   ├─> Q3: mood_analysis → tea_preference
│   └─> Q5: Generate recipe → finalized phase
│
├─> Update conversation
│   ├─> Save messages
│   ├─> Increment questionCount
│   ├─> Update conversationPhase
│   ├─> Set moodAnalysis (when analyzed)
│   ├─> Set suggestedRecipe (when finalized)
│   └─> Set status: "completed" (when user confirms recipe)
│
└─> Return AI response + phase status + recipe (if finalized)
```

### 3. User Operations Flow

#### Get User Conversations
```
GET /api/v1/user/conversations/:user_id?page=1&limit=10&status=active
│
├─> Authenticate user
│
├─> Validate user_id & pagination
│
├─> Validate status filter (optional)
│   └─> active | completed | abandoned
│
├─> Query database with filters
│   ├─> userId
│   ├─> status (if provided)
│   └─> Apply pagination
│
└─> Return paginated conversations
```

---

## Error Handling

### Error Response Structure

```javascript
{
  statusCode: 422,
  data: null,
  message: "Validation failed",
  success: false,
  errors: [
    {
      field: "pincode",
      message: "Invalid Indian pincode format"
    }
  ]
}
```

### Error Categories

| Status Code | Category | Use Case |
|-------------|----------|----------|
| 400 | Bad Request | Invalid input format, missing required fields |
| 401 | Unauthorized | Missing or invalid authentication token |
| 404 | Not Found | Resource doesn't exist (recommendation, conversation) |
| 422 | Validation Error | Field-level validation failures |
| 500 | Server Error | Database errors, unexpected exceptions |
| 503 | Service Unavailable | External API failures, database disconnected |

### Controller-Level Error Handling

```javascript
try {
  // Business logic
} catch (error) {
  console.error('Error details:', {
    message: error.message,
    status: error.statusCode || 500,
    processingTime: Date.now() - requestStart,
    timestamp: new Date().toISOString()
  });

  if (error.statusCode < 500) {
    // Client errors
    return validationErrorResponse(res, errors, message);
  } else {
    // Server errors
    return serverErrorResponse(res, message);
  }
}
```

### Service-Level Error Handling

- Network timeouts with retry logic
- API rate limiting handling
- Database connection failures
- Data validation errors
- External service unavailability

---

## Security Considerations

### Authentication Security

1. **Token Validation**
   - Bearer token format enforcement
   - Token length validation
   - External API verification
   - Secure token caching

2. **User Data Protection**
   - User data from trusted external API
   - No password storage
   - Minimal PII exposure

### Input Validation

1. **Request Sanitization**
   - Trim all string inputs
   - Length restrictions
   - Format validation (pincode, ObjectId)
   - Type checking

2. **Injection Prevention**
   - MongoDB injection protection via Mongoose
   - Query parameterization
   - Input escaping

### API Security

1. **CORS Configuration**
   - Controlled origin access
   - Credential handling
   - Method restrictions

2. **Rate Limiting** (Future Enhancement)
   - Per-user rate limits
   - IP-based throttling
   - Endpoint-specific limits

### Data Security

1. **Environment Variables**
   - Sensitive data in .env
   - No hardcoded credentials
   - Secret rotation support

2. **Database Security**
   - MongoDB authentication
   - Encrypted connections
   - Access control

---

## Performance Optimization

### 1. Caching Strategy

**Token Cache**:
- Reduces authentication API calls by ~95% (3-minute TTL)
- 3-minute TTL balances security vs performance
- Automatic cleanup prevents memory bloat

**Weather Cache**:
- Reduces weather API calls by ~98% (15-minute TTL)
- 15-minute TTL appropriate for weather changes
- Cost optimization for external API usage
- Rate limiting (60 calls/min) prevents API overuse

### 2. Database Optimization

**Indexing**:
```javascript
Recommendations:
- userId (ascending)
- createdAt (descending)

Conversations:
- userId (ascending)
- status (ascending)
- createdAt (descending)
- Compound: userId + status
```

**Pagination**:
- Cursor-based pagination for large datasets
- Limit enforcement (max 100 items)
- Count caching for total items

### 3. API Response Optimization

**Parallel Processing**:
```javascript
// Fetch multiple data sources concurrently
const [weather, preferences, inventory] = await Promise.all([
  getWeather(pincode),
  getUserPreferences(userId, token),
  getInventory(dispensorId, warehouseId, token)
]);
```

**Response Compression**: Future consideration for large payloads

### 4. Code Optimization

- Async/await for non-blocking operations
- Early returns for validation failures
- Minimal data transformations
- Efficient error handling

### 5. Monitoring & Metrics

**Health Check Metrics**:
- Database connection status
- Memory usage
- Server uptime
- Cache statistics

**Request Logging**:
- Processing time per request
- Error tracking
- User activity patterns

---

## Deployment Considerations

### Environment Configuration

Required environment variables:
```bash
PORT=8000
MONGODB_URI=mongodb://...
OPENAI_API_KEY=sk-...
WEATHER_API_KEY=...
API_BASE_URL=http://...
NODE_ENV=production
CORS_ORIGIN=https://...
```

### Scaling Strategy

**Horizontal Scaling**:
- Stateless application design
- Session data in database
- Cache can be moved to Redis for multi-instance support

**Vertical Scaling**:
- Memory allocation for caches
- CPU allocation for AI processing
- Database connection pooling

### Monitoring & Logging

**Application Monitoring**:
- Health check endpoints
- Error tracking
- Performance metrics
- Cache hit/miss ratios

**Infrastructure Monitoring**:
- Server resource utilization
- Database performance
- Network latency
- API response times

---

## Future Enhancements

### Technical Improvements

1. **Redis Integration**
   - Distributed caching
   - Session management
   - Pub/Sub for real-time updates

2. **Rate Limiting**
   - Per-user limits
   - Endpoint-specific throttling
   - DDoS protection

3. **WebSocket Support**
   - Real-time chat updates
   - Live recommendation streaming
   - Push notifications

4. **Analytics Pipeline**
   - User behavior tracking
   - Recommendation effectiveness
   - Popular preferences
   - Conversion metrics

### Feature Enhancements

1. **Advanced Personalization**
   - Machine learning models
   - Collaborative filtering
   - Seasonal recommendations

2. **Multi-language Support**
   - Internationalization
   - Regional preferences
   - Localized recommendations

3. **Batch Operations**
   - Bulk recommendation generation
   - Scheduled recommendations
   - Pre-warming cache

---

## Conclusion

The Tea Recommendation API architecture is designed for scalability, performance, and maintainability. The layered approach with clear separation of concerns enables:

- **Easy maintenance**: Modular components
- **Scalability**: Stateless design with caching
- **Extensibility**: Service-oriented architecture
- **Reliability**: Comprehensive error handling
- **Performance**: Intelligent caching and optimization

This architecture supports both current requirements and future enhancements while maintaining code quality and system stability.
