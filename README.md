# BitDiamond Email Pack (v2 Illustrated)

This pack contains:
- HTML + TEXT transactional email templates (v2 style)
- Shared partials (for future templating engines)
- SVG illustrations (hero banner, divider, icons)
- manifest.json for Codex/LLM scaffolding

## Quick setup
1) Host assets on your CDN (recommended):
   - assets/diamond.png
   - assets/hero.svg (or export to PNG if you prefer)
   - assets/divider.svg

2) Replace these placeholders in each template:
   - {{logo_url}}
   - {{hero_url}}
   - {{divider_url}}

3) Render variables server-side:
   - {{username}}, {{amount}}, {{currency}}, {{chain}}, {{tx_address}}, {{tx_hash}}, etc.

## Folder layout
- templates/    -> final HTML + TEXT per template
- partials/     -> reusable blocks (shell/title/receipt/cta)
- assets/       -> illustrations + logo

## Notes
- Many email clients block external images by default; the templates still work without images.
- For best deliverability, keep email copy concise and avoid heavy image-only layouts.
