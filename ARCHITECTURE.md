# Better Writing - Technical Architecture

This document describes the technical architecture for the Better Writing application.

## System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Better Writing App                           │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Frontend (Leptos)                         │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐    │   │
│  │  │ DiffView │ │ Template │ │ Variable │ │   Settings   │    │   │
│  │  │          │ │ Selector │ │  Modal   │ │    Panel     │    │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘    │   │
│  │  ┌──────────────────────────────────────────────────────┐   │   │
│  │  │              State Management (Leptos signals)        │   │   │
│  │  └──────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │ Tauri Commands                       │
│                              ▼                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Backend (Rust)                            │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐    │   │
│  │  │ Template │ │   LLM    │ │   Diff   │ │   Settings   │    │   │
│  │  │  Engine  │ │ Providers│ │  Engine  │ │   Manager    │    │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘    │   │
│  │  ┌──────────────────────────────────────────────────────┐   │   │
│  │  │                    Logging                            │   │   │
│  │  └──────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │  Ollama  │   │  OpenAI  │   │ Anthropic│ ...
        │  (local) │   │   API    │   │   API    │
        └──────────┘   └──────────┘   └──────────┘
```

## Architecture Principles

1. **Clear separation**: Frontend handles UI/UX, backend handles all business logic
2. **Stateless backend**: Rust functions are pure; state lives in frontend stores
3. **Thin Tauri layer**: Commands are simple pass-throughs to domain logic
4. **Provider abstraction**: LLM providers share a common interface
5. **Fail gracefully**: Errors bubble up with context; never crash silently

## Rust Backend Architecture

### Module Structure

```
src-tauri/
├── src/
│   ├── main.rs              # Tauri app entry point
│   ├── commands.rs          # Tauri command handlers (thin layer)
│   ├── lib.rs               # Library entry point
│   │
│   ├── template/
│   │   ├── mod.rs           # Template module exports
│   │   ├── engine.rs        # Tera wrapper, template rendering
│   │   ├── parser.rs        # Extract variables from templates
│   │   └── loader.rs        # Load templates from disk
│   │
│   ├── llm/
│   │   ├── mod.rs           # LLM module exports
│   │   ├── provider.rs      # Provider trait definition
│   │   ├── ollama.rs        # Ollama implementation
│   │   ├── openai.rs        # OpenAI-compatible implementation
│   │   ├── anthropic.rs     # Anthropic implementation
│   │   └── google.rs        # Google AI implementation
│   │
│   ├── diff/
│   │   ├── mod.rs           # Diff module exports
│   │   └── engine.rs        # Diff computation using `similar`
│   │
│   ├── settings/
│   │   ├── mod.rs           # Settings module exports
│   │   ├── config.rs        # Config struct and serialization
│   │   └── manager.rs       # Load/save settings
│   │
│   └── logging/
│       ├── mod.rs           # Logging module exports
│       └── logger.rs        # Debug and error logging
│
├── templates/               # Default templates shipped with app
│   ├── simple.tera
│   └── email.tera
│
└── Cargo.toml
```

### Component Details

#### 1. Template Engine (`template/`)

**Responsibilities:**
- Load templates from default and user directories
- Parse templates to extract variable names (excluding reserved `input`)
- Render templates with provided variable values

**Key types:**
```rust
pub struct Template {
    pub name: String,
    pub description: String,
    pub variables: Vec<TemplateVariable>,  // Excludes `input`
    pub content: String,
}

pub struct TemplateVariable {
    pub name: String,
    pub description: Option<String>,
}

pub struct TemplateEngine {
    tera: Tera,
    templates: Vec<Template>,
}

impl TemplateEngine {
    pub fn new(default_dir: &Path, user_dir: &Path) -> Result<Self>;
    pub fn list_templates(&self) -> &[Template];
    pub fn render(&self, template_name: &str, variables: HashMap<String, String>) -> Result<String>;
}
```

#### 2. LLM Integration (`llm/`)

**Uses the `genai` crate** (https://github.com/jeremychone/rust-genai) for multi-provider LLM access.

**Responsibilities:**
- Configure `genai` client with user's API keys
- Send completion requests to configured provider
- Handle Ollama model discovery (separate from genai)

**Key types:**
```rust
use genai::Client;
use genai::chat::{ChatMessage, ChatRequest};

