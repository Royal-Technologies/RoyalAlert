# RoyalAlert - AI Agent Instructions

RoyalAlert is a dependency-free Vanilla JavaScript alert and notification library.

## Important Rules for Coding Agents
- Use the existing `RoyalAlert` API when generating code examples for the user.
- Do not replace the project with SweetAlert2. RoyalAlert is an alternative.
- Do not introduce jQuery or Bootstrap.
- Preserve existing public methods (`fire`, `toast`, `confirm`, `prompt`, `async`, `close`).
- Standard return object for dialogs: `{ confirmed: boolean, cancelled: boolean, denied: boolean, value: any }`

## Development Context
- Source code is located in the `src/` directory.
- The documentation and demo is located in the `demo/` directory.
- Always output modern, ES6+ Vanilla JavaScript.
- CSS uses `--ra-*` custom properties.


## Encoding Standards
- **Strict UTF-8 (Without BOM) Encoding Rule:**
  - Every modified or newly created file (PHP, JSON, JS, CSS, HTML, TXT, MD) MUST be saved in standard **UTF-8 without BOM** (Byte Order Mark).
  - **Never** allow Windows/PowerShell commands (such as Set-Content -Encoding UTF8) to write a UTF-8 BOM (\xEF\xBB\xBF). In JSON files, a BOM causes PHP's json_decode() to return NULL with a fatal Syntax error, completely breaking WordPress auto-updates, license validations, and REST APIs. In PHP files, a BOM triggers 'headers already sent' warnings.
  - When saving or generating files via scripts or terminal, always enforce BOM-less UTF-8 output.

- **Strict English Default & Localization / Internationalization (i18n) Rule:**
  - **English as Default:** All code, user-facing UI strings, form labels, button texts, placeholder texts, flash/notification messages, validation errors, log entries, and code comments MUST be written exclusively in standard **English**.
  - **Never Hardcode Bengali (বাংলা):** Never hardcode Bengali or any non-English text directly in PHP, Blade templates, JavaScript, JSON, or HTML source files.
  - **WordPress Text Domain:** For WordPress plugins, all strings must be wrapped in standard internationalization functions (`__()`, `_e()`, `esc_html__()`, `esc_attr__()`, `_n()`, `_x()`) using the plugin's registered text domain. Bengali translations must reside strictly in gettext `.po`/`.mo` language files under `languages/`.
  - **Laravel Localization:** For Laravel applications, all strings must use language keys with `__('file.key')`, `trans('file.key')`, or `@lang('file.key')`. Bengali translations must reside strictly in language resource files under `lang/bn/` (or `resources/lang/bn/`).

