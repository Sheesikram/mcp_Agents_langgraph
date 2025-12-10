# LangGraph MCP Chatbot

A Streamlit-based chatbot using LangGraph with MCP (Model Context Protocol) integration.

## Setup Instructions

### 1. Install Dependencies

```bash
pip install -r req.txt
```

### 2. Set Up Environment Variables

Create a `.env` file in the project root with your OpenAI API key:

```
OPENAI_API_KEY=your_api_key_here
```

### 3. Configure MCP Servers (Optional)

The `langraph.py` file includes MCP server configurations. You may need to update the path for the "arith" server:

- **arith server**: Currently points to `/Users/nitish/Desktop/mcp-math-server/main.py` - update this path if you have a local MCP math server
- **expense server**: Uses a remote HTTP endpoint (should work as-is)

If you don't have the MCP servers, the code will handle the error gracefully and continue without them.

### 4. Run the Application

```bash
streamlit run frontend.py
```

The app will open in your browser at `http://localhost:8501`

## Features

- Chat interface with conversation history
- Multiple conversation threads
- Integration with MCP tools
- Stock price lookup tool
- DuckDuckGo search tool
- Async streaming responses

## Notes

- The app uses SQLite (`chatbot.db`) to store conversation checkpoints
- Make sure you have an OpenAI API key set in your `.env` file
- The MCP servers are optional - the app will work without them

