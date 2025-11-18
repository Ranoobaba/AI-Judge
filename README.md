# AI Judge Application

A full-stack web application for automatically evaluating submission answers using AI judges powered by multiple LLM providers (OpenAI, Anthropic, Google Gemini).

## Features

- **Data Ingestion**: Upload JSON files containing submissions with questions and answers
- **AI Judge Management**: Create, edit, and manage AI judges with custom system prompts/rubrics
- **Judge Assignment**: Assign multiple judges to specific questions within queues
- **Automated Evaluation**: Run evaluations across all submissions in a queue with progress tracking
- **Results Dashboard**: View evaluation results with filters, statistics, and visualizations
- **Multi-Provider Support**: Choose from OpenAI, Anthropic (Claude), or Google Gemini

## Tech Stack

### Backend
- **FastAPI**: Modern async Python web framework
- **SQLAlchemy**: ORM for database operations
- **PostgreSQL**: Database (via Supabase)
- **LLM Providers**: OpenAI, Anthropic, Google Gemini

### Frontend
- **React 18**: UI library
- **TypeScript**: Type safety
- **Vite**: Build tool
- **Tailwind CSS**: Styling
- **React Router**: Navigation
- **Recharts**: Data visualization

## Prerequisites

- Python 3.9+
- Node.js 18+
- PostgreSQL database (Supabase recommended)
- API keys for at least one LLM provider (OpenAI, Anthropic, or Gemini)

## Setup Instructions

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the `backend` directory:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/ai_judge
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-supabase-anon-key
SUPABASE_SERVICE_KEY=your-supabase-service-key

OPENAI_API_KEY=your-openai-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key
GEMINI_API_KEY=your-gemini-api-key

API_HOST=0.0.0.0
API_PORT=8000
CORS_ORIGINS=http://localhost:5173
```

5. Initialize the database:
The database tables will be created automatically on startup. Make sure your PostgreSQL database exists and the `DATABASE_URL` is correct.

6. Start the backend server:
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`. API documentation is available at `http://localhost:8000/docs`.

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the `frontend` directory:
```env
VITE_API_URL=http://localhost:8000
```

4. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`.

## Usage

### 1. Upload Submissions

- Navigate to the Submissions page
- Click "Upload JSON" and select a JSON file matching the expected format
- The file will be parsed and submissions stored in the database

Example format (`sample_input.json`):
```json
[
  {
    "id": "sub_1",
    "queueId": "queue_1",
    "labelingTaskId": "task_1",
    "createdAt": 1690000000000,
    "questions": [
      {
        "rev": 1,
        "data": {
          "id": "q_template_1",
          "questionType": "single_choice_with_reasoning",
          "questionText": "Is the sky blue?"
        }
      }
    ],
    "answers": {
      "q_template_1": {
        "choice": "yes",
        "reasoning": "Observed on a clear day."
      }
    }
  }
]
```

### 2. Create AI Judges

- Navigate to the Judges page
- Click "Create Judge"
- Fill in:
  - **Name**: A descriptive name for the judge
  - **Provider**: Choose OpenAI, Anthropic, or Gemini
  - **Model**: Select the specific model (e.g., gpt-4, claude-3-opus-20240229)
  - **System Prompt / Rubric**: Define the evaluation criteria
  - **Active**: Toggle to enable/disable the judge

### 3. Assign Judges to Questions

- Navigate to the Assignments page
- Select a queue from the dropdown
- Click the checkmarks to assign judges to specific questions
- Each question can have multiple judges assigned

### 4. Run Evaluations

- Navigate to the Run Evaluations page
- Select a queue
- Click "Run AI Judges"
- The system will process all submissions in the queue with assigned judges
- View the progress and summary once complete

### 5. View Results

- Navigate to the Results page
- Use filters to narrow down evaluations:
  - **Judge**: Multi-select judges
  - **Question**: Multi-select questions
  - **Verdict**: Filter by pass/fail/inconclusive
- View statistics and charts at the top
- Browse detailed evaluation results in the table below

## API Endpoints

### Submissions
- `GET /api/submissions` - List all submissions (optional `queue_id` filter)
- `GET /api/submissions/{id}` - Get a specific submission
- `GET /api/submissions/queues/list` - List all unique queue IDs
- `POST /api/upload` - Upload JSON file with submissions

### Judges
- `GET /api/judges` - List all judges (optional `active_only` filter)
- `GET /api/judges/{id}` - Get a specific judge
- `POST /api/judges` - Create a new judge
- `PUT /api/judges/{id}` - Update a judge
- `DELETE /api/judges/{id}` - Delete a judge

### Assignments
- `GET /api/assignments` - List assignments (optional filters)
- `POST /api/assignments` - Create an assignment
- `POST /api/assignments/batch` - Create multiple assignments
- `DELETE /api/assignments/{id}` - Delete an assignment

### Evaluations
- `GET /api/evaluations` - List evaluations (with filters)
- `GET /api/evaluations/stats` - Get pass rate statistics
- `POST /api/evaluations/run` - Run evaluations for a queue

See `http://localhost:8000/docs` for interactive API documentation.

