# Unified Anti-Vibecoded Website Standard — v3

> **Context-aware design, implementation, accessibility, security, and production-quality standard for AI coding agents.**
>
> **Interpretation rule:** this standard is a decision framework, not a visual blacklist. Context, product requirements, user needs, and verified evidence outrank stylistic heuristics.
>
> Apply this document when creating, modifying, reviewing, or finishing a website or web application. Apply each rule according to the project type, deployment target, available evidence, tool access, and requested scope.

---

# 1. Purpose

The goal is not merely to make a website look polished.

The goal is to make it feel like a **real product designed and engineered for a specific business, audience, and use case**, rather than a generic AI-generated template.

A successful result should be:

- intentional
- product-specific
- visually coherent
- technically appropriate to the target maturity level
- secure and privacy-conscious where relevant
- accessible
- responsive
- performant
- crawlable where appropriate
- trustworthy
- maintainable
- free of obvious framework/template leftovers
- truthful about real-world facts and product capabilities
- tested in realistic states when the required tools are available
- explicit about anything that remains unverified

Do **not** make every website minimalist, monochrome, sterile, or identical in an attempt to look "less AI."

Instead, eliminate low-context, fashionable, decorative, and template-like decisions that could have been applied to almost any unrelated product **unless the product, content, or brand genuinely justifies them**.

The core principle is:

> **Make every major design and implementation decision intentional, contextual, evidence-based, and specific to the product.**

## 1.1 Applicability Levels

This document contains three kinds of requirements.

### Universal requirements

Apply to all website and web-application work unless technically impossible or explicitly outside the requested scope:

- correctness and data integrity
- truthful claims and clearly identified synthetic/demo content
- basic security and privacy discipline
- accessibility fundamentals
- scope discipline
- contextual, product-specific design decisions
- no false claims that tests or verification were performed

### Production requirements

Apply when the target is a real deployed product, a production-ready deliverable, or a public website intended to represent a real production business/product. A public prototype, experiment, portfolio mockup, or clearly labeled demo does **not** become production merely because it is publicly accessible. Examples include:

- real form submission behavior
- production metadata and canonical URLs
- crawler/indexing policy
- sitemap and `robots.txt` where relevant
- production source-map decisions
- security headers and deployment hardening where the platform supports them
- realistic performance measurement
- end-to-end validation of critical flows
- removal of accidental development, placeholder, or debug artifacts

### Conditional requirements

Apply only when the feature, product, platform, or user journey makes them relevant. Examples include:

- SEO and structured data
- Open Graph/social metadata
- public crawlability
- `llms.txt`
- product screenshots
- loading/empty/error states for interfaces that actually have asynchronous or stateful behavior
- specific visual patterns, animation, or brand treatments

If a rule does not apply, do **not** implement unnecessary functionality merely to satisfy a checklist. Mark it `N/A` with a reason during audits when appropriate.

## 1.2 Prototype and Demo Content

Synthetic content is permitted in prototypes, design explorations, tests, fixtures, storybooks, and explicit demos **only when it cannot reasonably be mistaken for authentic production data**.

When synthetic content is necessary:

- label it as sample, demo, placeholder, fixture, or synthetic where a viewer could otherwise mistake it for real data
- never use it to imply genuine customer endorsement, certification, compliance, press coverage, or business traction
- keep it easy to identify and remove before production
- do not silently convert invented claims into production content

Production-facing claims and real-world facts must be authentic or omitted.

---

# 2. Priority Order

When making tradeoffs, use this default order:

1. **Correctness and data integrity**
2. **Security, privacy, legal, and safety constraints**
3. **Accessibility**
4. **Usability and completion of the core user task**
5. **Product and business requirements**
6. **Information hierarchy and product-specific evidence**
7. **Performance, reliability, and technical quality**
8. **Brand identity**
9. **Visual polish**
10. **Decorative effects**

This is a default decision hierarchy, not a reason to ignore explicit product requirements. However, security, privacy, legal obligations, truthfulness, and data integrity must not be traded away merely to improve a lower-priority visual or marketing goal.

Do not optimize for screenshots at the expense of the actual product.


---

# 3. Core AI Directive

Before changing or writing code, perform an audit proportionate to the requested task. Do **not** turn a narrow bug fix into a full brand/design audit unless those areas are materially affected.

1. Inspect the project and understand what already exists to the extent needed for the task.
2. Determine:
   - whether the work is prototype, internal, staging, or production
   - the requested scope
   - which requirements in this document are actually applicable
   - what can be verified with the tools currently available
3. Identify the following **where relevant to the requested work**:
   - the product or business
   - target audience
   - primary user journey
   - primary user intent or conversion
   - information architecture
   - visual language
   - typography
   - spacing system
   - color system
   - component patterns
   - imagery
   - iconography
   - interaction patterns
4. Preserve anything already distinctive, coherent, secure, accessible, or useful.
5. Identify generic/template signals.
6. Challenge decoration that exists only to make the page "look designed." Remove it only when removal improves clarity, specificity, performance, or coherence.
7. Replace generic UI with product-specific decisions.
8. Prefer evidence over adjectives.
9. Prefer clarity over novelty.
10. **Justify before adding.** Delete elements that have no defensible product, content, brand, or interaction purpose; do not treat subtraction as an automatic aesthetic goal.
11. Do not rewrite the entire application unless the architecture genuinely prevents improvement.
12. Do not make unrelated architectural or product changes merely to satisfy this document.

After implementation, ask:

> **Could this exact design have been generated for almost any unrelated startup?**

If yes, continue refining the parts that are generic.

Before reporting completion:

- only claim a check passed if it was actually executed or directly verified
- distinguish automated checks, manual/browser checks, and code inspection
- mark unavailable checks as **UNVERIFIED**, not passed
- report external blockers or out-of-scope failures instead of pretending they were fixed


---

# 4. The Specificity Rule

For every major design decision, ask:

