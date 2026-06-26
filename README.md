# py-gradio 🔴

A **Gradio** app (default server port **7860**), started via `python app.py`
(`demo.launch(server_name="0.0.0.0", server_port=$PORT|7860)`).

## Expected on deploy
**Verify port recognition.** Gradio's default port is 7860 and it launches via
`demo.launch(...)` in code (no uvicorn-style flag the regex can read). The
platform's port inference likely won't know 7860 → inferred/routed port may
mismatch the bind → no healthy upstream. The app reads `PORT` env if injected.
Verify the inferred port vs 7860.

## Run
```bash
pip install -r requirements.txt
python app.py
```
