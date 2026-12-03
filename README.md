# Red Roots 🌙 <sub><sup>— DEMO</sup></sub>

A full-stack interactive storytelling platform where every choice shapes the story and leads to a different path.

## ✨ Overview

The platform allows developers to create and publish interactive stories using a node-based structure.

Instead of following a fixed sequence of events, each story consists of multiple interconnected nodes. Every node contains a story segment and a dynamic list of choices, allowing readers to explore different branches and outcomes.

## ⚙️ How It Works

### Story Structure

Stories are stored in the database as three main entities:

- **Story** — Contains the story's identity and title.
- **Node** — Represents an individual story segment, with its content and state (start, end, or winning node).
- **Option** — Represents a choice available to the reader and connects the current node to another node.

Each node can have any number of options, allowing developers to design complex branching narratives.

### Story Flow

```mermaid
flowchart TD
    A[Start Node] --> B{Choose an Option}
    B --> C[Node A]
    B --> D[Node B]
    C --> E{Choose Again}
    E --> F[Ending A]
    E --> G[Ending B]
```
### API Response

The backend reconstructs the stored nodes and options into a nested JSON structure before returning the story to the frontend.

```json
{
  "id": "story-1",
  "title": "Example Story",
  "story": {
    "id": "node-1",
    "view": "You wake up in a mysterious place...",
    "options": [
      {
        "value": "Explore the forest",
        "nextNode": {
          "id": "node-2",
          "view": "You enter the forest..."
        }
      }
    ]
  }
}
```

This structure allows the frontend to navigate through the story without needing to understand the underlying database relationships.

## 🎮 Frontend Experience
 
- Browse available stories and jump directly into reading.
- Navigate through branching story paths based on your choices.
- Move backward through previously visited nodes using a stack-based navigation system.
- Custom SVG moon illustration as part of the visual background.
 
## 🏗️ Tech Stack
 
### Backend
 
- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
 
### Frontend
 
- React
- TypeScript
- Vite
- Tailwind CSS
 
---
 
A project exploring interactive storytelling, relational data modeling, and dynamic API response construction.
 