> **Why is this here?**

Strong answers:

- "This screenshot shows the core workflow."
- "This color represents destructive actions."
- "This layout compares the two plans users actually choose between."
- "This typography matches the brand's editorial identity."
- "This animation explains that the item moved."
- "This empty state tells the user how to create their first project."
- "This section addresses a real objection users have before purchasing."

Weak answers:

- "It looks modern."
- "It looks premium."
- "It makes the hero pop."
- "It fills empty space."
- "AI websites usually have this."
- "It looks cool."
- "It is a common SaaS pattern."

If the answer is weak, remove or redesign the element.

---

# 5. Justify Before Adding

When a page feels generic, diagnose **why** before changing its visual density.

The problem may be:

- weak product specificity
- poor hierarchy
- decorative noise
- missing evidence
- repetitive component patterns
- insufficient brand expression
- content that does not match the user journey

Removing elements is often useful, but minimalism is not the goal.

Consider removing or redesigning elements that do not have a defensible purpose, such as:

- decorative gradients with no brand or hierarchy role
- unnecessary icons
- excessive cards
- redundant labels
- fabricated social proof
- generic slogans
- meaningless badges
- unnecessary animation
- arbitrary accent colors
- excessive shadows
- generic glowing blobs or radial orbs
- decorative dot grids
- floating decorative shapes
- fake dashboards
- decorative charts presented as evidence
- redundant CTAs
- visual noise

Then reassess the hierarchy and product specificity.

Expressive, maximalist, illustrative, colorful, dense, editorial, playful, or unconventional design is valid when it fits the actual brand, audience, and content.

A sparse generic interface is not automatically better than a rich, specific one.


---

# 6. Vibecoded Warning Signs

These are **diagnostic warning signs, not bans**. Their presence does not prove a design is AI-generated, and their absence does not prove a design is good.

The defect is **unjustified use**, not the visual technique itself. If the brand, product, audience, content, or interaction genuinely supports one of these patterns, it may be the correct choice.

During audits, ask:

> **Is this choice here because this product needs it, or because it is a familiar design shortcut?**

## 6.1 Decorative effects used as substitute for product identity

Challenge effects whose main role is to make an interface look generically "modern," "premium," "AI," or "futuristic," including:

- harsh or oversized gradients
- radial glowing orbs
- dot-grid backgrounds
- sparkles
- floating decorative shapes
- widespread glassmorphism
- arbitrary neon
- purple + black merely because the product uses AI
- decorative colored stripes
- unrelated pastel/rainbow feature coloring

Prefer brand-specific imagery, real product evidence, meaningful diagrams, intentional whitespace, tonal hierarchy, or other treatments justified by the actual product.

## 6.2 Repetitive container styling

Challenge interfaces made from the same rounded floating card repeated everywhere. Warning signs include:

- cards used where grouping is unnecessary
- cards inside cards inside cards
- shadows on every container
- 24–32px radii on nearly every component
- excessive pill shapes
- dozens of nearly identical surface colors
- bento composition used as a default personality

Use role-based surface, radius, spacing, and elevation systems. Familiar card or bento patterns are valid when they clarify real information structure.

## 6.3 Template-derived content structures

Do not default to structures merely because SaaS templates often use them, such as:

- icon + heading + paragraph × 3
- three pricing tiers without a real three-tier business model
- hero → logo wall → three cards → bento → testimonials → pricing → FAQ → CTA
- oversized heroes that act as posters instead of helping users understand the product
- giant footers or fake Resources menus

Choose structure from content and user journey instead.

## 6.4 Generic product shorthand

Challenge decorative or symbolic shorthand that replaces explanation:

- generic outline icons beside every label
- emojis used as the product's visual system without a deliberate voice reason
- sparkle icons used to mean AI, quality, magic, or intelligence
- checkmarks used for benefits that are not literally included, verified, completed, or supported
- fake terminal windows used only to appear technical

Prefer precise labels, authentic interface imagery, real commands/workflows, meaningful diagrams, or text when text is clearer.

## 6.5 Generic motion and hover behavior

Motion must communicate state, continuity, feedback, hierarchy, or spatial relationship. Challenge:

- constant hover lift/scale/glow/rotation
- bouncing or pulsing arrows
- endless floating
- decorative spinning
- random parallax
- magnetic effects without interaction value
- scroll animation added only for spectacle

Respect `prefers-reduced-motion`.

## 6.6 Generic AI/startup copy

Challenge vague or formulaic language such as:

- "Fast — simple — powerful"
- "It's not X, it's Y"
- vague dramatic fragments
- endless em-dash phrasing
- slogans that could describe almost any software product

Prefer concrete actions, objects, limitations, workflows, and outcomes.

## 6.7 Fabricated credibility or product evidence

Never present invented social proof, pricing, metrics, integrations, customer material, dashboards, charts, certifications, awards, or press as authentic.

Where evidence would materially help:

- use authentic evidence when available and permitted
- use clearly labeled mock/demo representations when necessary
- otherwise explain the capability factually

Follow **Section 24 — Truthfulness, Trust, and Synthetic Data Standard**.

## 6.8 Missing real product states or trust paths

A visually polished screenshot can still hide an incomplete product. Where relevant, account for:

- loading
- empty
- error
- success
- disabled
- partial-data
- long-content
- permission-restricted states
- privacy, terms, support, contact, and other real trust paths

Do not invent legal documents merely to make a footer look complete.

> **Interpretation rule:** presence of a warning-sign pattern is not itself a defect. The defect is using it without a defensible product, content, brand, or interaction reason.

---

# 7. Information Architecture

Design around the actual user journey.

A common real journey may be:

> Understand problem → see product → understand workflow → verify credibility → act

Do not automatically use:

> Hero → logo wall → three cards → bento → testimonials → pricing → FAQ → CTA

Every section should exist because it helps the user move forward.

---

# 8. Hierarchy Standard

