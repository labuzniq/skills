---
name: "lean-code"
description: "Write minimal, professional code: single source of truth for config, no unrequested fallbacks or logic, no redundant comments. Use whenever writing or changing code."
---

# Lean, professional code

Goal: code a senior reviewer would approve without asking you to remove anything. Every extra line is something a human must read, test and maintain.

1. Write the simplest code that meets the stated requirement. No speculative options, abstractions or extension points: code for imagined futures is usually wrong when the future arrives.
2. Add no extra logic unless the user explicitly asks: no fallbacks, retries, caching, feature flags, compatibility shims or extra branches. If you think one is needed, ask instead of adding it. Unrequested logic hides real behaviour and creates untested paths.
3. One source of truth per setting: declare it once in the config module (`config.py` / `Settings`) with its default there, or with no default if it is required. Nowhere else: no parameter defaults, no `os.getenv("X", "default")`, no `value or "default"`, no duplicate constants. Defaults scattered across layers make it impossible to know which value actually applies.
4. Read each setting in exactly one place, the factory / composition root that builds the component, and pass the value in explicitly. Other code receives values; it never reads config itself.
5. No silent fallbacks. Missing or invalid config or input fails fast with a clear error, so misconfiguration shows up at startup, not in production behaviour.
6. Reuse before writing: search the codebase and use existing functions, library and framework features. Do not duplicate helpers.
7. Comments only for a non-obvious *why* (a constraint, a workaround with a link). No comments that restate the code, no section banners, no commented-out code. Public API gets a one-line docstring.
8. Minimal branching: early returns; no defensive checks for states that types or validated config already guarantee.
9. Change only what the task needs. No drive-by refactors, renames or reformatting.
10. Before finishing, read your own diff and delete everything not required: unused code, extra parameters, redundant defaults, redundant comments.

<example type="bad">
```python
# config.py
port: int = 8000

# server.py
def create_server(port: int = 8080):          # second default
    port = port or int(os.getenv("PORT", "9000"))  # third default + fallback
    # Start the server on the given port
    ...
```
</example>

<example type="good">
```python
# config.py
class Settings(BaseSettings):
    port: int = 8000

# app.py
def create_server(settings: Settings) -> FastMCP:
    return FastMCP(..., port=settings.port)
```
The default lives only in `Settings`; `create_server` is the only reader of `settings.port`.
</example>