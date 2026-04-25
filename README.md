# Ollama + LLaMA 2 (Quick Guide)
## 1. Installation
### Mac (Homebrew)
```bash
brew install ollama
```
Official script
```bash
curl -fsSL https://ollama.com/install.sh | sh
```
Verify installation:
```bash
ollama --version
```
## 2. Running Ollama
Start the server
```bash
ollama serve
```
Default API:
```
http://localhost:11434
```
## 3. Download & Run Model
Default (7B)
```bash
ollama run llama2
```
Other versions
```bash
ollama run llama2:13b
ollama run llama2:70b
```
## 4. Model Storage Location
Default directory
```
~/.ollama/models
```
Custom directory (non-permanent)
```bash
OLLAMA_MODELS=/path/to/models ollama serve
```
Custom directory (permanent)
Add to ~/.zshrc:
```bash
export OLLAMA_MODELS=/path/to/models
```
Reload:
```bash
source ~/.zshrc
```
## 5. List Models
```bash
ollama list
```
## 6. Delete Model
```bash
ollama rm llama2
```
## 7. API Endpoints
Generate (stateless)
```
POST /api/generate
```
Payload:
```json
{
  "model": "llama2",
  "prompt": "Explain AI",
  "stream": false
}
```
Chat (stateful)
```
POST /api/chat
```
Payload:
```json
{
  "model": "llama2",
  "messages": [
    {"role": "system", "content": "Answer in Indonesian"},
    {"role": "user", "content": "Apa itu AI?"}
  ],
  "stream": false
}
```
## 8. Streaming vs Non-Streaming
Non-streaming
- "stream": false
- Returns a single JSON response
- Easy to parse

Streaming
- "stream": true
- Response delivered per chunk (multiple JSON lines)
- Requires manual parsing

## 9. Key Parameters
Place inside:
```json
"options": { ... }
```
**temperature**
- Controls creativity
- 0.0 → very deterministic
- 1.0 → more random

**top_p**
- Controls token probability distribution
- Lower value → more focused
- Higher value → more varied

**num_predict**
- Maximum number of output tokens
- Controls response length

**repeat_penalty**
- Prevents word repetition
- 1.0 → more anti-repetition

**top_k**
- Limits the number of token candidates
- Lower value → more stable

**seed**
- Makes output reproducible
- Useful for testing

**stop**
- Token to stop output generation
- "stop": ["\n\n"]

## 10. System Prompt
Used to control model behavior:
```json
{
  "role": "system",
  "content": "You are a professional analyst. Be concise."
}
```
## 11. Important Notes
- Ollama server must be running before using the API
- Only one server can use port 11434
- If you get an address already in use error, kill the process:
```bash
pkill ollama
```
- Models are stored per directory (default and custom do not share)
- /generate uses prompt, /chat requires messages

## 12. Common Troubleshooting
**Model not found**
```
model 'llama2' not found
```
Solution:
- Re-download in the active directory

**JSONDecodeError**
- Usually caused by streaming being active
- Use "stream": false

**KeyError: message**
- Occurs during streaming
- Not every chunk has a message field

**Port already in use**
```
bind: address already in use
```
Solution:
```bash
pkill ollama
```
## 13. Best Practices
- Use stream=false for simple backends
- Use low temperature for analytical tasks
- Use custom directory if storage is limited
- Make sure the server uses the correct environment
- Do not run multiple Ollama instances without control

## 14. Check & Stop Ollama

Check if the server is still running (main indicator = port 11434):
```bash
lsof -i :11434 | grep LISTEN
```
- Empty → safe, no active server
- Has output → still running

Stop it:
```bash
pkill -9 ollama
```

> **Mac users:** If installed via the app, Ollama may auto-start in the background (menu bar). Quit from the menu bar or disable it in Login Items.