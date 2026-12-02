# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS (multiple plain `.html` pages, no build step), deployed on Netlify. Chosen by the user over Astro/Next.js so the partner can edit files directly. Implications to plan for: shared nav/footer and ES/EN strings are duplicated per page unless handled with a small vanilla-JS include/i18n script; images must ship as real files (the current site embeds them as base64 inside a ~625 KB `index.html`). Contact form currently posts through Formspree (`@formspree/ajax`); Netlify Forms is an available alternative.

## Users

**Primary audience (pending Santi's confirmation, branch `narrativa-cliente-ideal`):** owners and founders in Mexico of companies that already have revenue and want to grow, professionalize operations or raise capital. Strategy and management consulting is the front door. Capital structuring and Studio (building / professionalizing the business) join when the project needs them.

The site is no longer written for two equal audiences. An investor path is not on the public site (regulatory caution; do not re-add without Michael Greenblatt's confirmation with the CNBV).

## Product Purpose

Conjunction Ecosystems (CJE) is a senior-partner consulting firm in Mexico City, with complementary lines in capital structuring and in building or professionalizing a business already in motion. The site's job is to make a young firm read as institutional and trustworthy, and to make a qualified owner or founder recognize themselves as the client. Success: those clients reach out (`hi@cjecosystems.com` / contact form), and the partners can share the link without it looking amateur.

## Positioning

Headline in use on this branch: **"Estrategia para empresas que ya están en marcha."** Tagline: "Consultoría de socios para empresas que ya están en marcha."

Senior partners lead every project end to end, with a network of specialists that activates only when needed — instead of the partner → manager → senior → analysts pyramid. Consulting is first. Capital structuring and Studio (building / professionalizing the business; not "from idea") join when they add value. Fees are set case by case (fee, shared profits, equity, or a mix); the firm does not bill by the hour.

Do not use "incubator / from idea" as public entry copy, and do not mention AI literally in new copy until Gustavo agrees a concrete example. The visual orbit in the model diagram no longer carries an "IA" label; the ring itself is unchanged, pending that decision.

Historical note: the original partner brief asked to "fuse the AI era with consulting." That remains an open wording decision, not current home copy.

## Operating Context

- Bilingual site, ES (primary, Mexican Spanish, "tú") and EN.
- Visitors arrive mostly from direct referral (partner sharing the link, LinkedIn).
- Investment offers and investor CTAs stay off the site until Michael Greenblatt confirms the position with the CNBV.
- A client/partner platform was removed from the public site and should not be re-announced as *coming soon* without a new decision.

## Capabilities and Constraints

- Structure moves from a one-page site to a **home + internal pages** (Mission & Vision, Services, Projects, Team, Contact, and others below). Internal pages are to be developed after the home is resolved.
- **Los Especialistas**: the current accordion opens repeatedly/unexpectedly (bug to fix), and its description copy must be rewritten.
- Home needs a consulting-style image or video hero.
- **Open decisions — ask Gustavo, do not design until defined:**
  - "**Laboraz**" — named in the partner's notes as a destination page from the home; meaning unknown (possibly a transcription error).
  - "**CPC**" section — concept not defined yet; it is confirmed it will include video.
- Investment/equity participation via the site is **not** live; must remain labeled as coming soon.
- Terminology: Conjunction Ecosystems / CJE; Strategy, Capital, Studio; "red de especialistas"; "socio"; "fee de mantenimiento"; "equity compartido".

## Brand Commitments

- Name: Conjunction Ecosystems, short form CJE; existing logo mark at `https://cjecosystems.com/logo.png`, OG image at `/og-image.png`.
- Footer line in use: "Redes. Inteligencia. Transformación total."
- Voice: direct, confident, anti-bureaucratic consulting; addresses the reader as "tú".
- **Do not name other firms in claims.** The current headline "El rigor de McKinsey. La velocidad de un founder." is to be rewritten without referencing McKinsey or any other brand, keeping the idea (big-firm rigor + founder speed).
- Reference sites named by the user (EY, Globant, Consultatio, McKinsey) signal the level of professionalism wanted; they are not to be imitated or cited.
- **Binding brand system (2026-09-29):** `Conjunction-Ecosystems-Web-Brand-Design.md` (extracted from `Conjunction_Ecosystems_Concept.pptx`) is the brand authority: Ivory Linen / Graphite / Forest / Old Rose / Antique Gold, Archivo, open two-tone "C" ring mark, 60/30/10 composition, no pure black/white, no dark fills. It supersedes the navy/marigold palette of the first home build (2026-09-24). The user notes the spec may be slightly off in places; treat it as close guidance and flag conflicts.
- Imagery: corporate city photography is liked, recalibrated brighter (2026-09-29).
- **Standing preference (2026-09-24):** the user chose the consulting category standard over unconventional visual worlds. EY, Globant, Consultatio and McKinsey set the craft bar; conventions are to be executed at full quality, not subverted.
- Avoid AI/sci-fi imagery (robots, neural networks, particles, glow).

## Evidence on Hand

All from the current live site (`cjecosystems.com`); reuse, do not embellish.

- **Partners:** Gustavo Reboredo (MSc Digital Project Management & Consulting, ESCP; ex IDOM Consulting), Sebastián Tena (CEO ePlata México; 10+ yrs financial services & corporate law), Michael Greenblatt (founder Kitsune Law; ~10 yrs corporate/venture law & VC). LinkedIn URLs exist for all three.
- **Specialist network — people:** Aaron Berneking (Strategy & Insights, Ipsos Strategy3), Alex Johnson (network/cloud & AI/ML; co-founded Turnstyle Solutions, acquired by Yelp 2018 for $20M USD), Patricia Montes Canul (Product Design & Strategy), Megha Kraft (Creative Direction; Nike, Ulta Beauty, Team USA, WNBA). Nationality fields are "A confirmar".
- **Specialist network — companies:** Concourse (AI for corporate finance), zenda. (growth/paid media agency), The Creative Hotline (Venice, CA).
- **Projects:** Estudio Carroll + anchor project ROCCA (Puerto Escondido; 14 units, 11 available, 65–192 m², delivery Jun 2028; press: ArchDaily, Architectural Record, Designboom, Arquine), Bamboo Global (private chef, Tulum → CDMX, ~$1,000 USD avg ticket), Tropical Trash (surf/recycling brand, 10% of sales funds recycling, with Comunidad NIT), Live-Act (cashless events app redesign, CDMX).
- **Extracted assets** (from the live site, 2026-09-24) in `legacy/assets/`: `brand/cje-mark.svg` (two-arc mark, legacy colors), `team/*.jpg` (7 portraits, 320×320), `projects/` (4 project logos; ROCCA renders 480px wide; Live-Act app screens 340px wide; 2 Tropical Trash photos 760px from tropicaltrash.co). All are low resolution: usable for avatars/thumbnails, **not** for full-bleed heroes. `logo.png`, `og-image.png` and favicons referenced by the live site return 404; higher-resolution originals must come from Gustavo or the project owners.
- ROCCA investor figures on the current site (+8% annual appreciation, 25–40% occupancy, 4–5 yr ROI) are projections; any reuse must be labeled as estimates.
- **Absent — must not be fabricated:** client testimonials, client logos beyond the named network/projects, firm-level metrics (projects delivered, capital deployed, years), office addresses, phone, social media accounts ("Redes sociales — próximamente"), consulting imagery or video of the team, the platform itself.

## Product Principles

1. **Institutional trust for a young firm.** Every page must read as a serious firm; credibility comes from the partners, the network and real projects, never from invented scale.
2. **Show the model, not just the services.** The AI + senior partner + on-demand network + equity alignment is the differentiator; it should be understood in seconds.
3. **One door.** The site speaks first to owners and founders of companies already in operation. Do not reopen an investor door without legal confirmation.
4. **Honest about what's next.** Platform and investment features are announced as upcoming, clearly; undefined sections (CPC, Laboraz) wait for the partner's definition.
5. **Editable by the owner.** Plain files, no build tooling, content structured so non-developers can update bios, projects and translations.

## Accessibility & Inclusion

Bilingual ES/EN parity is required for all content. The current site already honors `prefers-reduced-motion` and visible focus states; keep both, including for any hero video.

## Partner update (2026-09-30, brief from Gustavo)

- **Headline:** "Estrategia para el mundo que viene." replaces "Consultoría estratégica para la era de la IA."
- **Copy rule:** do not mention AI literally in any new copy. Existing mentions (mechanism step C, the diagram's "IA" orbit, "potenciados por IA" in the hero overlay and meta description) were left in place and flagged to the partner.
- **Plural:** "socios sénior", never "un socio senior".
- **Exact line:** "No armamos un equipo de consultoría. Armamos el proyecto que tú necesitas."
- **Commercial model:** no longer stated as always fee + shared equity. It is assessed case by case: shared profits + fee, only fee, fee + equity, or only equity, depending on how each project fits the ecosystem. Do not write "shared equity" / "equity compartido".
- **Projects:** shown as a card grid (name, sector, location, CJE line, status) with one expandable detail open at a time. Five projects: ROCCA (Conjunction Strategy), B•Joung Hair Studio (Conjunction Strategy, in progress; Instagram and AgendaPro booking links), Bamboo Global, Tropical Trash and Live-Act. The sectors for the last three were inferred and their CJE line is undefined.
- **Pending material (published in a neutral form):** partner photos (initials shown), the team lead paragraph (hidden), the B•Joung vector logo (name set in type on ivory, never its violet-cyan gradient) and 2–3 B•Joung salon photos (gallery hidden).

## External review applied (2026-11-12)

An outside reviewer with a VC background sent feedback to Gustavo. Santiago approved acting on the items that need no new information:

- **Consulting leads.** "Qué hacemos" now reads "Consultoría al centro. Capital e incubación cuando suman." Strategy carries its deliverables, and Capital and Studio are complementary lines.
- **Capital line:** "Conjunction Capital — Estructura de capital", meaning helping projects structure and raise capital. Never call it "venture capital" and never imply CJE's own money or check sizes.
- **Regulatory caution:** removed the investor call-to-action, the "invest in a project" form option and ROCCA's sales data (units, availability, sizes, delivery date) until Michael Greenblatt confirms the position with the CNBV. Do not re-add investment offers without that confirmation.
- **Removed:** the "Próximamente" platform section, and the mission, vision and values section. Nosotros is now one purpose sentence, with no Gen Z/millennial framing.
- **Single tagline:** "El rigor de una firma grande, a la velocidad de un founder." in the page title, the social preview and the footer. The hero H1 stays "Estrategia para el mundo que viene."
- **Collaboration models in Spanish:** Utilidades compartidas + fee · Solo fee · Fee + equity · Solo equity.

**Open items that need data from Gustavo, never to be invented:**
- how much time each partner gives a project, given that Sebastián runs ePlata and Michael runs Kitsune Law;
- one concrete example of what AI does in an engagement, which conflicts with the earlier "no literal AI" rule, so align it with Gustavo first;
- one finished project with a result metric.


## Partner decks read (2026-11-12)

Source: two internal decks, "Partner Briefing · Nov 12, 2026" and "Investor Presentation v9". Both are marked confidential and are git-ignored (`*.pptx`). Only the facts below were taken to the site.

**Applied to the site:**
- **Five partners.** Patricio Heftye joins as Partner & Chief of Staff (ex IDOM, M&A and strategy; runs delivery and operations). Gustavo is Founding & Managing Partner. Hamish's surname is confirmed as Fraser.
- **Partner dedication** (closes the reviewer's open item): Gustavo and Patricio lead every project full-time; Sebastián, Michael and Hamish join on finance, law and growth. This is now the team lead paragraph.
- **Sebastián Tena:** built ePlata over ten years and exited in 2025; now CEO of Mexas Wallet. He is no longer CEO of ePlata.
- **CJE line per project:** ROCCA and B•Joung are Strategy; Tropical Trash, Live-Act and Bamboo Global are Studio. Hype Productions is not in the decks, so its line stays undefined.
- **Strategy deliverables** follow the decks' service menu. Capital lists structuring and valuation, round execution and investor relations.
- **Location:** Mexico City. The decks give an office address (Av. Coyoacán 1120); it is not published until Gustavo confirms.

**Do not publish (confidential or regulated):**
- CJE's own round, valuation, cap table, projections and partner compensation.
- The fund-placement mandate and its prospect list; "investor matching" and "fund placement" as services, pending Michael's regulatory check.
- Raise amounts and terms of client projects (LENGUA, Casa Pickle, TT Water) and ROCCA unit data.
- Accounts not yet on the site: LENGUA, Casa Pickle, Noonrise, BESS Puebla. Add them only with Gustavo's go-ahead and without raise data.

**Still open:**
- CJE has not billed a project yet, so there is no finished project with a result metric. Never present open accounts as results.
- AI wording: the investor deck says "senior partners + AI"; the partner briefing drops AI from the line descriptions and says technology only keeps the firm agile. The site's AI mentions are unchanged.
- Hamish's years as a diplomat differ between sources (seven in the deck, "nearly a decade" in his LinkedIn text), so the site now says "former Australian diplomat" with no number.
- Patricio's LinkedIn URL. A "fees + revenue share" and "revenue share only" model exists in the decks; the site keeps Gustavo's four collaboration models.
- A possible fourth line (modernizing established companies) is under evaluation; not on the site.

## Narrative pass (2026-11-27, branch `narrativa-cliente-ideal`)

Source: `/workspace/conjunction/propuesta-narrativa.md`. Applied on a local branch only; not pushed, no PR, not in production. Pending Santi's (and, where noted, Gustavo's) approval:

1. Confirm ideal client A (owners/founders in Mexico who already have revenue).
2. Confirm the headline, or choose the more direct alternative.
3. Confirm retiring "incubator / from idea" from Studio's public copy, and the form label change.
4. Confirm keeping AI out of new copy until a concrete example is agreed.

Home order is now: hero → who it's for → what we do → how we work → team → purpose line → contact.

## Projects removed from the public site (2026-12-02, branch `narrativa-cliente-ideal`)

Gustavo asked Santi to take the projects CJE has worked on off cjecosystems.com. Applied on this local branch only; not pushed, no PR.

Removed from the published `site/`: the `#proyectos` section and its cards, nav and footer links, i18n strings, project CSS/JS, and all files in `site/assets/img/projects/` (ROCCA, B•Joung Hair Studio, Hype Productions, Bamboo Global, Tropical Trash, Live-Act, plus Estudio Carroll assets). The Studio panel no longer uses a Tropical Trash photo. Megha Kraft's bio no longer names Tropical Trash (The Creative Hotline, a listed partner company, stays).

Do not re-add client names, logos, case studies or a projects grid without a new go-ahead from Gustavo. Generic wording about working "proyecto por proyecto" (the operating model, no named clients) was left in place.