Every page should establish a clear hierarchy appropriate to its purpose. A typical product/marketing page may prioritize:

1. primary message or user intent
2. primary action, when the page has one
3. supporting evidence
4. product explanation
5. secondary actions, when relevant
6. trust/legal information, where relevant

Do not make every section equally loud.

Use:

- scale
- contrast
- spacing
- typography
- placement

to communicate importance.

---

# 9. Product Evidence Standard

Whenever authentic evidence exists and improves understanding, replace unsupported adjectives with proof.

Weak:

> Powerful AI for modern teams.

Better:

> Automatically groups incoming support requests by issue, urgency, and customer.

Often strongest:

> Show the actual interface performing that workflow, when it is available and appropriate to show.

Evidence may include:

- real UI
- screenshots
- examples
- diagrams
- workflows
- real integrations
- real measurements
- authentic case studies
- verifiable customer material

If authentic evidence is unavailable, confidential, or unfinished, explain the capability factually or use a clearly labeled mock/demo representation.

Never fabricate evidence.


---

# 10. Content-Driven Layout

Do not choose the layout before understanding the content.

Use structure according to meaning:

- sequence → use steps or timeline
- comparison → use comparison layout
- hierarchy → vary visual emphasis
- workflow → show the workflow
- product capability → show the relevant interface
- dense reference data → use tables/lists
- one dominant concept → give it more space

Cards are not the default answer.

---

# 11. Typography Standard

Create a coherent type system.

Requirements:

- prefer one or two font families for most products; use more only when the brand, language coverage, editorial system, or content genuinely requires it
- maintain readable body text
- avoid excessive all-caps
- avoid giant viewport-filling headings without reason
- use sensible line lengths
- use weight and spacing to reinforce hierarchy
- do not invent a new font size for every component
- do not choose fonts purely because they are trendy

A useful hierarchy may include:

- Display
- H1
- H2
- H3
- Body Large
- Body
- Body Small
- Caption
- Label

Use semantic headings for document structure, not just styling.

As a project convention for normal content pages, prefer:

- one meaningful primary `<h1>` when that matches the document structure
- a logical heading hierarchy
- no skipped levels purely for visual sizing
- no styled `<div>` elements pretending to be headings

This is a document-structure convention, not a claim that WCAG universally requires exactly one `<h1>`. Do not omit a meaningful primary heading merely for visual styling.


---

# 12. Spacing Standard

Use a coherent spacing scale.

Prefer reusable spacing tokens over arbitrary values.

Avoid:

- random `margin-top` values
- arbitrary negative margins
- inconsistent card padding
- different gaps between visually identical components
- unexplained large empty areas

Spacing should communicate grouping and hierarchy.

---

# 13. Color Standard

Create semantic color tokens for colors that carry repeated meaning or system roles.

A typical product may define:

- page background
- surface
- elevated surface, when elevation exists
- primary text
- secondary or muted text
- border
- primary action
- primary action hover/active states
- semantic status colors such as success, warning, error, and info **only when those states exist**

A simple site does not need unused status tokens merely to satisfy this document.

Do not scatter raw color values through repeated components when semantic tokens can express intent more clearly.

Maintain accessible contrast.


---

# 14. Radius Standard

Create a small, consistent radius system.

Do not make every component a pill.

Use geometry intentionally according to component role and brand identity.

---

# 15. Shadow and Elevation Standard

Use elevation sparingly.

Prefer:

- borders
- surface contrast
- spacing
- hierarchy

when no actual elevation relationship exists.

---

# 16. Icon Standard

Icons must have:

- semantic meaning
- consistent style
- consistent optical size
- consistent alignment
- appropriate accessible labels when interactive

Do not use icons to compensate for weak copy.

Do not add icons because a card feels empty.

---

# 17. Motion Standard

Motion should communicate:

- state change
- continuity
- feedback
- hierarchy
- spatial relationship

Avoid:

- endless floating
- constant pulsing
- bouncing arrows
- excessive hover lifts
- decorative spinning
- random parallax
- animation on every component
- scroll animations without functional value

Respect `prefers-reduced-motion`.

---

# 18. Hero Standard

A strong product/marketing hero usually explains:

1. what the product is
2. who it is for or what problem it solves
3. the primary action, when the page has one
4. supporting evidence or a product visual, when useful

Avoid filling empty space with:

- radial orbs
- dot grids
- random sparkles
- giant gradients
- floating shapes

If the product has a UI, consider showing it early.

---

# 19. Primary Intent and CTA Standard

Every meaningful page should make its **primary user intent** understandable.

When that intent involves an action, make the primary action clear and easy to find. A page does **not** need a conversion CTA merely because marketing templates usually contain one. Informational, editorial, documentation, status, or read-only pages may primarily support understanding or navigation instead.

Do not create multiple competing primary buttons unless the user journey requires them.

CTA copy should describe the action when a specific label is practical.

Prefer contextual labels such as:

- Start free
- Book a demo
- Create workspace
- View documentation
- Try the calculator

over vague labels such as:

- Get started
- Learn more
- Discover
- Explore

when a more precise action is possible.

---

# 20. Cards Standard

A card should exist because it groups related information.

Before creating one, ask:

> Would this information be clearer without a box around it?

If yes, remove the card.

Avoid:

- cards inside cards inside cards
- endless identical cards
- decorative cards with little information
- identical shadow/radius/padding applied to every block

---

# 21. Navigation Standard

Navigation must reflect actual information architecture.

Do not add:

- unnecessary dropdowns
- fake Resources sections
- meaningless labels
- deeply nested menus
- links that lead nowhere

Every visible navigation control must work.

Verify:

- header links
- footer links
- mobile navigation
- logo/home link
- CTAs
- breadcrumbs
- in-page anchors
- browser back/forward behavior
- direct loading of nested routes

---

# 22. Footer Standard

The footer should be complete but not oversized.

