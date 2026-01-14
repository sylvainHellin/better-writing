# Better Writing

This document contains the specification for developing an application to help users improve their writing.

## Overview

This software takes inspiration from the excellent DeepL Write application, and aims to offer a convenient and transparent solution to improve writing. It should take a given text as input and output an improved version of this text.

The key difference from DeepL is that users can set custom instructions for improving their writing, as well as provide additional context (e.g., previously written pieces of text to match style, emails being responded to, etc.). It should go beyond pure orthographical and grammatical correctness, and cover flow improvement, tone, completeness, etc.—whatever the user wants.

While this is currently possible with chat applications, the focus here will be on **explicit display of the differences** between the original text and the improved version. It will show character-level differences between the two texts, making changes immediately visible and facilitating learning.

## Problem Statement

Current pain points with existing solutions (DeepL + Claude):
- Manual copy-pasting between applications
- Different apps for slightly different but related use cases
- **Most critical**: Changes are not visible; requires significant effort and concentration to check differences
- Difficult learning experience due to non-obvious changes
- Mobile workflow is particularly cumbersome for quick email checks

## Core Features (PoC/v1)

### 1. Hotkey-Activated Workflow
- Global hotkey to open app with selected text pre-pasted
- Text is automatically processed with default task
- Copy result with single click
- Target flow: Select text → Hotkey → Review diff → Copy result

### 2. Inline Diff Visualization
- **The diff is the hero** - primary focus of the UI
- Inline diff view (not side-by-side) to keep context intact
- Color coding:
  - Red/pink: removed text (strikethrough)
  - Green: added text (highlight)
  - Yellow: moved/restructured text (if detectable)
- Character-level granularity
- Note: If LLM returns heavily restructured text, it will show as mostly red/green. This is acceptable but not the primary use case (focus is text improvement, not rewriting).

### 3. Task Templates

#### Template System
- **File-based templates**: Templates are stored as files, not embedded in code
- **Tera templating engine**: Full Jinja2-like syntax with conditionals, loops, filters, and defaults
- **Reserved variable**: `{{input}}` is always auto-filled from clipboard/selected text
- **Two storage locations**:
  - **Default templates**: Shipped with the app in the repository (easily version-controlled, updatable)
  - **User templates**: Stored in user's application data directory (survive app updates)
- **Variable handling**:
  - App parses template using Tera to extract variables
  - `{{input}}` is automatically filled from clipboard (reserved, never prompts)
  - When "Run" is clicked, if other variables are detected, a modal appears
  - User fills in variable values in the modal
  - Values are substituted into template
  - User can still edit the final prompt before sending (optional, for advanced use)

#### Tera Features Available
- **Variables with defaults**: `{{ var | default(value="default text") }}`
- **Conditionals**: `{% if var %}...{% elif %}...{% else %}...{% endif %}`
- **Loops**: `{% for item in list %}...{% endfor %}`
- **Filters**: `{{ text | upper }}`, `{{ text | trim }}`, `{{ text | length }}`, etc.
- **Comments**: `{# This is a comment #}`

#### Default Templates (v1)
1. **Simple correction** (default): Basic grammar, spelling, and clarity improvements
2. **Email**: Professional email improvement with context awareness

#### Template Structure
Templates are plain text files with:
- A metadata header (name, description, variables list)
- The prompt body with `{{variable}}` placeholders

Example template file (`simple.tera`):
```
---
name: Simple Correction
description: Basic grammar, spelling, and clarity improvements
---

You are an expert editor. Improve the following text.

## Guidelines
- Fix grammar, spelling, and punctuation
- Improve clarity and flow
- Keep the original tone and intent
- Make conservative edits
- Do not use markdown formatting in the output

## Text to Improve
{{ input }}

Provide only the improved text, without explanation or commentary.
```

Example template with additional variables (`email.tera`):
```
---
name: Professional Email
description: Improve email responses with context from the original message
variables:
  - original_email: The email you are responding to
---

You are an experienced communication specialist. Review and improve this email response.

## Guidelines
- Ensure the response addresses all points from the original email
- Fix grammar, spelling, and punctuation
- Improve clarity and professional tone
- Keep the original intent and voice
- Make conservative edits that enhance rather than transform
- Do not add commitments or information not in the draft
- Do not use markdown formatting in the output

{% if original_email %}
## Original Email
{{ original_email }}
{% endif %}

## Draft Response
{{ input }}

Provide only the improved email text, without explanation or commentary.
```

Note: Unlike chat-based tools, this app doesn't need templates to request analysis or change summaries—the diff visualization handles that automatically.

#### Template Management (In-App)
Users can manage templates directly within the app:
- **View**: List all templates (default + user)
- **Create**: Add new user templates via in-app editor
- **Edit**: Modify existing user templates
- **Delete**: Remove user templates (default templates cannot be deleted)
- **Preview**: See rendered template with sample variables

