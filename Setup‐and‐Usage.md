# Setup and Usage

## Prerequisites
* **Python 3.10+**
* A **Gemini API key** from Google AI Studio
* Required Python packages:
  ```bash
  pip install google-genai pygame
  ```

## Setting Your API Key

`game_builder.py` reads `GEMINI_API_KEY` from your environment variables and strips accidental surrounding quotes or whitespace.

### Windows Command Prompt (`cmd.exe`)
```cmd
set GEMINI_API_KEY=your-api-key-here
```

### Windows PowerShell
```powershell
$env:GEMINI_API_KEY="your-api-key-here"
```

### macOS / Linux
```bash
export GEMINI_API_KEY="your-api-key-here"
```

> **Tip for IDEs (Spyder, VS Code, Jupyter):** If you set a permanent environment variable with `setx` on Windows, restart your IDE completely so its Python interpreter picks up the updated environment.

## Generating and Playing a Game

1. Run the builder script:
   ```bash
   python game_builder.py
   ```
2. Type a game concept when prompted and press **Enter**.
3. Wait for the three pipeline stages (`[1/3]` Design, `[2/3]` Code Generation, `[3/3]` Save) to finish.
4. Launch the generated game:
   ```bash
   python generated_game.py
   ```