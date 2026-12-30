# B2B Contact, WhatsApp Business & LATAM/EU Tax ID Extractor (MCP-Ready)

Fast, zero-browser async **B2B Lead Enrichment Actor** built on `httpx` + `BeautifulSoup4` for sales automation (`n8n`, `Make`, `Clay`, `Zapier`) and **AI Agents via Model Context Protocol (`apify-mcp-server`) & Agensi.io Skills**.

**Pay-Per-Event Pricing ($2.80 / 1,000 enriched domains):** Dead, parked, or contact-less websites cost **$0** when `onlyChargeOnMatch` is enabled (default). No flat `actor-start` fee.

## Key Capabilities

- **Cloudflare & Anti-Bot Email Recovery:** Decodes `data-cfemail` and `/cdn-cgi/l/email-protection` XOR hashes automatically without headless browser overhead. Also recovers `[at]` / `[arroba]` obfuscations and filters out `.png`/`.webp`/`noreply`/`sentry` noise.
- **WhatsApp Business & Chat Widget Discovery:** Extracts direct commercial WhatsApp numbers from `wa.me/`, `api.whatsapp.com`, `whatsapp://send`, and popular WordPress/Shopify chat widgets (`data-number`, `data-phone`, `data-wa`, Joinchat JSON).
- **Check-Digit Validated LATAM & EU Tax IDs:** Detects and mathematically validates check digits for:
  - **Argentina (`AR-CUIT`)**: AFIP mod-11 check digit
  - **Brazil (`BR-CNPJ`)**: Dual mod-11 check digits
  - **Chile (`CL-RUT`)**: Cyclic mod-11 (`0-9` / `K`)
  - **Colombia (`CO-NIT`)**: DIAN prime-weight mod-11
  - **Spain (`ES-NIF/CIF`)**: DNI/NIE mod-23 & CIF control char
  - **Mexico (`MX-RFC`)**: Structure + embedded date validation
  - **Europe (`EU-VAT`)**: Prefixed VAT IDs (`DE`, `FR`, `IT`, `NL`, `BE`, `PT`, `AT`, `ES`)
- **E-Commerce, Ads & CRM Tech Stack Detection:** Flags `Shopify`, `Tiendanube`, `WooCommerce`, `VTEX`, `MercadoShops`, `Meta Pixel`, `Google Tag Manager`, `GA4`, `TikTok Pixel`, `HubSpot`, `Calendly`, `Intercom`, `Kommo`, and `RD Station` as buying-intent signals.
- **Deterministic Lead Score (0–100):** Scores every domain by contact reachability, verified legal identity, social presence, and active marketing stack.
- **Multilingual Subpage Crawling & MCP Output:** Automatically inspects `/contact`, `/contacto`, `/nosotros`, `/aviso-legal`, `/fale-conosco`, `/impressum`, and `/about`, pushing clean dataset rows plus a compact `SUMMARY` object.

## Input Example

```json
{
  "domains": [
    "https://tiendanube.com",
    "example-industrial.es"
  ],
  "checkContactPages": true,
  "maxSubpagesPerDomain": 3,
  "onlyWithContacts": false,
  "onlyChargeOnMatch": true,
  "maxConcurrency": 8
}
```

## Output Dataset Example

```json
{
  "domain": "industrialmetal.es",
  "url": "https://www.industrialmetal.es/",
  "status": "ok",
  "company_name": "Industrial Metal S.L.",
  "title": "Industrial Metal S.L. | Fabricación B2B",
  "description": "Proveedor mayorista industrial en España y Argentina.",
  "emails": [
    "directorio@industrialmetal.es",
    "hola@industrialmetal.es",
    "ventas@industrialmetal.es"
  ],
  "whatsapp": [
    "+34600112233",
    "+5491145678901"
  ],
  "phones": [
    "+34 910 123 456"
  ],
  "tax_ids": [
    "AR-CUIT: 30-71234567-1",
    "ES-NIF/CIF: B12345674"
  ],
  "tax_ids_verified": [
    "AR-CUIT: 30-71234567-1",
    "ES-NIF/CIF: B12345674"
  ],
  "tech_stack": {
    "ecommerce": ["Tiendanube"],
    "cms": [],
    "ads_analytics": ["Meta Pixel", "Google Tag Manager"],
    "crm_chat": ["HubSpot"]
  },
  "lead_score": 100,
  "has_actionable_data": true,
  "linkedin": [
    "https://www.linkedin.com/company/industrial-metal-sl"
  ],
  "twitter_x": [
    "https://x.com/industrialmetal"
  ],
  "instagram": [],
  "facebook": [],
  "github": [],
  "pages_checked": 3
}
```

## Using with AI Agents (MCP & Agensi.io)

Connect this Actor directly to Claude Code, Codex, Cursor, or Google Antigravity via [Apify's MCP Server](https://docs.apify.com/platform/integrations/mcp) or package the included `agensi-skill/SKILL.md` on [Agensi.io](https://www.agensi.io/sell) to enrich company domains with verified emails, WhatsApp Business links, and validated LATAM/EU Tax IDs on demand.