Include only relevant items, commonly:

- product links
- company links
- support/contact
- documentation
- privacy
- terms
- social links

Do not create a giant footer simply because a template has one.

---

# 23. Copywriting Standard

Avoid generic AI marketing filler.

Do not casually use phrases such as:

- elevate your experience
- unlock your potential
- seamless solutions
- innovation meets excellence
- revolutionize
- supercharge
- unlock
- seamlessly
- next-generation
- game-changing
- powerful
- effortless
- built for the future

unless they are genuinely accurate, necessary, and supported.

Prefer:

- concrete verbs
- specific objects
- measurable outcomes
- real terminology
- short explanations
- natural sentence structure

Every important claim should be defensible.

If facts are missing, mark them clearly for the developer/user instead of inventing them.

---

# 24. Truthfulness, Trust, and Synthetic Data Standard

Never present invented real-world facts as authentic.

## Production-facing content

Claims that appear real must be genuine and supportable. This includes:

- customer logos and testimonials
- people and profile photos presented as real customers or staff
- review scores and usage statistics
- security certifications and compliance claims
- awards and press coverage
- case studies
- prices, discounts, and commercial limits
- integrations
- addresses and locations
- authors and publication dates
- business details

If authentic information is unavailable, design around the absence rather than inventing credibility.

## Prototype, fixture, and demo content

Synthetic names, records, prices, charts, metrics, transactions, or other example data may be used when they are needed to demonstrate an interface and the context is clearly non-production.

When using synthetic data:

- make its demo/sample status clear where confusion is plausible
- avoid using real people or companies in a way that implies an endorsement or relationship
- never fabricate compliance, security certification, press coverage, awards, or customer endorsements
- keep fixtures and demo datasets distinguishable from production data
- ensure synthetic content cannot accidentally ship as a real-world claim

The rule is not "never use sample data." The rule is **never deceive the viewer about what is real**.


---

# 25. Real Product States

For application interfaces, implement or account for realistic states.

## Loading

Use skeletons or meaningful loading indicators where appropriate.

## Empty

Explain what the user can do next.

## Error

Explain what happened and how to recover.

## Success

Confirm the completed action.

## Disabled

Make the reason or state understandable.

## Partial data

Do not assume every response is complete.

## Long content

Test:

- long names
- long descriptions
- large numbers
- large lists
- overflowing labels

## Permissions

Design for users who cannot perform every action.

A product is not complete if only the perfect happy-path screenshot works.

---

# 26. Responsive Design Standard

Do not simply shrink the desktop layout.

At smaller or otherwise constrained viewports:

- re-evaluate hierarchy
- stack or restructure content intentionally
- reduce nonessential decoration where useful
- preserve usable touch/pointer targets
- avoid unintended horizontal overflow
- keep critical actions accessible
- maintain readable typography
- avoid giant empty spaces

Test **representative viewports for every form factor the project actually supports**. For a typical public responsive website this usually includes at least:

- a narrow mobile viewport
- a normal mobile viewport
- a tablet or intermediate viewport
- a laptop/desktop viewport
- a large desktop viewport when the design materially changes at large widths

A project explicitly limited to a smaller set of form factors does not need irrelevant layouts merely to satisfy this document. Mark unsupported form factors `N/A` during audits.

There must be no known, avoidable:

- unintended horizontal scroll
- clipped content
- overlapping text
- broken navigation
- fixed-size layouts that fail within supported widths

---

# 27. Semantic HTML and Accessibility

Use native semantic elements whenever possible:

- `header`
- `nav`
- `main`
- `section`
- `article`
- `aside`
- `footer`
- `button`
- `a`
- `form`
- `label`

For production work, use **WCAG 2.2 AA** as the default accessibility baseline unless the project specifies a stronger standard or a different legally required baseline.

Requirements include:

- keyboard-accessible interactive elements
- visible focus states
- associated form labels or equivalent accessible names
- understandable, programmatically associated validation
- correct modal/dialog focus handling and focus return
- text and non-text contrast that meets the applicable WCAG requirement
- pointer targets that satisfy WCAG 2.2 SC 2.5.8 at Level AA: generally at least `24 × 24 CSS px`, or an applicable spacing/equivalent/inline/user-agent/essential exception
- accessible names for icon-only controls
- no clickable `<div>` when a native button or link is appropriate
- reduced-motion support for significant animation
- correct use of ARIA only when native HTML cannot express the required semantics

Meaningful images require useful `alt` text.

Use:

- concise descriptive alt text for informative images
- `alt=""` for truly decorative images

Never:

- keyword-stuff alt text
- use filenames as alt text
- add ARIA roles that conflict with native semantics

Accessibility validation should combine automated checks with keyboard/browser inspection where practical. Automated scanners alone do not prove conformance.


---

# 28. Component Architecture

Use reusable components where repetition is real.

Good candidates:

- buttons
- inputs
- cards
- badges
- navigation
- typography
- dialogs
- tables
- alerts
- empty states

But do not abstract so aggressively that every unique section becomes impossible to customize.

Use semantic names.

Bad:

- `Box2`
- `Card3`
- `SectionThing`
- `BlueContainer`

Better:

- `PricingComparison`
- `FeatureList`
- `EmptyState`
- `ProductPreview`
- `PrimaryButton`

---

# 29. Server Rendering and Crawlability

Important public page content should be present in the initial HTML whenever practical.

Do not ship an effectively empty source document that depends entirely on client-side JavaScript for meaningful content.

Prefer when appropriate:

- SSR
- SSG
- prerendering
- ordinary semantic HTML

Search engines, link unfurlers, crawlers, and clients that cannot reliably execute JavaScript should receive useful content where relevant.

Do not make simple static pages unnecessarily JavaScript-heavy.

---

# 30. Framework and Starter-Template Hygiene

Remove development-template fingerprints.

Before delivery remove or replace:

