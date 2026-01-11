# Agent Chatbot (Spring AI + Telegram + MCP)

Assistant that serves two fronts:
- Telegram bot (long polling) answering with Spring AI using your CV context.
- MCP server exposing tools and vector search over the same profile.

## Stack
- Java 21, Spring Boot 3.5
- Spring AI (OpenAI model)
- TelegramBots Spring Boot Starter
- MCP Server (Spring AI MCP)
- Vector store persisted in `store/store.json`

## Features
- REST /chat endpoint backed by Spring AI
- Telegram bot with username `ELBOUDADIemsiBot`
- MCP tools that retrieve CV context via vector search
- Auto-regeneration of vector store from `pdfs/cv.pdf` if missing

## Quickstart
```bash
# Main app (Telegram + REST)
./mvnw spring-boot:run

# MCP server
cd mcp-server
./mvnw spring-boot:run
```

## Configuration
Set env vars before running (PowerShell example):
```powershell
$env:OPENAI_API_KEY="sk-..."
$env:TELEGRAM_API_KEY="your-telegram-bot-token"
```

## Endpoints
- REST chat: http://localhost:8889/chat?query=Hello
- MCP: http://localhost:8989/mcp

## Project layout
```text
src/main/java/ma/elboudadi/
  EmsiBotApplication.java     # entrypoint
  agents/AIAgent.java         # Spring AI client
  telegram/TelegramBot.java   # Telegram long polling bot
  web/ChatController.java     # /chat endpoint
src/main/resources/store/store.json  # CV data vector store

mcp-server/
  src/main/java/ma/elboudadi/mcpserver/
    McpServerApplication.java
    rag/DocumentIndexor.java  # loads pdf->vector if store missing
    tools/McpTools.java       # MCP tools
  src/main/resources/store/store.json
```

## Data note
`store/store.json` contains the updated CV for **LINA EL BOUDADI**. If you delete it, `DocumentIndexor` will rebuild it from `pdfs/cv.pdf`.

## Development notes
- Packages/groupIds use `ma.elboudadi`.
- `target/` holds compiled `.class` files; edit sources under `src/`.
- Use `./mvnw test` to run tests.

## License
Projet académique sous la supervision du **Prof. Mohamed YOUSSFI**.
