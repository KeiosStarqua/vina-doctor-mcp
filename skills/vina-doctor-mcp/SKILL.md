---
name: vina-doctor-mcp
description: Use vina-doctor MCP server tools for medical AI tasks — transcript analysis, SOAP report generation, ICD-10 coding, patient summaries, and audio processing. Trigger when user asks about medical AI, clinical documentation, ICD-10 codes, SOAP reports, or wants to analyze doctor-patient consultations.
---

# vina-doctor-mcp — Agent Skill Guide

MCP server that exposes [vina-doctor](https://github.com/sotaworksvn/vina-doctor) medical AI capabilities as tools for the [Prompt Opinion](https://promptopinion.ai/) platform.

## Architecture

```
MCP client (Prompt Opinion agent)
    │
    │ MCP protocol (JSON-RPC over streamable-http)
    │ Headers: X-FHIR-Server-URL, X-FHIR-Access-Token, X-Patient-ID
    ▼
vina-doctor MCP Server
  - tool registry
  - SHARP header extraction
  - HTTP client to AI Engine
    │
    ▼
AI Engine (existing)
  - ScribeAgent
  - ClinicalAgent
  - ICD10SelectorAgent
```

Thin HTTP proxy — no business logic. Translates MCP tool calls into AI Engine REST requests.

---

## Available Tools

| Tool | Description | FHIR |
|---|---|---|
| `ping` | Health-check. Returns 'pong' to verify MCP connectivity. | No |
| `analyze_transcript` | Transcript → SOAP + ICD-10 + multilingual | No |
| `suggest_icd10` | Clinical text → ICD-10 code suggestions | No |
| `generate_soap_report` | Transcript → full multilingual SOAP report | Optional |
| `summarize_for_patient` | Clinical report → patient-friendly summary | No |
| `process_audio_url` | Audio URL → full pipeline → SOAP report | Optional |
| `get_consultation_status` | Poll async job status | No |

---

## Transport Modes

### stdio (local dev / MCP Inspector)

```bash
cd mcp_server
uv sync --extra dev
uv run python -m mcp_server
```

### streamable-http (production)

```bash
MCP_TRANSPORT=streamable-http uv run python -m mcp_server
```

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `AI_ENGINE_BASE_URL` | `http://ai_engine:8000` | AI Engine REST URL |
| `MCP_TRANSPORT` | `stdio` | `stdio` or `streamable-http` |
| `MCP_HOST` | `0.0.0.0` | Bind host (streamable-http only) |
| `MCP_PORT` | `8002` | Bind port (streamable-http only) |

---

## SHARP-on-MCP

Follows [SHARP spec](https://sharponmcp.com/) for FHIR context propagation via HTTP headers. Tools that support FHIR context will use patient data when available, and gracefully degrade when headers are absent.

**FHIR headers:**
- `X-FHIR-Server-URL` — FHIR server base URL
- `X-FHIR-Access-Token` — Bearer token for FHIR server
- `X-Patient-ID` — Patient identifier

---

## Testing

```bash
cd mcp_server
uv run ruff check . && uv run ruff format --check .
uv run pytest tests/ -v
```

---

## Example Tool Usage

### ping (health check)

```
Tool: ping
 → Returns: "pong"
```

### analyze_transcript

```
Tool: analyze_transcript
Arguments:
  transcript: "Patient reports persistent cough for 3 weeks..."
  language: "en"
 → Returns: SOAP note + ICD-10 codes in specified language
```

### suggest_icd10

```
Tool: suggest_icd10
Arguments:
  clinical_text: "Chief complaint: chest pain radiating to left arm..."
 → Returns: List of relevant ICD-10 codes
```

---

## Code Reference

- **Server entry**: `mcp_server/server.py`
- **Config**: `mcp_server/config.py`
- **AI Engine client**: `mcp_server/ai_engine_client.py`
- **Tools**: `mcp_server/tools/` (add new tools here)
- **Tests**: `mcp_server/tests/`