The in-app editor provides:
- Syntax highlighting for Tera templates
- Variable extraction preview (shows which variables will be prompted)
- Validation before save (checks for Tera syntax errors)

### 4. Iterative Refinement
- On-demand refinement input (keeps UI clean when not needed)
- Pattern: Show "Refine further..." button/link near action buttons
- When clicked: reveals inline input field for additional instructions
- Running refinement: accepted version becomes new baseline, new diff shown against it

### 5. Multi-LLM Support
- Support for multiple LLM providers:
  - Ollama (local models) - **auto-discovered** from running Ollama instance
  - OpenAI-compatible endpoints
  - Anthropic
  - Google
- Model selection is a **separate UI element** (not per-template)
- Model selection is not prominent—users don't change it often
- Configuration done in Settings
- **Ollama auto-discovery**: App queries local Ollama for available models and shows them alongside cloud models
- **No special offline handling**: Cloud providers fail gracefully with clear error when offline

### 6. Long Text Handling
- App estimates token count for input text
- When text approaches or exceeds model's token limit:
  - Show warning with estimated token count vs. model limit
  - Option to proceed (text will be truncated to fit)
- Token limits stored per model in configuration
- Truncation happens at word boundaries to avoid mid-word cuts

### 7. Accept/Reject Changes
- **V1**: Global accept/reject for entire suggestion
- Simple "Accept all" and "Copy result" buttons

### 8. Settings
- Accessible via gear icon or keyboard shortcut
- **LLM Configuration**:
  - Provider selection (Ollama, OpenAI-compatible, Anthropic, Google)
  - Model selection per provider
  - API keys / endpoint URLs
  - Ollama models auto-discovered from running instance
- **Template Management**: Create, edit, delete user templates (in-app editor)
- **Default task**: Which template runs automatically on paste
- **Hotkey configuration**: Customize global hotkey
- **Debug logging**: Enabled by default, can be disabled (logs full requests/responses locally)
- **Clear logs**: Option to clear debug logs
- **Error log**: View history of errors with details

### 9. Error Handling
- **Display**: Toast notification in corner of the screen
- **Content**: Error message with as much detail as possible
- **Color**: Distinct color (e.g., red/orange) to stand out
- **Persistence**: Errors are logged and viewable in Settings > Error Log
- **Non-destructive**: Errors never overwrite user's text or instructions

## User Workflows

### Primary Workflow (Desktop) - Simple Template
1. User selects text in any application
2. Presses global hotkey
3. App opens with:
   - Selected text auto-fills the reserved `{{input}}` variable
   - Default task automatically running
   - Diff displayed when processing completes
4. User reviews inline diff
5. Optional: User refines further with additional instructions
6. User clicks "Copy result"
7. Improved text is in clipboard, ready to paste

### Primary Workflow (Desktop) - Template with Variables
1. User selects text in any application
2. Presses global hotkey
3. App opens with selected text auto-filling `{{input}}`
4. User selects a template with additional variables (e.g., "Email")
5. User clicks "Run"
6. Modal appears with input fields for non-reserved variables:
   - `original_email`: [text area]
   - (Note: `{{input}}` is already filled from clipboard, not shown in modal)
7. User fills in variables and confirms
8. LLM processes the complete prompt
9. Diff displayed when processing completes
10. User reviews, optionally refines, copies result

### Mobile Workflow (iOS)
1. User selects text (e.g., in email app)
2. Uses share sheet to send to Better Writing app
3. App opens with default task running
4. User reviews diff (optimized for small screen)
5. User copies result back
6. User pastes in original app

### Refinement Workflow
1. User reviews initial improvement
2. Clicks "Refine further..." button
3. Input field appears inline
4. User types additional instruction (e.g., "Make it more formal")
5. User clicks "Run"
6. New diff is displayed against accepted baseline
7. Repeat as needed

## UI/UX Design

### Layout

```
┌──────────────────────────────────────────────────────┐
│ Better Writing              [Task: Simple ▼]  [⚙️]   │
├──────────────────────────────────────────────────────┤
│                                                      │
│   Your text with inline diff displayed               │
│   Example: The quick brown fox jumps over the       │
│   lazy dog. → The quick brown fox jumped over the   │
│   lazy dog.                                          │
│                                                      │
│   (deletions in red strikethrough, additions green)  │
│                                                      │
├──────────────────────────────────────────────────────┤
│ [✓ Accept all]  [📋 Copy result]  [↻ Refine...]     │
└──────────────────────────────────────────────────────┘
                                        ┌─────────────┐
                                        │ Toast error │
                                        │ message here│
                                        └─────────────┘
```

