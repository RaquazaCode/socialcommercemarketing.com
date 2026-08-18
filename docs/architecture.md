# Social Commerce Marketing — foundation map

## Decisions for this phase

1. **Cloudflare Pages** is the right first host: static delivery is fast, inexpensive, and Git-deployable. Keep dynamic behavior in small Pages Functions or Workers only when a real requirement appears.
2. **Cloudflare DNS** should become authoritative after the Squarespace site is ready to be replaced. Preserve email records if Squarespace is not the mail provider. Do not change nameservers until the exact DNS inventory and rollback plan are captured.
3. **Canonical host:** redirect `www` to the apex and force HTTPS. Use one canonical URL in every page and sitemap.
4. **Repository:** keep GitHub as the durable source-of-truth mirror for Cursor Origin Codebase. The Origin Codebase connection should consume the same repository, not become a second divergent publishing source.
5. **Content model:** articles, platform pages, playbooks, and glossary entries should become typed Markdown/MDX collections in the next phase. This keeps scheduled content inspectable, reviewable, and portable.

## Proposed navigation

- Briefing: timely analysis and field notes.
- Platforms: TikTok Shop, Instagram Shops, Pinterest, Snapchat, and future surfaces.
- Playbooks: operator guides organized by job-to-be-done.
- About: editorial point of view, newsletter, and contact.

## Routing and release path

`socialcommercemarketing.com` → Cloudflare DNS/proxy → Cloudflare Pages → static assets → optional Pages Functions for newsletter/search later.

GitHub `main` → Pages preview/deploy → production after a content/SEO release gate. Search Console and analytics are measurement systems, not deployment dependencies.

## Safety boundaries

Domain nameserver changes, DNS edits, GitHub remote creation, Cloudflare project creation, and production deployment are externally visible actions. They require live authentication and a recorded rollback path. The local foundation can be built and validated without any of those mutations.
