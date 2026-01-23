# Tea Recommendation API

AI-powered conversational tea recommendation system that provides personalized beverage suggestions through a multi-phase chat interface, considering user mood, preferences, real-time weather, and ingredient availability.

## Overview

This backend API powers an intelligent tea recommendation system that guides users through a natural conversation to understand their emotional state, preferences, and context, ultimately suggesting the perfect tea recipe. The system uses OpenAI's GPT-4.1-mini to conduct adaptive conversations that progress through mood analysis, preference gathering, and recipe finalization.

## Key Features

- **🤖 AI-Powered Conversations**: Multi-phase chat using OpenAI GPT-4.1-mini for natural dialogue
- **🎭 Mood-Aware Recommendations**: Analyzes emotional tone, energy level, and user needs
- **🌤️ Weather Integration**: Adapts suggestions based on real-time weather conditions
- **📦 Inventory Validation**: Only suggests recipes with currently available ingredients
- **� Recipe Regeneration**: Generate up to 3 recipe variations with same mood/context
- **�👤 User Preference Learning**: Integrates user's order history and preferences
- **⚡ Smart Caching**: Token (3min) and weather (15min) data caching for performance
- **📊 Admin Dashboard**: Comprehensive conversation management, analytics, and monitoring
- **🔒 Audit Logging**: All admin actions tracked with IP and user agent information
- **🛡️ Rate Limiting**: Built-in protection against API abuse
- **🔄 Auto-Cleanup**: Background jobs to manage abandoned conversations

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js v5.1.0
- **Database**: MongoDB with Mongoose v9.0.0
- **AI**: OpenAI API (GPT-4.1-mini)
- **Documentation**: Swagger UI Express

## Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **MongoDB** v5.0 or higher (running locally or MongoDB Atlas)
- **OpenAI API Key** (GPT-4.1-mini access)
- **OpenWeather API Key** (free tier)
- **External APIs**: Access to inventory and user preference endpoints

### Installation

```bash
# Clone the repository
git clone https://github.com/Kanishk2004/tea-reco-backend.git

# Navigate to project directory
cd tea-reco-backend

# Install dependencies
npm install

# Configure environment variables (see Configuration section)
# Create .env file in root directory

# Start development server
npm run dev
```

The server will start on `http://localhost:8000` (or the port specified in `.env`).

### Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=8000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/tea-recommendation
# OR use MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/tea-recommendation

# AI Service
OPENAI_API_KEY=sk-your-openai-api-key-here

# Weather Service
WEATHER_API_KEY=your-openweather-api-key-here

# External APIs
API_BASE_URL=http://167.86.84.222:8050

# Security
CORS_ORIGIN=*
# Production: Set to specific frontend URL
# CORS_ORIGIN=https://your-frontend-domain.com

