# Model Comparison: MiniMax vs Qwen3-Coder-Next

A comprehensive comparison website showcasing two AI models' implementations of a Personal Notes Dashboard application.

## Quick Start

```bash
# Start the comparison website
cd /Users/clutch/openclaw-brain/projects/model-comparison-site
python3 -m http.server 5003

# View at http://localhost:5003
```

## What's Compared

Both models were given the same task: **Build a Personal Quick Notes Dashboard** with:
- SQLite database backend
- Flask REST API
- Vanilla JavaScript frontend
- CRUD operations for notes
- Tag support and filtering
- Search functionality

## Key Findings

| Metric | MiniMax | Qwen3 | Winner |
|--------|---------|-------|--------|
| Speed | 13m 18s | 5m 57s | **Qwen** |
| Bug-Free | ❌ Critical bug | ✓ Works | **Qwen** |
| File Org | Separated | Single file | **MiniMax** |
| DB Pattern | Manual | Flask g | **Qwen** |
| CORS | ❌ None | ✓ Included | **Qwen** |
| UI Polish | More refined | Clean | **MiniMax** |

## The Critical Bug

MiniMax's implementation has a typo that causes a 500 error:

```python
# Line 10: imports send_from_directory
from flask import Flask, request, jsonify, send_from_directory

# Line 59: uses non-existent function
return send_from_static_files('.', 'index.html')  # ❌ BUG!
```

Should be:
```python
return send_from_directory('templates', 'index.html')
```

## Project Locations

- **MiniMax Notes App:** `/Users/clutch/openclaw-brain/projects/model-test-minimax/`
- **Qwen3 Notes App:** `/Users/clutch/openclaw-brain/projects/model-test-qwen/`
- **This Comparison Site:** `/Users/clutch/openclaw-brain/projects/model-comparison-site/`

## Running the Original Apps

```bash
# MiniMax (port 5001) - Note: has bug, returns 500
cd ~/openclaw-brain/projects/model-test-minimax
python3 app.py

# Qwen3 (port 5002) - Works correctly
cd ~/openclaw-brain/projects/model-test-qwen
python3 app.py
```

## Conclusion

**Qwen3-Coder-Next is recommended** for most coding tasks due to:
1. 2x+ faster completion
2. Bug-free output
3. Better Flask patterns (g context, CORS)
4. Production-ready code

MiniMax excels at:
1. Better file organization
2. More polished UI/CSS
3. Modal-based UX pattern

---

## GitHub Pages Deployment

This comparison site is deployed to GitHub Pages:

**View the live site:** https://clutch-assistant.github.io/model-comparison-report/

### Deployment Steps (for reference)

1. Create GitHub repository: `model-comparison-report`
2. Push the contents to the main branch
3. Enable GitHub Pages in repository Settings → Pages

---

*Generated: Feb 3, 2026*