## Project Structure

```
besimple-ai-takehome/
├── backend/
│   ├── app/
│   │   ├── models/          # SQLAlchemy database models
│   │   ├── routers/         # FastAPI route handlers
│   │   ├── services/        # Business logic (LLM providers, evaluation service)
│   │   ├── schemas/         # Pydantic request/response models
│   │   ├── config.py        # Configuration management
│   │   ├── database.py      # Database setup
│   │   └── main.py          # FastAPI application entry
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/      # React components
│   │   │   ├── ui/         # Reusable UI components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API client
│   │   ├── types/           # TypeScript types
│   │   └── ...
│   ├── package.json
│   └── vite.config.ts
├── sample_input.json        # Example submission file
└── README.md
```

## Error Handling

The application includes comprehensive error handling:

- **LLM API Errors**: Automatic retry with exponential backoff (up to 3 attempts)
- **Timeout Handling**: Configurable timeout for LLM calls (default 60 seconds)
- **Graceful Degradation**: Failed evaluations marked as "inconclusive" with error details
- **User Feedback**: Clear error messages displayed in the UI
- **Database Transactions**: Proper rollback on errors

## Configuration

### LLM Provider Models

**OpenAI:**
- gpt-4-turbo-preview
- gpt-4
- gpt-3.5-turbo
- gpt-4o
- gpt-4o-mini

**Anthropic:**
- claude-3-5-sonnet-20241022
- claude-3-opus-20240229
- claude-3-sonnet-20240229
- claude-3-haiku-20240307

**Gemini:**
- gemini-1.5-pro
- gemini-1.5-flash
- gemini-pro

## Development

### Running Tests

Backend tests can be run with pytest (if test files are added):
```bash
cd backend
pytest
```

### Building for Production

Frontend:
```bash
cd frontend
npm run build
```

The built files will be in `frontend/dist/`.

Backend:
The FastAPI application can be served with any ASGI server (uvicorn, gunicorn, etc.) in production.

## Troubleshooting

### Database Connection Issues
- Verify your `DATABASE_URL` is correct
- Ensure PostgreSQL is running and accessible
- Check Supabase project settings if using Supabase

### LLM API Errors
- Verify API keys are set correctly in `.env`
- Check API key permissions and quotas
- Review error messages in the evaluation results

### CORS Issues
- Ensure `CORS_ORIGINS` in backend `.env` includes your frontend URL
- Default: `http://localhost:5173`

## Time Spent

Approximately X hours were spent on this project, including:
- Architecture design and setup
- Backend implementation (FastAPI, database, LLM integration)
- Frontend implementation (React, TypeScript, UI components)
- Error handling and testing
- Documentation

## Trade-offs and Decisions

1. **PostgreSQL over SQLite**: Chosen for production-readiness and concurrent access support, which is important for handling multiple evaluation runs simultaneously.

2. **Direct LLM calls over RAG**: Initial implementation uses direct LLM API calls as specified. RAG could be added as a future enhancement for more context-aware evaluations.

3. **Sync evaluation runs**: Evaluations run sequentially to avoid overwhelming LLM APIs with concurrent requests and to respect rate limits. Could be parallelized with proper rate limiting in the future.

4. **Simple verdict parsing**: Uses regex-based parsing of LLM responses. More sophisticated parsing could be implemented using structured outputs (when available) or function calling.

5. **Frontend-first UI**: Prioritized a professional, usable UI over extensive backend optimizations. The UI provides clear feedback and handles edge cases gracefully.

## License

This project is a take-home assignment for Besimple AI.