# Admin Access
ADMIN_API_KEY=tea-admin-2025-secure-key
# ⚠️ IMPORTANT: Change this in production and keep it secret!
```

#### ⚠️ Security Notes

- **Never commit `.env` file to version control**
- **Change `ADMIN_API_KEY`** to a strong, unique value in production
- **Restrict `CORS_ORIGIN`** to your actual frontend domain in production
- **Keep `OPENAI_API_KEY`** confidential and rotate periodically

## Documentation

### 📚 Complete Documentation

- **[API Quick Start Guide](docs/API_QUICKSTART.md)** - Get started with common integration patterns
- **[Backend Behaviors](docs/BACKEND_BEHAVIORS.md)** - Rate limits, caching, timeouts, and system behaviors
- **[Chat Functionality](docs/CHAT_FUNCTIONALITY.md)** - Detailed conversation flow and phase transitions
- **[Admin Routes](docs/ADMIN_ROUTES.md)** - Admin endpoints and operations
- **[Architecture](docs/ARCHITECTURE.md)** - System architecture and technical details
PI Endpoints Summary

#### System Health
- `GET /api/v1/healthcheck` - Check API health, database status, and cache statistics

#### Chat Endpoints (Require Bearer Token)
- `POST /api/v1/chat/start` - Start a new conversation with context (pincode, dispenser, warehouse)
- `POST /api/v1/chat/message` - Send user message in active conversation
- `POST /api/v1/chat/regenerate` - Regenerate recipe variation for completed conversation (max 3)
- `GET /api/v1/chat/:conversationId` - Retrieve conversation details and history
- `DELETE /api/v1/chat/:conversationId` - Delete specific conversation

#### User Operations (Require Bearer Token)
- `GET /api/v1/user/conversations/:user_id` - List user's conversations with pagination and filters
- `DELETE /api/v1/user/conversations/:user_id` - Delete all conversations for a user

#### Admin Operations (Require Admin API Key)
- `GET /api/v1/admin/conversations` - List all conversations with advanced filters
- `GET /api/v1/admin/conversations/export` - Export conversations to JSON
- `GET /api/v1/admin/conversations/:id` - Get any conversation by ID
- `DELETE /api/v1/admin/conversations/:id` - Delete specific conversation
- `DELETE /api/v1/admin/conversations/bulk-delete` - Bulk delete with preview mode
- `GET /api/v1/admin/analytics` - Get conversation analytics and statistics
- `GET /api/v1/admin/logs` - View admin action audit logs

> 📖 **See [API_QUICKSTART.md](docs/API_QUICKSTART.md) for detailed usage examples and integration patterns.**lete all user conversations

#### Admin Operations (Requires Admin API Key)

- `GET /api/v1/admin/conversations` - List all conversations with filters
- `GET /api/v1/admin/conversations/export` - Export conversations as JSON
- `DELETE /api/v1/admin/conversations/bulk-delete` - Bulk delete with preview mode
- `GET /api/v1/admin/conversations/:id` - Get any conversation by ID
- `DELETE /api/v1/admin/conversations/:id` - Delete specific conversation
- `GET /api/v1/admin/analytics` - Get conversation analytics and statistics
- `GET /api/v1/admin/logs` - View admin action audit logs

> 📖 **See [API_QUICKSTART.md](docs/API_QUICKSTART.md) for detailed usage examples and integration patterns.**

### Authentication

#### User Authentication (Bearer Token)

All chat and user endpoints require Bearer token authentication:

```http
Authorization: Bearer <user-token>
```

- Tokens are validated against the external API (`API_BASE_URL`)
- Token validation results are cached for **3 minutes** for performance
- User ID and information are automatically extracted from the token
- Tokens must be at least 10 characters long

#### Admin Authentication (API Key)

All admin endpoints require API key header authentication:

```http
x-admin-api-key: <admin-api-key>
```

- **Default**: `tea-admin-2025-secure-key`
- **Production**: Set via `ADMIN_API_KEY` environment variable
- ⚠️ **Keep this key confidential** - it provides full admin access

## How It Works
Conversation Flow

The system guides users through a structured multi-phase conversation:

1. **Initialization** (`POST /api/v1/chat/start`)
   - User provides location (pincode), dispenser ID, and warehouse ID
   - System fetches weather data, inventory, and user preferences
   - First mood analysis question is generated

2. **Phase 1: Mood Analysis** (Questions 1-4)
   - AI asks adaptive questions to understand emotional state and energy level
   - Questions adapt based on user's previous responses
   - System identifies: emotional tone, energy level, and what user is seeking
   - After 4 questions, mood analysis is complete

3. **Phase 2: Recipe Generation** (Automatic)
   - AI automatically generates personalized tea recipe based on mood analysis
   - Recipe uses only available inventory ingredients
   - Considers weather, time of day, and user preferences
   - Recipe includes spices, brew type, temperature, and sweetness

4. **Phase 3: Finalization** (Question 5)
   - Presents complete recipe with all details
   - User confirms ("Yes, make my chai") or cancels
   - Conversation marked as `completed` or `abandoned`

5. **Post-Completion: Recipe Regeneration** (Optional)
   - Users can regenerate recipes for completed conversations
   - Up to 3 total recipes (1 original + 2 regenerations)
   - AI generates variations using different spices, ratios, or brew types
   - Previous recipes passed to AI to ensure diversity

### Important Behaviors

- **User responses must match provided options** (case-insensitive)
- **Max 500 characters** per message
- **Conversations auto-abandon** after 30 minutes of inactivity
- **Background job** checks and updates conversation status every 5 minutes
- See [BACKEND_BEHAVIORS.md](docs/BACKEND_BEHAVIORS.md) for complete system behavior details

## Project Structure

```
tea-reco-backend/
├── src/
│   ├── app.js                       # Express app setup
│   ├── server.js                    # Server entry point
│   ├── config/
│   │   ├── db.js                   # MongoDB connection with pooling
│   │   ├── env.js                  # Environment variables
│   │   └── swagger.js              # Swagger configuration
│   ├── controllers/
│   │   ├── admin.controller.js     # Admin operations
│   │   ├── chat.controller.js      # Chat endpoints
│   │   ├── healthCheck.controller.js
│   │   └── user.controller.js      # User operations
│   ├── middlewares/
│   │   ├── adminAuth.js            # Admin API key authentication
│   │   ├── rateLimiter.js          # Rate limiting
│   │   ├── requestValidator.js     # Bearer token validation & caching
│   │   └── timeout.js              # Request timeout handler
│   ├── models/
│   │   ├── AdminLog.js             # Admin action logs schema
│   │   └── Conversations.js        # Chat conversations schema
│   ├── processors/
│   │   └── chat.processor.js       # Chat conversation logic
│   ├── routes/
│   │   ├── index.js                # Route aggregator
│   │   ├── admin.routes.js         # Admin routes
│   │   ├── chat.routes.js          # Chat routes
│   │   ├── healthCheck.routes.js   # Health check routes
│   │   └── user.routes.js          # User routes
│   ├── services/
│   │   ├── chat.service.js         # OpenAI integration
│   │   ├── currentTime.service.js  # Time utilities
│   │   ├── db.service.js           # Database operations
│   │   ├── inventory.service.js    # Inventory API
│   │   ├── userPreference.service.js # User preferences API
│   │   └── weather.service.js      # Weather API with caching
│   └── utils/
│       ├── apiResponse.js          # Standardized responses
│       ├── conversationConstants.js # Conversation limits
│       ├── inventoryValidation.js  # Inventory validation
│       └── moodMappings.js         # Mood categories
├── docs/
│   ├── swagger/
│   │   └── api.yaml                # OpenAPI specification
│   ├── API_QUICKSTART.md           # Quick start guide for frontend developers
│   ├── BACKEND_BEHAVIORS.md        # Rate limits, caching, timeouts
│   ├── CHAT_FUNCTIONALITY.md       # Conversation flow details
│   ├── ADMIN_ROUTES.md             # Admin endpoints documentation
│   └── ARCHITECTURE.md             # System architecture
├── test/
│   └── test-inventory.js           # Inventory service tests
├── public/
├── Assets/
├── .env                             # Environment variables (not in git)
├── .gitignore
├── Dockerfile
├── package.json
└── README.md
```

## Response Format

All API responses follow a standardized structure:

**Success Response:**
```json
{
  "statusCode": 200,
  "success": true,
  "message": "Success message",
  "data": { ... }
}
```

**Error Response:**
```json
{
  "statusCode": 400,
  "success": false,
  "message": "Error message",
  "error": "Detailed error information"
}
```

### HTTP Status Codes

| Code | Description |
|------|-------------|
| `200` | Success |
| `400` | Bad Request (invalid input) |
| `401` | Unauthorized (missing/invalid auth) |
| `404` | Not Found |
| `422` | Validation Error |
| `429` | Too Many Requests (rate limit exceeded) |
| `500` | Internal Server Error |
| `503` | Service Unavailable |

> 📖 See Swagger documentation for detailed response schemas for each endpoint.

## Development

### Run Development Server

```bash
npm run dev
```

Server starts with:
- Hot reload enabled
- Detailed console logging
- CORS enabled for all origins (development only)
- MongoDB connection pooling
- Background jobs for conversation cleanup

### Production Deployment

```bash
npm start
```

**Production Checklist:**
- ✅ Set `NODE_ENV=production`
- ✅ Use strong `ADMIN_API_KEY`
- ✅ Restrict `CORS_ORIGIN` to frontend domain
- ✅ Use MongoDB Atlas or production-ready MongoDB
- ✅ Enable HTTPS (via reverse proxy)
- ✅ Monitor health check endpoint
- ✅ Set up log aggregation

### Environment Variables Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `PORT` | No | `8000` | Server port |
| `NODE_ENV` | No | `development` | Environment mode |
| `MONGODB_URI` | **Yes** | - | MongoDB connection string |
| `OPENAI_API_KEY` | **Yes** | - | OpenAI API key (GPT-4.1-mini) |
| `WEATHER_API_KEY` | **Yes** | - | OpenWeather API key |
| `API_BASE_URL` | **Yes** | - | External API base URL for inventory/preferences |
| `CORS_ORIGIN` | No | `*` | Allowed CORS origins |
| `ADMIN_API_KEY` | No | `tea-admin-2025-secure-key` | Admin authentication key |

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Author

Kanishk Chandna
