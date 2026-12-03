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
