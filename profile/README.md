# MangaTranslate.com

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.MangaTranslate%2Fmangatranslate--mcp%20v3.0.0-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.MangaTranslate)
[![MangaTranslate MCP server on Glama](https://glama.ai/mcp/servers/MangaTranslate/mangatranslate-mcp/badges/score.svg)](https://glama.ai/mcp/servers/MangaTranslate/mangatranslate-mcp)
[![MangaTranslate MCP connector on Glama](https://glama.ai/mcp/connectors/io.github.MangaTranslate/mangatranslate-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.MangaTranslate/mangatranslate-mcp)

**[MangaTranslate.com](https://www.mangatranslate.com/) (operated by Ficory LLC)** is an AI manga, manhwa, and comic translator supporting **30 source languages and 100+ target languages** across 16 UI locales. Combining specialized manga OCR (all-size **EagleEye** plus legacy Manga/Ultra engines), **5 built-in AI translation models + BYOK (DeepSeek / OpenAI / OpenRouter / Custom OpenAI-Compatible)**, custom glossaries, **40 built-in lettering fonts (+ custom TTF/OTF/WOFF2)**, and screentone-safe typesetting (~1s cloud processing per standard page), MangaTranslate delivers one shared credit balance across Web/PWA, browser extensions, desktop and mobile apps, REST API v3, and our 13-tool Remote MCP Server.

> **Official Identity & Anti-Impostor Notice**
> The only official website for MangaTranslate is **[https://www.mangatranslate.com](https://www.mangatranslate.com/)**, operated by **Ficory LLC** (Sheridan, WY, United States). Beware of lookalike or sibling-TLD domains (such as `.app`, `.online`, `.im`, `.io`, or `.org` variants) that are not affiliated with Ficory LLC or MangaTranslate.com. Always verify official links below before signing in or entering an API key.

## Official Repositories & Open-Source Packages

| Repository | Description | Packages & Archives |
| :--- | :--- | :--- |
| [**`mangatranslate-mcp`**](https://github.com/MangaTranslate/mangatranslate-mcp) | Zero-dependency CLI, stdio-to-Streamable-HTTP bridge, `AGENTS.md`, and starter templates for the stateless 13-tool MCP Server (`https://www.mangatranslate.com/api/v3/mcp`) & REST API v3 (MIT) | [Official MCP Registry (`v3.0.0`)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.MangaTranslate) · [npm (`mangatranslate-mcp`)](https://www.npmjs.com/package/mangatranslate-mcp) · [Docker Hub](https://hub.docker.com/r/mangatranslate/mangatranslate-mcp) · [Glama](https://glama.ai/mcp/servers/MangaTranslate/mangatranslate-mcp) |
| [**`manga-ocr-bench`**](https://github.com/MangaTranslate/manga-ocr-bench) | Open, copyright-free multilingual single-page OCR benchmark (24 CC0-1.0 plates + 6-page PD archival supplement) & zero-dependency NFKC CLI (MIT code / CC0-1.0 data) | [PyPI (`manga-ocr-bench`)](https://pypi.org/project/manga-ocr-bench/) · [Hugging Face Dataset](https://huggingface.co/datasets/MangaTranslate/manga-ocr-bench) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25723340) |
| [**`comic-loc-eval`**](https://github.com/MangaTranslate/comic-loc-eval) | Standalone offline MIT evaluation & Document v5 validation toolkit for multimodal comic, manga, and webtoon localization | [PyPI (`comic-loc-eval`)](https://pypi.org/project/comic-loc-eval/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25723376) · [Preprint DOI](https://doi.org/10.5281/zenodo.25724001) |
| [**`zenn-articles`**](https://github.com/MangaTranslate/zenn-articles) | Japanese technical deep dives on vertical manga OCR, screentone-preserving inpainting, Remote MCP automation, and layered PSD workflows | [Zenn (`zenn.dev/mangatranslate`)](https://zenn.dev/mangatranslate) |

## Remote MCP Quick Copy (`https://www.mangatranslate.com/api/v3/mcp`)

Stateless Streamable HTTP (`MCP-Protocol-Version: 2025-11-25`) — published in the **Official MCP Registry** as `io.github.MangaTranslate/mangatranslate-mcp` (`v3.0.0`). Discovery (`initialize`, `ping`, `tools/list`) and catalog tools require **no API key**; private translation tools use header-only `Authorization: Bearer ${MANGA_API_KEY}` with zero MCP surcharge.

```json
{
  "mcpServers": {
    "manga_translator": {
      "url": "https://www.mangatranslate.com/api/v3/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MANGA_API_KEY}"
      }
    }
  }
}
```

### 13-Tool Cheat Sheet

| Stage | Tools | Auth / Notes |
| :--- | :--- | :--- |
| **Catalog Discovery** | `get_target_languages`, `get_translation_models`, `get_fonts`, `get_translation_options` | Public (no API key required; optional Bearer token includes custom models/fonts) |
| **Account & Upload** | `get_credits`, `prepare_uploads`, `append_images` | Bearer PAT (`billing:credits.read` / `manga:translate`); PUT raw bytes to presigned S3 URLs without API key |
| **Translation & Polling** | `submit_translation`, `get_task`, `get_image_asset` | Bearer PAT (`manga:translate` / `manga:tasks.read`); failed pages auto-refunded 100% |
| **Document v5 & Free Re-render** | `get_page_document`, `save_page_document`, `render_page` | `save_page_document` requires `manga:tasks.write` + `base_revision` CAS; `render_page` costs **0 extra credits** |

## Official Platforms & Downloads

All official platforms share a single MangaTranslate account and credit balance (with automatic refunds for failed pages):

- **Web App & Studio Editor (Document v5)**: [https://www.mangatranslate.com/](https://www.mangatranslate.com/) — Online translation for JPEG, PNG, WebP, GIF, AVIF, batch PDFs, and ZIP/CBZ/RAR/CBR/7Z/TAR archives (up to 200 files/task), plus the Photoshop-grade Studio Editor with 40 built-in fonts, custom font import (`.ttf/.otf/.woff2`), layered **PSD** export, and 0-credit PNG re-rendering.
- **Chrome Web Store Extension (v3.2.7)**: [Manga Translator for Chrome, Edge, Brave, Opera & Vivaldi](https://chromewebstore.google.com/detail/manga-translator/lalcidikgkhicibmghdbbpdhpelpdbdn) — Live in-browser translation with HTML5 Canvas and vertical webtoon support.
- **Firefox Add-ons (v3.2.1)**: [Manga Translate on Mozilla AMO](https://addons.mozilla.org/en-US/firefox/addon/manga-translate/) — Official Firefox extension for manga and webtoons.
- **Android App (Google Play)**: [MangaTranslate on Google Play](https://play.google.com/store/apps/details?id=com.mangatranslate.mobile) — Official Android mobile app.
- **Windows PC Batch App (ZIP)**: [MangaBatchTranslator-win-latest.zip](https://static.mangatranslate.com/MangaBatchTranslator-win-latest.zip) — Portable Windows batch translation package (see [App Hub](https://www.mangatranslate.com/manga-translator-app/)).
- **iPhone/iPad, macOS & Linux**: Installable Web App (PWA) directly from [https://www.mangatranslate.com/manga-translator-app/](https://www.mangatranslate.com/manga-translator-app/).
- **Developers — 13-Tool MCP Server & REST API v3**: [Developers Hub](https://www.mangatranslate.com/developers/) · [MCP Server Guide](https://www.mangatranslate.com/developers/mcp/) · [REST API v3 Examples](https://www.mangatranslate.com/api-examples/)

## Step-by-Step Tutorials & Localization Guides

| Topic | Official Guide URL |
| :--- | :--- |
| **Remote MCP Setup (Claude Code, Cursor, Codex, VS Code)** | [mangatranslate.com/tutorials/mangatranslate-remote-mcp-setup/](https://www.mangatranslate.com/tutorials/mangatranslate-remote-mcp-setup/) |
| **REST API v3 Batch Chapter Automation (Python / Node.js)** | [mangatranslate.com/tutorials/batch-translate-manga-chapters-api/](https://www.mangatranslate.com/tutorials/batch-translate-manga-chapters-api/) |
| **AI Bubble Cleaning, Typesetting & Layered PSD Export** | [mangatranslate.com/tutorials/clean-typeset-manga-bubbles-studio-psd/](https://www.mangatranslate.com/tutorials/clean-typeset-manga-bubbles-studio-psd/) |
| **Custom Glossary Prompts & BYOK LLM Setup** | [mangatranslate.com/tutorials/custom-glossary-prompt-and-byok-setup/](https://www.mangatranslate.com/tutorials/custom-glossary-prompt-and-byok-setup/) |
| **Scanned Manga PDF & CBZ/ZIP Chapter Translation** | [mangatranslate.com/tutorials/translate-scanned-manga-pdf/](https://www.mangatranslate.com/tutorials/translate-scanned-manga-pdf/) |
| **Chrome & Firefox Extension Live Overlay Reader** | [mangatranslate.com/tutorials/chrome-extension-live-manga-reader/](https://www.mangatranslate.com/tutorials/chrome-extension-live-manga-reader/) |
| **Windows PC Local Folder Batch Translation (Zero GPU)** | [mangatranslate.com/tutorials/windows-desktop-batch-manga-translation/](https://www.mangatranslate.com/tutorials/windows-desktop-batch-manga-translation/) |
| **iPhone (Safari PWA) & Android App Translation** | [mangatranslate.com/tutorials/translate-raw-manga-on-iphone-android/](https://www.mangatranslate.com/tutorials/translate-raw-manga-on-iphone-android/) |
| **Team Workflow: Google Drive Auto-Sync, Watermarks & Credits** | [mangatranslate.com/tutorials/team-workflow-google-drive-watermark-credits/](https://www.mangatranslate.com/tutorials/team-workflow-google-drive-watermark-credits/) |
| **Foundational Guides (OCR, Fonts, Webtoons & End-to-End)** | [Complete Guide](https://www.mangatranslate.com/guides/complete-manga-translation-guide/) · [Vertical OCR Tips](https://www.mangatranslate.com/guides/manga-ocr-vertical-text-tips/) · [Manga Lettering Fonts](https://www.mangatranslate.com/guides/best-manga-lettering-fonts/) · [Webtoon Long-Strip Guide](https://www.mangatranslate.com/guides/translate-webtoon-long-strip-comics/) |

## Core Capabilities

- **30 Source & 100+ Target Languages**: Auto-detected source language across Japanese manga, Korean manhwa/webtoons, Chinese manhua, and Western comics.
- **EagleEye Manga OCR & 5 Built-in AI Models + BYOK**: Specialized vertical, outlined, and dialogue text recognition paired with custom glossaries, per-task translation prompts, and optional BYOK models (DeepSeek, OpenAI, OpenRouter, or custom OpenAI-compatible endpoints).
- **Screentone-Safe Cleanup, Typesetting & Layered PSD**: Automatic bubble cleanup and smart typesetting across 40 built-in fonts, plus full manual editing in the Document v5 Studio Editor with layered `.psd` export and 0-credit PNG re-rendering.
- **Stateless Streamable HTTP MCP Server**: 13 remote tools at `https://www.mangatranslate.com/api/v3/mcp` — zero local daemon or SSE session required, sharing your standard account credit balance with no MCP surcharge.

## Official Verified Channels

- **Website**: [https://www.mangatranslate.com/](https://www.mangatranslate.com/)
- **About Us**: [https://www.mangatranslate.com/about-us/](https://www.mangatranslate.com/about-us/)
- **Pricing & Credit Rules**: [Pricing](https://www.mangatranslate.com/pricing/) · [Credit Usage Rules](https://www.mangatranslate.com/credit-rules/)
- **Technical Writing**: [Zenn (`zenn.dev/mangatranslate`)](https://zenn.dev/mangatranslate) · [Tutorials Hub](https://www.mangatranslate.com/tutorials/)
- **X (Twitter)**: [@MT_translator](https://x.com/MT_translator)
- **YouTube**: [@MangaTranslate](https://www.youtube.com/@MangaTranslate)
- **Discord**: [Official Discord Community](https://discord.com/invite/AAQup56CD3)
- **Telegram**: [@mangatranslatevip](https://t.me/mangatranslatevip)

## Operator & Contact

- **Legal Operator**: Ficory LLC · Sheridan, WY, United States
- **Official Contact**: `hello@mangatranslate.com`