- default Vite titles
- default React titles
- starter logos
- framework favicons
- placeholder metadata
- starter assets
- boilerplate text
- unused demo components
- development-only code
- debug UI

Use a framework only where it adds real value.

---

# 31. Page Titles

Every meaningful public page must have a descriptive, unique `<title>`.

Bad:

```html
<title>Website</title>
```

Better:

```html
<title>Pricing | Acme Studio</title>
```

Do not reuse the same generic title across all routes.

---

# 32. Meta Descriptions

Important public pages should have useful, page-specific descriptions.

Example:

```html
<meta
  name="description"
  content="A concise, accurate description of this specific page."
>
```

Avoid:

- empty descriptions
- duplicate descriptions
- keyword stuffing
- misleading descriptions

---

# 33. Open Graph and Social Metadata

Public pages intended to be shared should have intentional social metadata.

Consider:

```html
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="https://example.com/og-image.jpg">
<meta property="og:url" content="https://example.com/page">
<meta property="og:type" content="website">
```

Use a real sharing image.

Do not leave placeholder or missing assets.

Add Twitter/X card metadata where relevant.

---

# 34. Structured Data

Add valid Schema.org JSON-LD only when appropriate. Structured data should describe real page content, not exist merely to chase rich results.

Examples:

- Organization
- LocalBusiness
- Product
- Article
- BreadcrumbList
- FAQPage only when semantically appropriate; do not assume it provides a Google rich-result benefit

Never invent data to populate schema.

Do not fabricate:

- ratings
- reviews
- prices
- addresses
- authors
- business facts

Validate generated structured data.

---

# 35. Canonical URLs

Important indexable pages should define the correct canonical URL.

```html
<link rel="canonical" href="https://example.com/page">
```

Do not canonicalize every route to the homepage.

Generate canonical URLs from the actual production domain and intended route.

---

# 36. `robots.txt`

Use an intentional production crawler policy.

Do not accidentally:

- block the entire site
- ship staging restrictions to production
- block search/AI crawlers when the owner intends to allow them

Conversely, respect the owner's explicit crawler/privacy policy.

Where appropriate include the sitemap:

```txt
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

---

# 37. `sitemap.xml`

Public indexable websites should expose a valid sitemap.

Include:

- canonical public URLs

Exclude:

- private routes
- duplicate routes
- temporary routes
- admin routes
- non-indexable routes

Keep it updated when routes change.

Reference it from `robots.txt`.

---

# 38. Optional: `llms.txt`

`/llms.txt` is a **conditional, optional discoverability aid**, not a core production-readiness requirement.

Consider it only for public sites where AI-agent discoverability is intentionally useful.

If used:

- keep it concise
- keep it factual
- link important human-readable resources

Do not use it as a substitute for:

- semantic HTML
- `robots.txt`
- `sitemap.xml`
- ordinary documentation or navigation

Do not fabricate content merely to populate it.

Omitting `/llms.txt` is not a production defect unless the project explicitly requires it.


---

# 39. Document Language

Set the page language correctly.

```html
<html lang="en">
```

Use the actual language of the page.

For multilingual sites, update it appropriately and consider `hreflang` where needed.

---

# 40. Favicon and Site Icons

Configure deliberate site icons.

At minimum provide a favicon.

Where appropriate also provide:

- Apple touch icon
- web app manifest

Do not leave:

- Vite favicon
- React favicon
- hosting-provider icon
- generic framework icon

---

# 41. Proper 404 Behavior

Create a deliberate Not Found experience.

Unknown routes should:

- return HTTP `404` when the platform permits
- show a useful branded 404 page
- provide a clear route back to the site

Do not silently redirect every unknown URL to `/`.

---

# 42. Forms Must Match Their Claimed Behavior

Do not create a production form that looks functional but silently does nothing.

For production forms and any form presented as real functionality:

- validate input appropriately
- implement real submission behavior
- perform security-critical validation on the server or trusted backend, not only in the browser
- show loading/pending state where submission is asynchronous
- handle success
- handle failure
- prevent accidental duplicate submissions where relevant
- make validation accessible
- verify the actual backend/API endpoint works when tool access permits

For explicit prototypes, component demos, or isolated frontend exercises, mocked submission behavior is acceptable when it is clearly a demo and does not pretend to persist real data.

A visually complete fake **production** form is broken. A clearly identified prototype is not.


---

# 43. Performance and Asset Discipline

Optimize production assets and measure performance instead of guessing.

Requirements:

- compress images
- prefer modern formats where practical
- provide responsive image sizes
- lazy-load below-the-fold media when appropriate
- reserve media dimensions to reduce layout shift
- preload only genuinely critical resources
- avoid excessive font families/weights
- avoid expensive autoplay background media without reason
- avoid blocking third-party scripts that do not justify their cost

For production work:

- define a project-appropriate performance budget when performance is material
- record the measurement environment/tool when reporting results
- use Core Web Vitals or equivalent user-centered metrics when relevant to a public web experience
- investigate regressions rather than declaring performance "good" from visual inspection alone

When no explicit budget exists, treat current Core Web Vitals "good" thresholds as a useful default target for applicable public pages, not as a guarantee that the entire experience is performant.

Never claim a performance target was met unless it was actually measured.


---

# 44. JavaScript Bundle Discipline

Do not ship massive JavaScript bundles for simple interfaces.

Prefer:

- removing unused dependencies
- tree shaking
- code splitting
- lazy-loading expensive noncritical features
- browser APIs for trivial tasks
- CSS/HTML where they solve the problem cleanly
- minimal third-party scripts

Avoid importing large libraries for tiny utilities.

Avoid unnecessary client-side rendering.

---

# 45. Production Source Maps

Review source-map behavior before deployment.

Public source maps can make original source structure, filenames, comments, and implementation details much easier to inspect. That can matter for intellectual property, operational detail, and attack-surface discovery.

However, **source maps are not a security boundary**. Frontend code is delivered to the client and must never contain secrets merely because source maps are disabled.

If source maps are required for monitoring, prefer private upload to the monitoring service where supported.

Treat public source-map exposure as an intentional observability/IP decision, not a substitute for secret management or backend security.


---

# 46. Zero Avoidable Console Errors

A production page should load without avoidable browser-console errors.

Check for:

- JavaScript exceptions
- hydration errors
- failed network requests
- missing assets
- CORS failures
- invalid DOM nesting
- repeated warnings
- broken third-party scripts

Fix root causes instead of suppressing messages.

---

# 47. Security, Privacy, and Secrets

Security and privacy requirements take priority over visual polish and marketing convenience.

## Secrets

Never expose secrets in frontend code, public repositories, logs, generated static assets, or client-visible environment variables.

Do not place these in client bundles:

- private API keys
- service-account credentials
- database passwords
- private tokens
- signing secrets

Treat browser-exposed environment variables as public.

## Input and output

- validate untrusted input at the trust boundary that actually enforces the rule
- treat client-side validation as usability, not as a security control
- use parameterized queries or safe data-access APIs for database operations
- encode/escape untrusted output for the correct context
- avoid unsafe HTML injection; use framework-safe rendering by default
- validate file uploads by type, size, storage policy, and authorization where uploads exist

## Authentication and authorization

Where authentication exists:

- enforce authorization on the server/trusted backend for every protected action and resource
- do not rely on hidden buttons, client routes, or frontend role checks as access control
- use least-privilege permissions
- handle session expiration and revocation intentionally
- rotate or invalidate sensitive sessions/tokens when appropriate after credential or privilege changes

## Sessions, cookies, and requests

Where applicable:

- use HTTPS in production
- use `Secure`, `HttpOnly`, and appropriate `SameSite` cookie settings for sensitive cookies
- protect cookie-authenticated state-changing requests against CSRF where the architecture requires it
- avoid storing sensitive long-lived credentials in browser storage without a justified threat model
- implement rate limiting or abuse controls on sensitive/high-cost endpoints where relevant

## Headers and browser policy

Configure appropriate security headers where hosting permits, such as a suitable Content Security Policy, HSTS for HTTPS-only production deployments, and relevant MIME/referrer/frame protections.

Do not cargo-cult headers that break required product behavior; configure them intentionally and test them.

## Dependencies and operations

- keep dependencies reasonably current
- remove unused dependencies
- review known high-severity vulnerabilities in production dependencies
- use secret scanning where repositories or CI support it
- avoid logging passwords, tokens, or unnecessary sensitive personal data
- collect only the personal data the product actually needs

Security review must match the actual architecture. A static marketing page does not need an imaginary authentication system, while an authenticated application requires substantially more than hiding API keys.


---

# 48. Production Content Hygiene

Before production delivery remove accidental development artifacts such as:

- `localhost` URLs
- placeholder domains
- lorem ipsum
- unresolved TODO text
- dead links
- empty buttons presented as functional
- debug UI
- development logs
- development-only code
- starter content
- unlabeled placeholder or synthetic production-facing data

Intentional demo/seed datasets may remain only when they are an actual product feature or clearly isolated from real production claims.

Follow **Section 24 — Truthfulness, Trust, and Synthetic Data Standard**.


---

# 49. SEO Must Match Reality

Do not generate SEO boilerplate blindly.

The following must correspond to the actual page, business, and production domain:

- titles
- descriptions
- schema
- headings
- canonical URLs
- sitemap entries
- social metadata
- locations, authors, dates, and business details when included

Do not add irrelevant keywords or invented real-world facts merely to fill metadata or schema.

Follow **Section 24 — Truthfulness, Trust, and Synthetic Data Standard**.


---

# 50. Suggested Landing-Page Decision Framework

Do not treat this as a mandatory template.

Use it only as a decision aid.

## Immediate understanding

State or make clear:

- product category
- audience
- primary outcome or user intent
- primary action when the journey requires one

## Product evidence

Show authentic product evidence when it is available, permitted, and useful. Otherwise use factual explanation or clearly labeled mock/demo material.

## How it works

Explain the real workflow.

## Why it matters

Connect capabilities to user outcomes.

## Proof

Use real:

- customers
- metrics
- examples
- integrations
- case studies

only when available.

## Objections

Address real concerns such as:

- security
- setup
- compatibility
- migration
- pricing
- limitations

## Final action

Make the next step obvious.

## Footer

Complete navigation and trust paths.

---

# 51. AI Coding Workflow

Use this sequence for website work.

## Phase A — Audit

Inspect:

- repository
- framework
- styling system
- routes
- major pages
- components
- design tokens
- screenshots if available
- current user journey
- current strengths
- current weaknesses
- security/privacy-sensitive areas when relevant
- deployment target and project maturity
- available test/browser/build tools

Determine which requirements in this document are **Universal**, **Production**, **Conditional**, or `N/A` for the task.

Do not immediately rewrite the application.

---

## Phase B — Diagnose

Classify issues as:

- generic visual pattern
- content problem
- hierarchy problem
- interaction problem
- accessibility problem
- responsive problem
- trust/truthfulness problem
- missing product evidence
- code inconsistency
- design-system inconsistency
- performance problem
- security/privacy problem
- SEO/crawlability problem
- production-readiness problem
- verification gap

---

## Phase C — Plan

Choose the smallest **safe, in-scope** set of changes that materially improves the experience.

Avoid a full rewrite unless it is genuinely necessary.

Do not expand scope merely because this standard mentions a feature that the product does not need.

---

## Phase D — Implement

During coding:

- reuse working functionality
- preserve routes and interactions unless change is required
- follow existing conventions where sensible
- avoid unnecessary dependencies
- keep components maintainable
- preserve data flow
- preserve authentic content
- use synthetic/demo content only under Section 24
- centralize repeated tokens where that improves consistency
- avoid giant CSS override layers
- avoid unrelated refactors that increase risk without helping the requested outcome

---

## Phase E — Validate

Test visually and functionally at realistic viewport sizes when the necessary tools are available.

Relevant checks may include:

- desktop
- tablet
- mobile
- keyboard navigation
- focus states
- reduced motion
- accessibility/contrast
- overflow
- long text
- loading
- empty
- error
- success
- disabled states
- navigation
- forms
- direct routes
- browser console
- network failures
- authentication/authorization boundaries when applicable
- production build behavior

For every reported check, use one of these states:

- **PASS** — actually executed/verified and passed
- **FAIL** — actually executed/verified and failed
- **UNVERIFIED** — could not be executed with available tools/access
- **N/A** — not relevant to this project, with a reason when not obvious

Never convert "looks correct from the code" into a claim that a browser, backend, network, accessibility, security, or performance test passed.

`UNVERIFIED` is not equivalent to `PASS`. For production-readiness claims, an applicable critical check that remains `UNVERIFIED` blocks an unconditional "production-ready" declaration unless the responsible owner explicitly accepts that verification gap.

---

## Phase F — Refine

Remove or redesign anything that remains:

- generic without a contextual reason
- decorative without a purpose
- redundant
- unexplained
- misleading
- noisy
- inconsistent

Do not remove distinctive brand expression merely to make the interface more minimal.

---

## Phase G — Production Audit

For production targets, audit the project against all applicable production requirements in this document.

Fix failures that are safely within the requested scope and for which the necessary context/access exists.

Clearly report instead of silently altering:

- external-service failures
- infrastructure you cannot access
- product decisions requiring owner input
- legal/compliance decisions
- risky changes outside the requested scope
- checks that remain unverified

Do not claim completion by documenting known in-scope defects that could safely have been fixed, but do not make speculative or unrelated changes simply to make the checklist green.


---

# 52. Genericity Diagnostic

After implementation, mentally remove the brand name, logo, and marketing copy and ask:

> **Would the remaining structure and visual logic still look like a generic AI/startup template for reasons unrelated to the product?**

If yes, investigate whether the page would benefit from:

- more product-specific structure
- stronger authentic evidence
- less repetitive component composition
- clearer hierarchy
- more authentic brand expression
- a better match between content and layout

This is a **diagnostic heuristic, not a pass/fail aesthetic gate**. Familiar patterns are valid when they are the clearest solution. A design must not be made artificially unusual merely to "pass" this test.

During final review, record whether the diagnostic was considered and whether any generic pattern that remains has a defensible reason.

---

# 53. Focused QA Questions

Use these as diagnostic prompts during review. They are not a second production checklist; Section 54 is the authoritative final status checklist.

## Product and brand

- Does the structure reflect this product's real content and user journey?
- Is authentic evidence shown where available, permitted, and useful?
- Are remaining familiar visual patterns justified rather than automatically removed?
- Has anti-vibecoding accidentally become generic minimalism?

## Copy and trust

- Are important claims specific and defensible?
- Is synthetic/demo material distinguishable from real production claims?
- Are testimonials, logos, metrics, certifications, pricing, and integrations authentic when presented as real?
- Are relevant privacy/terms/support/contact paths present without fabricating legal material?

## Interaction and accessibility

- Are controls keyboard accessible with visible focus?
- Is motion purposeful and reduced-motion behavior supported where relevant?
- Are labels, validation, semantics, contrast, and pointer targets appropriate to the accessibility baseline?

## Responsive behavior

- Do all supported form factors have an intentional composition?
- Does content remain readable and free of unintended clipping/overflow?
- Are critical actions or primary user intents still clear?

## Security and technical quality

- Are secrets absent from client/public artifacts?
- Are security-critical validation and authorization enforced at trusted boundaries?
- Do tested routes, forms, backend/network states, and browser-console behavior work as claimed?
- Were performance, security, accessibility, and browser claims actually measured or verified rather than inferred?
- Is every unexecuted applicable check marked `UNVERIFIED`?

---

# 54. Final Production Checklist

Use this checklist for production targets. For every item, replace `[STATUS]` with exactly one of `PASS`, `FAIL`, `UNVERIFIED`, or `N/A` as described in Section 51. Do not convert this into checked/unchecked boxes because a binary checkbox hides verification status.

## Core product and design

- `[STATUS]` The site's purpose, audience, and primary user intent are obvious; a primary action is clear where applicable
- `[STATUS]` The design feels specific to this product without forcing minimalism
- `[STATUS]` Major layout choices are content-driven
- `[STATUS]` No unjustified AI-template visual clichés remain
- `[STATUS]` Authentic product evidence is shown where available, permitted, and useful
- `[STATUS]` No fabricated production claims or misleading social proof exist
- `[STATUS]` Any intentional synthetic/demo content is clearly separated from real claims
- `[STATUS]` Copy is concrete and product-specific
- `[STATUS]` Typography uses a coherent system appropriate to the brand
- `[STATUS]` Spacing uses a coherent system
- `[STATUS]` Repeated colors use meaningful tokens where useful
- `[STATUS]` Radius and shadow usage are intentional
- `[STATUS]` Icons are meaningful and consistent
- `[STATUS]` Motion serves a real purpose
- `[STATUS]` Reduced-motion preferences are respected where relevant

## Accessibility and responsive behavior

- `[STATUS]` The applicable accessibility baseline has been identified
- `[STATUS]` Mobile, tablet, laptop, and desktop layouts work where those form factors are supported
- `[STATUS]` Keyboard navigation works
- `[STATUS]` Focus states are visible
- `[STATUS]` Contrast meets the applicable requirement
- `[STATUS]` Meaningful images have appropriate alt text
- `[STATUS]` Forms/validation have accessible labels and errors
- `[STATUS]` Relevant loading/empty/error/success/disabled states are handled

## Functionality and reliability

- `[STATUS]` Navigation works
- `[STATUS]` Direct nested routes work where routing exists
- `[STATUS]` Production forms work end-to-end
- `[STATUS]` Unknown public routes have deliberate 404 behavior where the platform permits
- `[STATUS]` Browser console has no avoidable errors in the tested flows
- `[STATUS]` Critical network/backend failures are handled appropriately
- `[STATUS]` Core production flows have been tested in a real browser or browser automation, or are explicitly marked `UNVERIFIED`

## Security and privacy

- `[STATUS]` No frontend/public secrets are exposed
- `[STATUS]` Security-critical validation and authorization occur at trusted boundaries
- `[STATUS]` Session/cookie/request protections match the architecture
- `[STATUS]` Security headers are intentionally configured where the platform supports them
- `[STATUS]` Dependencies and known production vulnerabilities have been reviewed to an appropriate level
- `[STATUS]` Sensitive data is not unnecessarily collected or logged

## Production hygiene and performance

- `[STATUS]` No unintended starter-template/framework branding remains
- `[STATUS]` No accidental placeholder/debug/development content remains
- `[STATUS]` Production source-map exposure is intentional
- `[STATUS]` JavaScript bundles are appropriately sized for the product
- `[STATUS]` Images, fonts, and assets are optimized
- `[STATUS]` Performance was measured when performance is material; unmeasured claims are not marked as passed

## Public-site and SEO requirements — when applicable

- `[STATUS]` Initial HTML contains useful crawlable content where appropriate
- `[STATUS]` Every important public page has a unique title
- `[STATUS]` Meta descriptions are page-specific
- `[STATUS]` Open Graph metadata is intentional where sharing matters
- `[STATUS]` Structured data is valid where appropriate
- `[STATUS]` Heading hierarchy is logical
- `[STATUS]` Normal content pages use a meaningful primary heading and logical heading structure; an `<h1>` is used where appropriate to the document structure
- `[STATUS]` Canonical URLs are correct
- `[STATUS]` `robots.txt` reflects the intended crawler policy
- `[STATUS]` `sitemap.xml` is valid and current
- `[STATUS]` Favicon/site icons are configured
- `[STATUS]` `<html lang>` is correct
- `[STATUS]` SEO reflects real content and the real production domain

## Optional/contextual enhancements

- `[STATUS]` `/llms.txt` was considered **only if AI-agent discoverability is a project goal**

## Final checks

- `[STATUS]` The genericity diagnostic was reviewed; remaining familiar patterns are justified or intentionally retained
- `[STATUS]` Every unresolved `FAIL` or `UNVERIFIED` item is reported accurately


---

# 55. Definition of Done

A website is **not finished** merely because it:

- compiles
- renders
- looks attractive in one screenshot
- matches a fashionable design trend
- has a polished hero section

## Production definition of done

A production target is finished only when all **applicable** requirements are satisfied or any remaining limitation is explicitly accepted by the responsible owner.

At minimum:

1. intended functionality works
2. the user journey is clear
3. the design is specific to the actual product
4. applicable HTML and metadata are production-quality
5. the applicable accessibility baseline is met or remaining gaps are explicitly documented
6. supported responsive layouts work
7. realistic interface states are handled where relevant
8. there are no known avoidable runtime failures in tested flows
9. assets and JavaScript are reasonably optimized for the product
10. crawler/indexing behavior is intentional when the site is public/indexable
11. security, privacy, and secrets have been reviewed according to the architecture
12. development/template artifacts are removed
13. production content and claims are truthful
14. forms and navigation presented as functional actually work
15. applicable production checks have been executed or accurately marked `UNVERIFIED`
16. no **critical** applicable check remains `UNVERIFIED` for an unconditional production-ready claim unless the responsible owner explicitly accepts that verification gap
17. known safe in-scope defects are not hidden behind documentation
18. familiar AI/startup-style patterns that remain are contextually justified; visual novelty is not required for its own sake

## Prototype/internal definition of done

A prototype, internal tool, or design exercise does **not** need irrelevant production infrastructure simply to satisfy this document.

It is done when:

- the requested scope is complete
- prototype limitations are clear
- synthetic/demo data is not misleading
- no secrets or unsafe patterns are introduced
- applicable accessibility and usability fundamentals are respected
- the agent does not falsely claim production readiness or unexecuted verification


---

# 56. Final AI Instruction

When acting as an AI coding agent:

- automatically apply the **applicable** rules during implementation
- determine project maturity and scope before applying production-only requirements
- do not wait until the end to fix obvious generic, insecure, inaccessible, or misleading patterns
- preserve existing strengths and legitimate brand expression
- do not invent production claims to fill gaps
- use clearly identified synthetic data when a prototype genuinely needs it
- prefer authentic evidence over decorative UI when evidence is available and useful
- justify elements before adding or deleting them
- do not turn "anti-vibecoded" into a mandatory minimalist aesthetic
- use the site's actual context to drive design decisions
- stay within the requested scope unless a security, correctness, or data-integrity issue requires attention
- test the real implementation when tools are available, not only the ideal screenshot
- never claim a browser, backend, accessibility, security, or performance check passed unless it was actually executed or directly verified
- mark inaccessible checks `UNVERIFIED`
- report external blockers and risky out-of-scope issues instead of silently guessing or making unrelated changes
- run the applicable audit again before reporting completion
- treat warning signs as prompts for investigation, never as automatic visual bans
- never degrade a clear, conventional interface merely to make it look less AI-generated

The final result should feel like a competent designer, engineer, security-conscious implementer, and product team understood the business before building it.

It should **not** feel like an AI was asked to:

> "Make a modern SaaS website."


---

# One-Sentence Rule

> **If a choice exists only because "AI websites usually have it," challenge it. If it serves this product, brand, content, or its users, keep it—even when it is a familiar pattern. Anti-vibecoding means contextual, truthful design, not mandatory minimalism or forced novelty.**
