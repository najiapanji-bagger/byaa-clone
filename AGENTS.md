# AGENTS.md — Digital Karyalo

## Project Context
This repository is for Digital Karyalo, a premium digital invitation product under the Karyalo ecosystem.

Current focus:
- digital.karyalo.id
- /undangan catalog
- /admin operational panel
- template mapping
- Supabase + Cloudflare R2 integration

Do not focus on the parent Karyalo.ID homepage unless explicitly requested.

## Brand Direction
Digital Karyalo must use its own visual identity:
- premium
- elegant
- soft luxury
- modern
- warm
- clean
- not generic parent Karyalo style
- not a cheap wedding-template look
- not overly floral or crowded

Color palette:
- Deep Navy: #0B1D3A
- Champagne Gold: #D4AF37
- Soft Beige: #F3E6D0
- Coral Accent: #FF6B5E
- Ivory: #FFF9F2

Avoid dominant teal/green/purple.

## UX Direction for /undangan
/undangan should be a category-first premium showroom.

Default state:
- show hero
- show "Pilih Koleksi Tema"
- show large category cards with elegant invitation mockups
- do NOT immediately dump all templates

After category click:
- show templates only for selected category
- provide "Ganti Koleksi" or back to category selection
- template cards must include "Lihat Demo" and "Order"

If thumbnails are missing:
- do not show broken image
- do not show big K placeholder
- use elegant invitation mockup fallback with ivory paper, gold border, and premium feel

## Template Sources
There are two separate template sources:
- byaa-clone / html-byaa: templates from byaadigitall.com
- aadigital-themes / html-files: templates from aadigital.my.id

Do not mix provenance.
Keep source fields or comments clear when needed.

## Storage Architecture
Use separation of concerns:
- Dewaweb Node.js: app/code
- Supabase: database
- Cloudflare R2: files/assets
- Cloudflare: DNS/CDN/SSL
- Resend: email notification

Do not store large assets in Supabase.
Do not put business data in R2.
Do not commit secrets.

## R2 Folder Plan
karyalo-assets/
- templates/html/
- templates/thumbnails/
- templates/previews/
- audio/tema/
- audio/custom/
- orders/{order_number}/
- ornamen/

## Admin Scope
/admin should eventually include:
- Dashboard
- Orders
- Templates
- Assets
- Customers

Core flow:
customer picks template -> order enters admin -> Panji fills invitation data -> photos upload to R2 -> music selected -> preview -> generate final link -> status completed

## Coding Rules
- Do not commit node_modules
- Do not commit .next
- Do not commit .env or tokens
- Keep routes stable unless explicitly asked
- Prefer small targeted patches over rewriting everything
- Run npm run build or npm run lint when possible