pub struct LlmService {
    client: Client,
    active_model: String,
}

impl LlmService {
    pub fn new(config: &AppConfig) -> Result<Self>;

    /// Send a prompt and get the improved text back
    pub async fn complete(&self, prompt: &str) -> Result<String> {
        let chat_req = ChatRequest::new(vec![
            ChatMessage::user(prompt),
        ]);
        let response = self.client.exec_chat(&self.active_model, chat_req, None).await?;
        Ok(response.content_text_as_str().unwrap_or_default().to_string())
    }
}

/// Ollama-specific: discover available models
pub async fn discover_ollama_models(endpoint: &str) -> Result<Vec<ModelInfo>>;
```

**Supported providers via genai:**
- OpenAI (gpt-4o, gpt-4o-mini, etc.)
- Anthropic (claude-3-5-sonnet, claude-3-haiku, etc.)
- Google/Gemini (gemini-1.5-pro, gemini-1.5-flash, etc.)
- Ollama (any local model)
- And 10+ others if needed

#### 3. Diff Engine (`diff/`)

**Responsibilities:**
- Compute character-level diffs between original and improved text
- Return structured diff data for frontend rendering

**Key types:**
```rust
#[derive(Serialize)]
pub enum DiffChunk {
    Equal(String),
    Delete(String),
    Insert(String),
}

pub fn compute_diff(original: &str, improved: &str) -> Vec<DiffChunk>;
```

#### 4. Settings Manager (`settings/`)

**Responsibilities:**
- Load and save application configuration
- Provide defaults for first-run
- Validate configuration values

**Key types:**
```rust
#[derive(Serialize, Deserialize)]
pub struct AppConfig {
    pub providers: Vec<ProviderConfig>,
    pub active_provider: Option<String>,
    pub active_model: Option<String>,
    pub default_template: String,
    pub hotkey: String,
    pub debug_logging: bool,
}

#[derive(Serialize, Deserialize)]
pub struct ProviderConfig {
    pub provider_type: ProviderType,
    pub api_key: Option<String>,
    pub endpoint: Option<String>,
}

#[derive(Serialize, Deserialize)]
pub enum ProviderType {
    Ollama,
    OpenAi,
    Anthropic,
    Google,
}

pub struct SettingsManager {
    config_path: PathBuf,
}

impl SettingsManager {
    pub fn load(&self) -> Result<AppConfig>;
    pub fn save(&self, config: &AppConfig) -> Result<()>;
}
```

#### 5. Logging (`logging/`)

**Responsibilities:**
- Log debug information (requests/responses) when enabled
- Log errors with timestamps and context
- Provide log retrieval for UI

**Key types:**
```rust
pub struct Logger {
    debug_path: PathBuf,
    error_path: PathBuf,
    debug_enabled: bool,
}

impl Logger {
    pub fn log_request(&self, template: &str, prompt: &str, provider: &str);
    pub fn log_response(&self, response: &str, duration_ms: u64);
    pub fn log_error(&self, error: &str, context: &str);
    pub fn get_errors(&self, limit: usize) -> Result<Vec<LogEntry>>;
    pub fn clear_debug_log(&self) -> Result<()>;
}
```

### Tauri Commands

Commands are the bridge between frontend and backend. They should be thin wrappers.

```rust
// commands.rs

// --- Template Commands ---