### Variable Input Modal
When a template with variables is run:
```
┌──────────────────────────────────────────────────────┐
│ Professional Email                              [✕]  │
├──────────────────────────────────────────────────────┤
│                                                      │
│ Original Email:                                      │
│ ┌──────────────────────────────────────────────────┐ │
│ │                                                  │ │
│ │ (paste the email you're responding to)           │ │
│ │                                                  │ │
│ └──────────────────────────────────────────────────┘ │
│                                                      │
│ Draft Response:                                      │
│ ┌──────────────────────────────────────────────────┐ │
│ │                                                  │ │
│ │ (your draft, pre-filled from clipboard)          │ │
│ │                                                  │ │
│ └──────────────────────────────────────────────────┘ │
│                                                      │
│                              [Cancel]  [Run ↵]       │
└──────────────────────────────────────────────────────┘
```

### Design Principles
- **Clean and minimal**: Only show controls when needed
- **Diff-first**: The comparison is the primary UI element
- **Fast workflow**: Minimize clicks from paste to copy
- **Keyboard-friendly**: Support keyboard shortcuts for all actions
- **Mobile-optimized**: Simplified UI for iOS with essential features
- **Non-destructive errors**: Never lose user input due to errors

### Additional UI Elements
- Task template selector (dropdown, top of window)
- Settings gear icon (top right)
- Model selector (in settings, not prominent in main UI)

## Future Enhancements / Roadmap

### Phase 2
- **Granular accept/reject**: Accept or reject individual changes
- **Version history**: Access to previous versions, undo/redo
- **Custom task creation UI**: In-app editor for creating templates (currently file-based)
- **Context library**: Store and reference example texts for style matching
- **Explanation mode**: LLM explains why changes were made

### Phase 3
- **Learning insights**: Track common mistakes and suggest improvements
- **Collaborative editing**: Share tasks and templates
- **Browser extension**: Direct integration with web applications
- **Advanced diff options**: Side-by-side view, word-level vs character-level toggle
- **Batch processing**: Process multiple texts with same task

### Lower Priority
- **Full version history**: Timeline of all changes with ability to restore
- **Analytics**: Track usage patterns and improvement areas
- **Integration APIs**: Connect with other writing tools
- **Template sharing/export**: Share templates with others

## Platform-Specific Considerations

### Desktop (macOS)
- **Full feature set**: All core features available
- **Global hotkey**: System-level shortcut (Tauri global shortcut API)
- **Native window management**: Quick show/hide behavior
- **Clipboard integration**: Seamless copy/paste workflow

### Mobile (iOS)
- **Streamlined feature set**: Focus on quick corrections
- **Share sheet integration**: Text sharing from other apps
- **Simplified UI**: Optimized for smaller screens
- **Essential features only**:
  - Default task processing
  - Basic diff view
  - Copy result
  - Task selection (simple templates only, no variable modals in v1)
- **Nice to have**: Keyboard extension for system-wide access

## Tech Stack

### Frontend
- **Leptos**: Rust-based reactive UI framework (all-Rust stack)
- **Tailwind CSS**: Utility-first styling

### Backend
- **Rust**: Core logic and LLM integration
- **Key crates**:
  - **genai**: Multi-provider LLM abstraction (OpenAI, Anthropic, Google, Ollama)
  - **tera**: Jinja2-like templating engine
  - **similar**: Character-level diff algorithm
  - **serde**: Serialization

### Platform
- **Tauri**: Native desktop and mobile app framework
- **Initial targets**: macOS and iOS
- **Future**: Windows, Linux, Android

### LLM Integration
Support for multiple providers:
- **Ollama**: Local model support via REST API
- **OpenAI-compatible endpoints**: Generic OpenAI API compatibility
- **Anthropic**: Claude models via Anthropic API
- **Google**: Gemini models via Google AI API

### File Storage
- **Default templates**: `<app-bundle>/templates/` (shipped with app)
- **User templates**: `<user-data-dir>/better-writing/templates/` (persists across updates)
- **Settings**: `<user-data-dir>/better-writing/config.json`
- **Error log**: `<user-data-dir>/better-writing/error.log`
- **Debug log**: `<user-data-dir>/better-writing/debug.log` (full request/response logs, opt-out)

## Open Questions

### Resolved
- ~~Diff algorithm selection~~ → `similar` crate for character-level diffs
- ~~Template shareability~~ → Lower priority roadmap item
- ~~Offline mode~~ → No special handling; Ollama models auto-discovered in settings; cloud providers fail gracefully
- ~~Long text handling~~ → Skip token estimation for v1; let API errors surface naturally
- ~~Spell checker fallback~~ → No fallback; app requires LLM configuration
- ~~Privacy/debugging~~ → Debug logging ON by default (opt-out); full request/response logs stored locally
- ~~Template input handling~~ → Use Tera (Jinja2-like) templating; `{{input}}` is a reserved variable auto-filled from clipboard
- ~~Frontend framework~~ → Leptos (all-Rust stack) instead of Svelte 5
- ~~LLM provider abstraction~~ → Use `genai` crate (multi-provider support)
- ~~Template management~~ → In-app CRUD for user templates
- ~~Streaming~~ → No streaming for v1; wait for full response

### Still Open
None - ready to proceed to Phase 3 (Implementation Planning)
