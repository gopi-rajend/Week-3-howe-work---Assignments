# User Story to Tests

A full-stack application that automatically converts user stories into comprehensive test cases using AI (Groq LLM). Generate test cases, fetch JIRA stories, and create test data all in one place.

## Features

✨ **AI-Powered Test Generation**: Automatically generates test cases from user story details using Groq LLM
- Positive, Negative, Edge, and Authorization test cases
- Detailed test steps and expected results
- Token usage tracking for monitoring API consumption

🔗 **JIRA Integration**: Fetch user stories directly from JIRA
- Parse story titles, descriptions, and acceptance criteria
- Automatically populate form with JIRA story data

📊 **Test Data Generation**: Generate realistic test data based on user story requirements
- Dynamic schema field detection
- Multiple test data records for comprehensive testing

## Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **CSS** - Styling

### Backend
- **Express.js** - REST API framework
- **TypeScript** - Type safety
- **Zod** - Request/response validation
- **Groq API** - LLM integration for test generation
- **CORS** - Cross-origin resource sharing

## Prerequisites

- **Node.js** 18+ and npm 9+
- **Groq API Key** - Get one from [console.groq.com](https://console.groq.com)
- Optional: **JIRA Account** - For JIRA integration features

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd user-story-to-tests
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```
   This installs dependencies for both frontend and backend (monorepo workspace setup)

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your Groq API key:
   ```env
   PORT=8090
   CORS_ORIGIN=http://localhost:5173
   groq_API_BASE=https://api.groq.com/openai/v1
   groq_API_KEY=your_groq_api_key_here
   groq_MODEL=openai/gpt-oss-120b
   ```

## Running the Application

### Development Mode
Run both frontend and backend concurrently:
```bash
npm run dev
```

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8090

### Build for Production
```bash
npm run build
```

Backend: `npm run build --workspace=backend`
Frontend: `npm run build --workspace=frontend`

### Start Production Server
```bash
npm start --workspace=backend
```

### Type Checking
```bash
npm run typecheck
```

## Project Structure

```
.
├── backend/                    # Express API server
│   ├── src/
│   │   ├── server.ts          # Express app setup
│   │   ├── prompt.ts          # LLM prompt templates
│   │   ├── schemas.ts         # Zod validation schemas
│   │   ├── llm/
│   │   │   └── groqClient.ts  # Groq API client
│   │   └── routes/
│   │       ├── generate.ts    # Test case generation endpoint
│   │       ├── jira.ts        # JIRA integration endpoint
│   │       └── testdata.ts    # Test data generation endpoint
│   ├── package.json
│   └── tsconfig.json
├── frontend/                   # React + Vite app
│   ├── src/
│   │   ├── App.tsx            # Main component
│   │   ├── api.ts             # API client
│   │   ├── types.ts           # TypeScript types
│   │   ├── GenerateTestdata.tsx
│   │   └── main.tsx
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
├── package.json               # Monorepo workspace config
├── .env.example              # Environment template
└── README.md
```

## API Endpoints

### Health Check
```
GET /api/health
```
Returns server status and timestamp.

### Generate Test Cases
```
POST /api/generate-tests
```
**Request Body:**
```json
{
  "storyTitle": "User login functionality",
  "description": "Users should be able to login with email and password",
  "acceptanceCriteria": "Login successful with valid credentials",
  "additionalInfo": "Optional additional context",
  "categories": ["Positive", "Negative", "Edge"]
}
```

**Response:**
```json
{
  "cases": [
    {
      "id": "TC-001",
      "title": "Login with valid credentials",
      "steps": ["Navigate to login page", "Enter email", "Enter password", "Click login"],
      "testData": "email: user@example.com, password: Test123!",
      "expectedResult": "User logged in successfully",
      "category": "Positive"
    }
  ],
  "model": "openai/gpt-oss-120b",
  "promptTokens": 125,
  "completionTokens": 87
}
```

### Fetch JIRA Story
```
POST /api/jira
```
**Request Body:**
```json
{
  "issueId": "PROJ-123"
}
```

### Generate Test Data
```
POST /api/generate-testdata
```
**Request Body:**
```json
{
  "storyTitle": "User registration",
  "description": "User registration with first name and last name",
  "testCases": [...]
}
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Backend server port | `8090` |
| `CORS_ORIGIN` | Allowed CORS origin | `http://localhost:5173` |
| `groq_API_BASE` | Groq API base URL | `https://api.groq.com/openai/v1` |
| `groq_API_KEY` | Your Groq API key | Required |
| `groq_MODEL` | LLM model to use | `openai/gpt-oss-120b` |

## Development Workflow

1. **Frontend Development**: Changes in `frontend/src/` auto-reload via Vite
2. **Backend Development**: Use `tsx watch` for file watching
3. **Type Safety**: Run `npm run typecheck` before committing
4. **API Testing**: Use tools like Postman, VS Code REST Client, or cURL

## How It Works

1. **User Input**: Enter or import a user story with title, description, and acceptance criteria
2. **LLM Processing**: The backend sends the story to Groq LLM with a system prompt designed for QA engineers
3. **Test Generation**: LLM generates comprehensive test cases in JSON format
4. **Validation**: Response is validated against schema to ensure consistency
5. **Display**: Frontend displays organized test cases with filtering and expansion options

## Features in Detail

### Test Case Categories
- **Positive**: Happy path tests with valid inputs
- **Negative**: Tests with invalid/unexpected inputs
- **Edge**: Boundary and edge case scenarios
- **Authorization**: Security and permission tests
- **Non-Functional**: Performance, load, reliability tests

### Test Data Generation
Intelligently detects required fields from user story content:
- First name, last name, email
- Phone number, address
- Dates, amounts, IDs
- Custom fields based on story keywords

## Future Enhancements

- [ ] Export test cases to TestRail, Jira Xray
- [ ] Batch processing for multiple stories
- [ ] Custom LLM model selection
- [ ] Test case templates and libraries
- [ ] Analytics dashboard
- [ ] Automated test script generation

## Troubleshooting

### "Groq API Key not set"
- Ensure `.env` file exists in project root
- Verify `groq_API_KEY` is correctly set
- Check that environment variables are loaded

### CORS errors
- Verify `CORS_ORIGIN` matches your frontend URL
- Ensure backend is running on correct port

### API timeouts
- Check your internet connection
- Verify Groq API is accessible
- Check token limits on your Groq account

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit pull requests.

---

## Contact & Support

For issues or questions, please open an issue on the repository.
