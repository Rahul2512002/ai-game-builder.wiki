# System Architecture

`game_builder.py` separates creative game design from code generation so the model locks down rules, entities, and controls before writing Pygame source code.

## Pipeline Overview

```text
[User Concept]
      │
      ▼
[1/3] design_game() ──────► Structured Game Design Document (GDD)
      │
      ▼
[2/3] write_game_code() ──► Self-Contained Python / Pygame Code
      │
      ▼
[3/3] build_game() ───────► Saves to generated_game.py
```

## Components

| Function | Role | Key Details |
| :--- | :--- | :--- |
| `get_client()` | Authentication | Reads and sanitizes `GEMINI_API_KEY` from `os.environ` and initializes `genai.Client`. |
| `design_game(concept)` | Game Architect | Expands a short idea into a 5-part GDD covering gameplay loop, controls, geometric visuals, scoring/restart flow, and `800x600` @ `60 FPS` specs. |
| `write_game_code(gdd)` | Game Developer | Translates the GDD into a single runnable `.py` file using only standard libraries, `pygame.draw` primitives, and `pygame.font.SysFont`. |
| `build_game(concept, output_filename)` | Orchestrator | Runs both generation stages sequentially and writes the extracted Python code block to disk. |

## Zero-Asset Constraint
To ensure every generated game runs immediately without missing `.png`, `.wav`, or `.ttf` dependencies, prompts explicitly instruct the model to render entities with `pygame.draw` shapes (circles, rectangles, polygons) and system fonts.