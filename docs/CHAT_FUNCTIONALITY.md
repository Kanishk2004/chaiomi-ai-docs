# Chat Functionality Documentation

Complete guide to the conversational tea recommendation system for frontend developers.

## Table of Contents

1. [Overview](#overview)
2. [Conversation Phases](#conversation-phases)
3. [Phase Transitions](#phase-transitions)
4. [Mood Analysis System](#mood-analysis-system)
5. [Question Types](#question-types)
6. [Recipe Generation](#recipe-generation)
7. [Conversation Lifecycle](#conversation-lifecycle)
8. [API Integration](#api-integration)
9. [Error Scenarios](#error-scenarios)

---

## Overview

The Tea Recommendation Chat System uses a multi-phase conversational approach to understand user mood, preferences, and context, ultimately suggesting a personalized tea recipe.

### Key Features

- 🎭 **Mood-Aware**: Analyzes emotional state through adaptive questioning
- 🌤️ **Context-Sensitive**: Considers weather, time of day, and location
- 📦 **Inventory-Aware**: Only suggests achievable recipes
- 🔄 **Progressive**: Builds understanding through 4 distinct phases
- 🤖 **AI-Powered**: Uses OpenAI GPT-4.1-mini for natural conversation

### Technology

- **AI Model**: GPT-4.1-mini
- **Temperature**: 0.5 (mood analysis: 0.3, retries: 0.7)
- **Max Tokens**: 800 per response
- **Timeout**: 20 seconds for OpenAI, 30 seconds global
- **Retry Logic**: 3 attempts for recipe generation

---

## Conversation Phases

The conversation progresses through 2 sequential phases with automatic recipe generation.

### Phase 1: Mood Analysis

**Goal**: Understand user's emotional state, energy level, and what they're seeking

| Property           | Value                                                                          |
| ------------------ | ------------------------------------------------------------------------------ |
| **Phase Name**     | `mood_analysis`                                                                |
| **Question Range** | Q1 - Q4                                                                        |
| **Max Questions**  | 4                                                                              |
| **Question Types** | `mood_check`, `sub_mood`, `energy_level`, `seeking_state`                      |
| **Transitions To** | `finalized` (after Q4 OR when AI sets isComplete flag - recipe auto-generated) |

**What Happens**:

- **Q1**: User selects primary mood from 7 core emotions (happy, sad, disgusted, angry, fearful, bad, surprised)
- **Q2**: User selects specific sub-mood based on their Q1 answer (e.g., if "happy" → playful, content, proud, etc.)
- **Q3-Q4**: AI asks adaptive questions about energy level and seeking state
- Questions are contextual, considering weather, time of day, and user context
- System identifies: emotional tone, energy level, and what user seeks

**Example Questions**:

- Q1: "How are you feeling right now?" → Options: 😊 happy, 😢 sad, 😠 angry, etc.
- Q2: "You mentioned feeling happy. Can you describe it more specifically?" → Options: 💭 playful, 💭 content, 💭 proud, etc.
- Q3: "How would you describe your energy right now?" → AI-generated options
- Q4: "What would help you most right now?" → AI-generated options

**After Q4**: System automatically:

1. Analyzes mood from all responses
2. Generates personalized recipe based on mood, weather, time, and inventory
3. Transitions to finalized phase with recipe confirmation

### Phase 2: Finalized

**Goal**: Present recipe and get confirmation

| Property           | Value                                 |
| ------------------ | ------------------------------------- |
| **Phase Name**     | `finalized`                           |
| **Question Range** | Q5 (confirmation only)                |
| **Transitions To** | None (terminal phase)                 |
| **Status Changes** | `active` → `completed` or `abandoned` |

**What Happens**:

- Complete recipe presented with all details:
  - Name and mood alignment description
  - Chai strength, brew type, temperature
  - Spices and sweetener
- User options: "Yes, make my tea" / "Cancel"
- If "Yes": Conversation marked as `completed`
- If "Cancel": Conversation marked as `abandoned`

**Recipe Confirmation Options**:

- "Yes, make my tea"
- "Cancel"

---

## Phase Transitions

Understanding when and why phases transition is critical for frontend UI/UX.

### Transition Rules

```
START (POST /chat/start)
  ↓
mood_analysis (Q1-Q4)
  ↓ [After Q4 OR AI sets isComplete flag]
  ↓ [Automatic mood analysis & recipe generation]
finalized (Q5 - confirmation)
  ↓ [User confirms or cancels]
END (status: completed or abandoned)
```

### Question Limits

| Limit                 | Value       | Purpose                     |
| --------------------- | ----------- | --------------------------- |
| **Max Mood Analysis** | 4 questions | Prevent endless questioning |
| **Absolute Max**      | 4 questions | Emergency failsafe          |
| **Confirmation**      | 1 question  | Final yes/no for recipe     |

**What Happens at Limits**:

- Mood Analysis Q4: Force mood analysis and recipe generation
- Recipe generated automatically after mood analysis completes

---

## Mood Analysis System

After mood analysis phase completes, the system generates a mood snapshot.

### Mood Categories

**Emotional Tone**:

- `happy`, `sad`, `anxious`, `calm`, `frustrated`, `tired`, `confused`, `neutral`, `unknown`

**Energy Level**:

- `low`, `medium`, `high`, `unknown`

**Seeking** (What user wants):

- `comfort`, `calm`, `energy`, `focus`, `balance`, `novelty`, `unknown`

### Mood Analysis Object

```javascript
{
  emotionalTone: "tired",     // From conversation analysis
  energyLevel: "low",         // From conversation analysis
  seeking: "energy",          // From conversation analysis
  confidence: 8               // AI's confidence (1-10)
}
```

### How Mood Affects Recipe

The mood analysis directly influences:

1. **Tea Suggestion** (Q5): AI suggests tea aligned with mood
2. **Sensory Options** (Q6): Options match desired outcome
3. **Recipe Generation**: Spices, temperature, strength aligned with mood

**Example Mappings**:

- `seeking: "energy"` → Ginger, Cardamom, Hot temperature
- `seeking: "calm"` → Chamomile, less spices, Warm temperature
- `seeking: "comfort"` → Full milk brew, extra sweetness

---

## Question Types

Each question has a specific type that indicates its purpose.

### Question Types

| Type                  | Phase         | Purpose                      | Example                                            |
| --------------------- | ------------- | ---------------------------- | -------------------------------------------------- |
| `mood_check`          | mood_analysis | Primary emotional state (Q1) | "How are you feeling right now?"                   |
| `sub_mood`            | mood_analysis | Specific sub-emotion (Q2)    | "Can you describe it more specifically?"           |
| `energy_level`        | mood_analysis | Physical/mental energy (Q3)  | "How would you describe your energy?"              |
| `seeking_state`       | mood_analysis | Desired outcome (Q4)         | "What would help you most right now?"              |
| `recipe_confirmation` | finalized     | Recipe confirmation (Q5)     | "Perfect! I'm thinking [Recipe Name]. Sound good?" |

### Response Structure

Every AI question includes:

```javascript
{
  questionType: "mood_check",
  question: "How are you feeling right now?",
  options: ["😊 happy", "😢 sad", "😠 angry", "😨 fearful"],
  isComplete: false  // Set to true when phase completes
}
```

---

## Recipe Generation

How the system generates the final tea recipe.

### Recipe Generation Process

1. **Analyze Conversation**: Review all user responses and mood analysis
2. **Context Integration**: Include weather, time of day, user preferences
3. **Inventory Validation**: Only use available ingredients
4. **Generate Recipe**: AI creates tea recipe matching mood and context
5. **Retry Logic**: Up to 3 attempts if generation fails
6. **Fallback**: If all retries fail, use basic recipe with first 2 available spices

### Recipe Structure

```javascript
{
  name: "Energizing Ginger Chai",
  spices: [
    { spice1: "Ginger", ratio: 60 },
    { spice2: "Cardamom", ratio: 40 },
    { reasoning: "Ginger for energy, cardamom for warmth" }
  ],
  chaiStrength: "Medium",          // Mild, Medium, or Strong
  brewType: "Full Milk",            // From available_brew_type
  temperature: {
    value: "90°C",                  // From available_tempratures
    reasoning: "Hot for maximum energy boost"
  },
  sweetness: "Medium Sugar",        // No Sugar, Low Sugar, Medium Sugar, High Sugar
  sweeteners: [
    { sweetener1: "Sugar", ratio: 70 },
    { sweetener2: "Jaggery", ratio: 30 },
    { reasoning: "Balanced sweetness with jaggery depth" }
  ],
  logic: "Energy boost with warming spices to lift your spirits"
}
```

**Note**: Recipes are stored as an array in `suggestedRecipe` field (max 3 recipes). The latest recipe is the most recent.

### Inventory Constraints

The recipe **must** only use ingredients from:

- `availableInventory.available_cup_size`
- `availableInventory.available_brew_type`
- `availableInventory.available_sweetners`
- `availableInventory.available_spices`
- `availableInventory.available_tempratures`

### Retry Strategy

| Attempt  | Temperature | Timeout | Action                                 |
| -------- | ----------- | ------- | -------------------------------------- |
| 1        | 0.5         | 20s     | Initial generation                     |
| 2        | 0.6         | 20s     | Retry with slightly higher temperature |
| 3        | 0.7         | 20s     | Final retry with highest creativity    |
| Fallback | N/A         | N/A     | Use first 2 spices + default settings  |

---

## Conversation Lifecycle

Understanding the full lifecycle helps with state management.

### Conversation States

| State       | Description                 | Can Transition To        |
| ----------- | --------------------------- | ------------------------ |
| `active`    | Conversation in progress    | `completed`, `abandoned` |
| `completed` | User confirmed recipe       | None (terminal)          |
| `abandoned` | User cancelled or timed out | None (terminal)          |

### Lifecycle Events

**1. Creation** (POST /api/v1/chat/start)

- Fetch weather data (cached 15 minutes)
- Fetch inventory (live, no cache)
- Fetch user preferences (live, no cache)
- Generate first mood analysis question
- Create conversation document with status `active`

**2. Message Exchange** (POST /api/v1/chat/message)

- Validate conversation is `active`
- Append user message
- Increment `questionCount`
- Generate AI response based on current phase
- Update `conversationPhase` if transitioning
- Set `moodAnalysis` when mood is analyzed
- Set `suggestedRecipe` when recipe is generated
- Update `updatedAt` timestamp

**3. Completion** (User confirms recipe)

- User sends "Yes, make my tea"
- Conversation `status` → `completed`
- `conversationPhase` → `finalized`
- Recipe stored in `suggestedRecipe`

**4. Abandonment**

- **Manual**: User sends "Cancel"
- **Automatic**: 30 minutes of inactivity
  - Background job runs every 5 minutes
  - Checks `updatedAt < (now - 30 minutes)`
  - Updates `status` → `abandoned`

### Important Timestamps

| Field       | Updated When       | Purpose                             |
| ----------- | ------------------ | ----------------------------------- |
| `createdAt` | Conversation start | Track when conversation began       |
| `updatedAt` | Every message      | Track last activity for abandonment |

---

## API Integration

How to integrate the chat system into your frontend.

### 1. Start Conversation

```http
POST /api/v1/chat/start
Authorization: Bearer <token>
Content-Type: application/json

{
  "pincode": "110001",
  "dispensor_id": "DISP-001",
  "warehouse_id": "WH-001"
}
```

**Response**:

```json
{
	"statusCode": 200,
	"success": true,
	"message": "Conversation started successfully",
	"data": {
		"conversationId": "674a1b2c3d4e5f6789012345",
		"question": "Hey there! How are you feeling right now?",
		"options": ["Great!", "Okay", "Tired", "Stressed"],
		"questionType": "mood_check",
		"phase": "mood_analysis",
		"questionCount": 1
	}
}
```

### 2. Send User Response

```http
POST /api/v1/chat/message
Authorization: Bearer <token>
Content-Type: application/json

{
  "conversation_id": "674a1b2c3d4e5f6789012345",
  "message": "Tired"
}
```

**Response** (Next Question):

```json
{
	"statusCode": 200,
	"success": true,
	"message": "Message processed successfully",
	"data": {
		"conversationId": "674a1b2c3d4e5f6789012345",
		"question": "What's been keeping you busy lately?",
		"options": [
			"Work/Study",
			"Physical activity",
			"Social events",
			"Just the day-to-day"
		],
		"questionType": "energy_level",
		"phase": "mood_analysis",
		"questionCount": 2
	}
}
```

**Response** (Recipe Generated - Finalized):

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
			"brew_type": "Full Milk",
			"sweetener": "Normal Sugar",
			"spices": ["Ginger", "Cardamom"],
			"temperature": "Hot",
			"mood_alignment": "Energy boost with warming spices"
		},
		"options": ["Yes, make my tea", "Cancel"],
		"phase": "finalized",
		"questionCount": 7,
		"moodAnalysis": {
			"emotionalTone": "tired",
			"energyLevel": "low",
			"seeking": "energy",
			"confidence": 8
		}
	}
}
```

### 3. Confirm or Cancel Recipe

```http
POST /api/v1/chat/message
Authorization: Bearer <token>
Content-Type: application/json

{
  "conversation_id": "674a1b2c3d4e5f6789012345",
  "message": "Yes, make my tea"
}
```

**Response**:

```json
{
	"statusCode": 200,
	"success": true,
	"message": "Conversation completed successfully",
	"data": {
		"conversationId": "674a1b2c3d4e5f6789012345",
		"status": "completed",
		"finalRecipe": {
			/* recipe object */
		}
	}
}
```

### 4. Regenerate Recipe Variation (Optional)

**Use Case**: User wants a different recipe with same mood/context

**Endpoint**:

```http
POST /api/v1/chat/regenerate
Authorization: Bearer <token>
Content-Type: application/json

{
  "conversation_id": "674a1b2c3d4e5f6789012345"
}
```

**Response (Success)**:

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
				{ "reasoning": "Cardamom for aromatic warmth" }
			],
			"chaiStrength": "Medium",
			"brewType": "Full Milk",
			"temperature": { "value": "80°C", "reasoning": "Warm comfort" },
			"sweetness": "Medium Sugar",
			"sweeteners": [
				{ "sweetener1": "Sugar", "ratio": 100 },
				{ "sweetener2": "Jaggery", "ratio": 0 }
			],
			"logic": "A soothing cardamom-forward blend"
		},
		"attemptNumber": 2,
		"maxAttempts": 3,
		"remainingAttempts": 1
	}
}
```

**Response (Limit Reached)**:

```json
{
	"statusCode": 400,
	"success": false,
	"message": "Maximum recipe regeneration limit (3) reached"
}
```

**Constraints**:

- Only works on `completed` conversations
- Maximum 3 total recipes (1 original + 2 regenerations)
- AI generates variations using different spices, ratios, brew types
- Previous recipes passed to AI to ensure diversity

### 5. Get Conversation Details

```http
GET /api/v1/chat/:conversationId
Authorization: Bearer <token>
```

Use this to:

- Resume conversation after page reload
- Display conversation history
- Check current phase and question count
- Verify conversation is still active

---

## Error Scenarios

Common errors and how to handle them in the frontend.

### 1. Conversation Not Found (404)

**Causes**:

- Invalid conversation ID
- Conversation was auto-abandoned (>30 minutes inactive)
- Conversation was deleted

**Response**:

```json
{
	"statusCode": 404,
	"success": false,
	"message": "Conversation not found or has been abandoned"
}
```

**Frontend Action**:

- Check if message mentions "abandoned"
- Show "Your session has expired" message
- Offer "Start new conversation" button
- Clear stored conversation ID from localStorage

### 2. Invalid User Response (400)

**Causes**:

- User message doesn't match any provided option
- Message exceeds 500 characters

**Response**:

```json
{
	"statusCode": 400,
	"success": false,
	"message": "Invalid message: must match one of the provided options",
	"error": "User response 'yeah' does not match any option"
}
```

**Frontend Action**:

- **Prevent this**: Use buttons/chips for options, not text input
- If using autocomplete: strict validation before sending
- Show error message: "Please select one of the available options"

### 3. OpenAI Timeout (503)

**Causes**:

- OpenAI API took >20 seconds
- Network issues
- OpenAI service degradation

**Response**:

```json
{
	"statusCode": 503,
	"success": false,
	"message": "AI service timeout - please try again"
}
```

**Frontend Action**:

- Show "Request timed out" message
- Enable retry button
- Don't clear conversation state
- User can retry the same message

### 4. Rate Limit Exceeded (429)

**Causes**:

- Too many chat requests from IP (>20/minute)

**Response**:

```json
{
	"statusCode": 429,
	"success": false,
	"message": "Too many requests from this IP, please try again later"
}
```

**Headers**:

```http
Retry-After: 45
X-RateLimit-Reset: 1640000000
```

**Frontend Action**:

- Parse `Retry-After` header
- Show countdown: "Too many requests. Please wait 45 seconds."
- Disable send button during countdown
- Auto-enable after countdown

### 5. Missing/Invalid Inventory (400)

**Causes**:

- Inventory API returned empty/invalid data
- Dispenser/warehouse not found

**Response**:

```json
{
	"statusCode": 400,
	"success": false,
	"message": "Unable to fetch inventory for this location"
}
```

**Frontend Action**:

- Show "Dispenser unavailable" message
- Ask user to select different dispenser
- Don't allow conversation start without valid inventory

---

## Frontend Best Practices

### 1. Always Use Provided Options

❌ **Don't**:

```jsx
<input
	type="text"
	value={userInput}
	onChange={(e) => setUserInput(e.target.value)}
	placeholder="Type your answer..."
/>
```

✅ **Do**:

```jsx
{
	options.map((option) => (
		<button
			key={option}
			onClick={() => sendMessage(option)}
			className="option-button">
			{option}
		</button>
	));
}
```

### 2. Track Phase for UI Adaptation

```javascript
const getPhaseIcon = (phase) => {
	switch (phase) {
		case 'mood_analysis':
			return '🎭';
		case 'tea_preference':
			return '☕';
		case 'finalized':
			return '🎉';
		default:
			return '💬';
	}
};

const getPhaseLabel = (phase) => {
	switch (phase) {
		case 'mood_analysis':
			return 'Understanding your mood';
		case 'tea_preference':
			return 'Selecting your tea';
		case 'finalized':
			return 'Recipe ready';
		default:
			return 'Chat';
	}
};
```

### 3. Show Question Count Progress

```jsx
<div className="progress-bar">
	<span>Question {questionCount} of ~5</span>
	<progress value={questionCount} max="5" />
</div>
```

### 4. Handle Loading States

```javascript
// Expected response times
const EXPECTED_TIMES = {
	start: 2000 - 5000, // 2-5 seconds (fetches context)
	message: 3000 - 8000, // 3-8 seconds (AI processing)
	recipe: 5000 - 15000, // 5-15 seconds (recipe generation after Q4)
};

// Show appropriate loading messages
const getLoadingMessage = (phase, questionCount) => {
	if (questionCount === 4 && phase === 'mood_analysis') {
		return 'Analyzing your mood and creating your perfect tea recipe...';
	}
	if (phase === 'finalized') {
		return 'Preparing your recipe...';
	}
	return 'Thinking...';
};
```

### 5. Implement Inactivity Warning

```javascript
const INACTIVITY_WARNING = 25 * 60 * 1000; // 25 minutes
const INACTIVITY_TIMEOUT = 30 * 60 * 1000; // 30 minutes

useEffect(() => {
	const warningTimer = setTimeout(() => {
		showWarning('Your session will expire in 5 minutes due to inactivity.');
	}, INACTIVITY_WARNING);

	const timeoutTimer = setTimeout(() => {
		showError('Session expired. Starting a new conversation...');
		startNewConversation();
	}, INACTIVITY_TIMEOUT);

	return () => {
		clearTimeout(warningTimer);
		clearTimeout(timeoutTimer);
	};
}, [lastActivity]);
```

### 6. Display Recipe Beautifully

```jsx
const RecipeCard = ({ recipe, moodAnalysis }) => (
	<div className="recipe-card">
		<h2>{recipe.name}</h2>
		<p className="mood-note">{recipe.mood_alignment}</p>

		<div className="recipe-details">
			<div className="detail">
				<span className="label">Size:</span>
				<span className="value">{recipe.cup_size}</span>
			</div>
			<div className="detail">
				<span className="label">Brew:</span>
				<span className="value">{recipe.brew_type}</span>
			</div>
			<div className="detail">
				<span className="label">Temperature:</span>
				<span className="value">{recipe.temperature}</span>
			</div>
			<div className="detail">
				<span className="label">Sweetness:</span>
				<span className="value">{recipe.sweetener}</span>
			</div>
			<div className="detail">
				<span className="label">Spices:</span>
				<span className="value">{recipe.spices.join(', ')}</span>
			</div>
		</div>

		<div className="mood-badge">
			{getMoodEmoji(moodAnalysis.seeking)} {moodAnalysis.seeking}
		</div>
	</div>
);
```

---

## Summary for Frontend Developers

### Critical Points

✅ **Must Do**:

1. Use provided options as buttons/chips, never freeform text input
2. Handle 30-minute inactivity timeout with warnings
3. Show loading states during AI processing (3-8 seconds typical)
4. Display question count and phase progress
5. Validate response matches options before sending
6. Handle "conversation not found" gracefully (likely abandoned)
7. Store conversation ID locally for page reloads
8. Implement retry logic for timeout errors

❌ **Don't Do**:

1. Allow users to type arbitrary responses for option-based questions
2. Assume conversation is still active after 30 minutes
3. Skip showing loading indicators (users think it's broken)
4. Hard-code phase transitions (let backend control flow)
5. Cache conversation data indefinitely (check freshness)

### Testing Checklist

- [ ] Start conversation with valid pincode/dispenser/warehouse
- [ ] Answer all questions using only provided options
- [ ] Wait 30+ minutes to test auto-abandonment
- [ ] Navigate away and return to test conversation resumption
- [ ] Test rate limiting (make 21 requests in 60 seconds)
- [ ] Test timeout handling (slow network)
- [ ] Confirm recipe and verify completion
- [ ] Cancel recipe and verify abandonment
- [ ] Test with invalid option (should fail gracefully)

---

## Related Documentation

- [API Quick Start Guide](API_QUICKSTART.md) - Integration examples
- [Backend Behaviors](BACKEND_BEHAVIORS.md) - Rate limits, caching, timeouts
- [Admin Routes](ADMIN_ROUTES.md) - Admin operations
- [Architecture](ARCHITECTURE.md) - System design

---

## Need Help?

- **Swagger UI**: http://localhost:8000/api-docs - Test API endpoints
- **Health Check**: GET /api/v1/healthcheck - Verify system status
- **Error Messages**: Always descriptive - read them carefully
