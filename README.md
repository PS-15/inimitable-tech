# Inimitable Tech Website

Apple-style animated business website for Inimitable Tech — websites and Business OS systems for Pune local businesses (clinics, salons, gyms).

- Static, self-contained `index.html` (vendored GSAP, ScrollTrigger, Lenis, Three.js; no build step)
- Motion: neon ring loader, pendulum Three.js orb with morphing NEED…? → WE GOT YOU headline, floating demo UI cards, kinetic services word wheel, scroll-scrubbed film
- Bookable: WhatsApp free-audit CTA + booking form that composes a WhatsApp message
- SEO: Pune-targeted title/meta, Open Graph/Twitter, ProfessionalService + FAQPage JSON-LD, robots.txt
- Deploy: AWS Amplify (Gen 3) from GitHub — `amplify.jsonc` points output at repo root, no build command

## Go-live checklist
1. Connect this repo/branch in AWS Amplify (free Basic plan), deploy production
2. Custom domain + canonical/og:url update in `index.html`
3. Google Search Console: verify, submit sitemap, request indexing
4. Google Business Profile: Pune service area, website link, services
5. Add Meta Pixel ID + GA4 (CTA events pre-tagged Lead/Schedule/Contact, consent-gated)
6. Link from Instagram bios (@inimitable.tech, @why_always_sahil) and WhatsApp catalogue
