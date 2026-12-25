# Second Memory

Second Memory is an idea for a link-saving and knowledge-management platform. Its goal is to help users collect links from different websites, organize them, and return to useful resources at the right time.

> **Project status:** Early concept / repository scaffold. The current repository contains placeholder files in the frontend and backend directories; the product features below describe the planned direction, not completed functionality.

## Planned Features
- Save links from different websites and platforms.
- Organize saved links with custom categories.
- Set reminders to revisit saved links.
- Share links with other users.
- Summarize supported link content with AI.
- Ask questions about saved resources.
- Explore browser-extension capture as a future workflow.

## Product Concept
```mermaid
flowchart TD
 A[Save a link] --> B[Organize and categorize]
 B --> C[Set a reminder]
 B --> D[Share with others]
 B --> E[AI summary]
 E --> F[Ask questions about saved content]
```

## Current Repository Structure
```text
second-memory/
├── frontend/
│   └── test.txt
├── backend/
│   └── test.txt
└── README.md
```

The frontend and backend directories are currently placeholders. No working application, API, database schema, authentication flow, or AI integration is included yet.

## Roadmap
1. Define MVP scope and user stories.
2. Design the database schema for users, links, categories, reminders, and sharing.
3. Build the backend API and authentication.
4. Build the responsive web interface.
5. Add link metadata extraction and reminder scheduling.
6. Evaluate AI summarization and question-answering integrations.
7. Explore a browser extension after the core web workflow is stable.