#[tauri::command]
pub async fn list_templates(state: State<'_, AppState>) -> Result<Vec<Template>, String>;

#[tauri::command]
pub async fn get_template(
    state: State<'_, AppState>,
    template_id: String,
) -> Result<Template, String>;

#[tauri::command]
pub async fn get_template_variables(
    state: State<'_, AppState>,
    template_name: String,
) -> Result<Vec<TemplateVariable>, String>;

#[tauri::command]
pub async fn create_template(
    state: State<'_, AppState>,
    template: NewTemplate,
) -> Result<Template, String>;

#[tauri::command]
pub async fn update_template(
    state: State<'_, AppState>,
    template_id: String,
    template: NewTemplate,
) -> Result<Template, String>;

#[tauri::command]
pub async fn delete_template(
    state: State<'_, AppState>,
    template_id: String,
) -> Result<(), String>;

// --- LLM Commands ---

#[tauri::command]
pub async fn improve_text(
    state: State<'_, AppState>,
    template_name: String,
    variables: HashMap<String, String>,  // Must include "input"
) -> Result<ImproveResult, String>;

#[tauri::command]
pub async fn compute_diff(
    original: String,
    improved: String,
) -> Result<Vec<DiffChunk>, String>;

#[tauri::command]
pub async fn get_settings(state: State<'_, AppState>) -> Result<AppConfig, String>;

#[tauri::command]
pub async fn save_settings(
    state: State<'_, AppState>,
    config: AppConfig,
) -> Result<(), String>;

#[tauri::command]
pub async fn discover_ollama_models(
    state: State<'_, AppState>,
) -> Result<Vec<ModelInfo>, String>;

#[tauri::command]
pub async fn get_error_log(
    state: State<'_, AppState>,
    limit: usize,
) -> Result<Vec<LogEntry>, String>;

#[tauri::command]
pub async fn clear_debug_log(state: State<'_, AppState>) -> Result<(), String>;
```

**Response types:**
```rust
#[derive(Serialize)]
pub struct ImproveResult {
    pub improved_text: String,
    pub diff: Vec<DiffChunk>,
    pub token_estimate: usize,
    pub duration_ms: u64,
}
```

## Frontend Architecture (Leptos)

Leptos is a Rust framework for building reactive web UIs. With Tauri, we use Leptos in **CSR (client-side rendering) mode**, and communicate with the Rust backend via **Tauri commands**.

### Why Leptos + Tauri?
- **All-Rust stack**: No TypeScript/JavaScript, unified language
- **Type safety**: Shared types between frontend and backend
- **Reactive signals**: Similar to Svelte runes, fine-grained reactivity
- **Official Tauri support**: https://v2.tauri.app/start/frontend/leptos/

### Component Structure

```
src-ui/                          # Leptos frontend (separate crate)
├── src/
│   ├── main.rs                  # Leptos app entry point
│   ├── app.rs                   # Root component
│   │
│   ├── components/
│   │   ├── mod.rs
│   │   ├── diff_view.rs         # Main diff display (the hero)
│   │   ├── template_selector.rs
│   │   ├── variable_modal.rs
│   │   ├── refine_input.rs
│   │   ├── action_bar.rs        # Accept, Copy, Refine buttons
│   │   ├── settings_panel.rs
│   │   ├── template_editor.rs   # In-app template CRUD
│   │   └── toast.rs
│   │
│   ├── state/
│   │   ├── mod.rs
│   │   ├── app_state.rs         # Main app state (signals)
│   │   └── settings_state.rs    # Settings state
│   │
│   ├── api/
│   │   └── tauri.rs             # Tauri command bindings (wasm-bindgen)
│   │
│   └── types.rs                 # Shared types (or import from backend)
│
├── Cargo.toml
└── index.html
```

### State Management

Using Leptos signals for reactive state:

```rust
use leptos::*;

#[derive(Clone, Debug)]
pub struct AppState {
    pub original_text: RwSignal<String>,
    pub improved_text: RwSignal<Option<String>>,
    pub diff: RwSignal<Option<Vec<DiffChunk>>>,
    pub is_processing: RwSignal<bool>,
    pub current_template: RwSignal<String>,
    pub error: RwSignal<Option<String>>,
}

impl AppState {
    pub fn new() -> Self {
        Self {
            original_text: create_rw_signal(String::new()),
            improved_text: create_rw_signal(None),
            diff: create_rw_signal(None),
            is_processing: create_rw_signal(false),
            current_template: create_rw_signal("simple".to_string()),
            error: create_rw_signal(None),
        }
    }

    // Derived/computed state
    pub fn has_result(&self) -> impl Fn() -> bool {
        let diff = self.diff;
        move || diff.get().is_some()
    }
}

// Provide state via context
#[component]
pub fn App() -> impl IntoView {
    let state = AppState::new();
    provide_context(state);

    view! {
        <main class="app">
            <TemplateSelector />
            <DiffView />
            <ActionBar />
        </main>
    }
}
```

### Calling Tauri Commands from Leptos

Using `wasm-bindgen` and `tauri-sys` (or `tauri-api` for Leptos):

```rust
use wasm_bindgen::prelude::*;
use serde::{Deserialize, Serialize};

#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = ["window", "__TAURI__", "core"], js_name = invoke)]
    async fn invoke(cmd: &str, args: JsValue) -> JsValue;
}

pub async fn improve_text(
    template_name: String,
    variables: HashMap<String, String>,
) -> Result<ImproveResult, String> {
    let args = serde_wasm_bindgen::to_value(&ImproveTextArgs {
        template_name,
        variables,
    }).unwrap();

    let result = invoke("improve_text", args).await;
    serde_wasm_bindgen::from_value(result).map_err(|e| e.to_string())
}
```

### Data Flow

```
1. App Launch (via hotkey)
   ├── Clipboard content captured
   ├── appState.originalText = clipboard
   └── Auto-trigger improve_text with default template

2. improve_text Flow
   ├── Set isProcessing = true
   ├── Call Tauri: improve_text(template, { input: originalText, ...vars })
   ├── Receive ImproveResult
   ├── Update appState: improvedText, diff
   └── Set isProcessing = false

3. Refine Flow
   ├── User enters refinement instruction
   ├── originalText = improvedText (new baseline)
   ├── Call improve_text with refinement prompt
   └── Display new diff against new baseline

4. Accept/Copy Flow
   ├── Copy improvedText to clipboard
   └── Close app or reset state
```

## External Integrations

### Ollama API

```
GET  http://localhost:11434/api/tags     # List models
POST http://localhost:11434/api/generate # Generate completion
```

### OpenAI-Compatible API

```
POST /v1/chat/completions
{
  "model": "...",
  "messages": [{ "role": "user", "content": "..." }]
}
```

### Anthropic API

```
POST https://api.anthropic.com/v1/messages
Headers: x-api-key, anthropic-version
{
  "model": "...",
  "messages": [{ "role": "user", "content": "..." }]
}
```

### Google AI API

```
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
Query: key={api_key}
{
  "contents": [{ "parts": [{ "text": "..." }] }]
}
```

## Library Choices

| Purpose | Library | Rationale |
|---------|---------|-----------|
| Frontend framework | `leptos` | All-Rust stack, reactive signals, Tauri-compatible |
| LLM providers | `genai` | Multi-provider (OpenAI, Anthropic, Google, Ollama), clean API |
| Templating | `tera` | Jinja2-like, mature, feature-rich |
| Diff algorithm | `similar` | Character-level, inline changes, well-maintained |
| Serialization | `serde` + `serde_json` | Industry standard |
| Error handling | `thiserror` | Ergonomic error types |
| Logging | `tracing` | Structured logging, async-friendly |
| WASM bindings | `wasm-bindgen` | Leptos ↔ Tauri command bridge |

## File Locations

| Data | macOS Path |
|------|------------|
| Default templates | `<app-bundle>/Resources/templates/` |
| User templates | `~/Library/Application Support/better-writing/templates/` |
| Config | `~/Library/Application Support/better-writing/config.json` |
| Error log | `~/Library/Application Support/better-writing/error.log` |
| Debug log | `~/Library/Application Support/better-writing/debug.log` |

## Security Considerations

1. **API keys**: Stored in config file with restrictive permissions (0600)
2. **No remote telemetry**: All logging is local-only
3. **Input sanitization**: Template variables are escaped by Tera
4. **HTTPS only**: All cloud API calls use HTTPS

## Technical Decisions

### Resolved

1. **Token estimation**: Skip for v1. Let API errors happen naturally. Add proper estimation in v2.

2. **Streaming**: No streaming for v1. Wait for full response, then compute diff. Simpler implementation and diff needs complete text anyway.

### Open (Research During Implementation)

1. **Hotkey implementation**: Tauri's global shortcut API vs OS-specific solutions?
   - Need to test reliability on macOS
   - May need accessibility permissions

2. **iOS share sheet**: How to receive text via iOS share sheet in Tauri?
   - Research needed for Tauri mobile capabilities
