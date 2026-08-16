# Anti-Vibe-Coding Web Design & Implementation Standard

## Purpose

Use this document as a **design and implementation instruction set for
an AI coding agent** whose job is to improve an existing website so it
feels intentionally designed, credible, product-specific, and
professionally finished rather than generically AI-generated.

The goal is **not** to make every website minimalist, boring,
monochrome, or identical. The goal is to eliminate recognizable patterns
of low-context, template-like "vibecoded" design while preserving the
site's actual brand, product, audience, and personality.

The AI should treat this as a **quality bar and audit framework**, not
as a checklist to blindly apply. A rule should only be changed when the
existing product genuinely benefits from it.

------------------------------------------------------------------------

# 1. Core Directive

Before changing code:

1.  Inspect the entire existing site.
2.  Identify the site's actual product, target audience, primary user
    journey, and most important conversion/action.
3.  Identify the current visual language, component system, typography,
    spacing scale, color tokens, imagery, iconography, and interaction
    patterns.
4.  Preserve things that are already distinctive and useful.
5.  Remove patterns that look decorative for decoration's sake.
6.  Replace generic UI with product-specific decisions.
7.  Prioritize **clarity, hierarchy, trust, usability, and evidence**
    over visual novelty.
8.  Never add a design trend merely because it looks impressive in a
    screenshot.
9.  Do not make the site look "less AI" by adding random imperfections.
    Make it look less AI by making better, more contextual decisions.
10. After implementation, review the result as if you had never seen the
    code and ask: **"Could this exact design have been generated for
    almost any startup?"** If yes, continue refining.

------------------------------------------------------------------------

# 2. The 30 "Vibecoded" Warning Signs

The reference material highlights these 30 patterns. Treat them as
**warning signs**, not absolute prohibitions.

## 1. Harsh gradients

Avoid large, highly saturated gradients used as the primary source of
visual interest.

### Prefer

-   restrained tonal transitions
-   subtle atmospheric backgrounds
-   gradients that communicate hierarchy or brand meaning
-   solid surfaces when a gradient adds no information
-   gradients with controlled contrast

### AI instruction

> Do not use a gradient simply to make a hero section look "premium."
> Every gradient must have a visual or brand purpose.

------------------------------------------------------------------------

## 2. Lucide-style generic icons

Generic icon libraries are useful, but a page filled with the same
familiar outline icons can immediately feel template-generated.

### Prefer

-   a consistent icon family
-   product-specific illustrations where appropriate
-   meaningful iconography
-   fewer icons overall
-   familiar symbols only where they improve recognition

### AI instruction

> Do not decorate every card with an icon. If removing an icon makes the
> interface clearer, remove it.

------------------------------------------------------------------------

## 3. Pure white backgrounds everywhere

A completely white page with isolated rounded cards often resembles a
generated SaaS template.

### Prefer

-   a restrained surface hierarchy
-   subtle background tones
-   meaningful section separation
-   intentional use of white rather than white by default

### AI instruction

> Establish a deliberate surface system: page background, elevated
> surface, muted surface, border, and interactive states. Do not create
> dozens of nearly identical whites.

------------------------------------------------------------------------

## 4. Rainbow coloring

Using many unrelated accent colors for cards, badges, illustrations, and
buttons is a common generic-AI pattern.

### Prefer

-   one primary brand color
-   one or two supporting accents
-   semantic colors for status
-   neutral surfaces

### AI instruction

> Color should communicate hierarchy or meaning, not prove that the
> interface has personality.

------------------------------------------------------------------------

## 5. Excessive drop shadows

Large soft shadows around every card, button, and container make a page
look assembled from floating components.

### Prefer

-   borders
-   tonal contrast
-   restrained elevation
-   shadows only when elevation is meaningful

### AI instruction

> Do not put a shadow on an element merely because it is a card. Use
> elevation intentionally.

------------------------------------------------------------------------

## 6. Three feature cards in a row

A three-column row of icon + heading + paragraph cards is one of the
strongest generic landing-page signals.

### Prefer

-   layouts based on actual information architecture
-   product screenshots
-   workflows
-   comparison sections
-   asymmetric editorial layouts
-   one strong visual with supporting details

### AI instruction

> Never create three feature cards simply because the content can be
> divided into three pieces. Ask what structure best explains the
> product.

------------------------------------------------------------------------

## 7. Emojis as product UI

Emojis can make an interface feel casual, but repeated emoji decoration
often looks improvised or AI-generated.

### Prefer

-   purposeful illustrations
-   product imagery
-   restrained icons
-   text when text is clearer

### AI instruction

> Never use emojis as a substitute for a designed visual system.

------------------------------------------------------------------------

## 8. Liquid glass / glassmorphism everywhere

Blurred translucent cards, glowing borders, and frosted surfaces are
visually fashionable but easily become generic.

### Prefer

-   solid surfaces
-   clear contrast
-   glass only when the context supports it
-   depth created through hierarchy rather than effects

### AI instruction

> Glass effects must be rare and contextual. Never apply
> `backdrop-filter`, transparency, blur, and glow to every component.

------------------------------------------------------------------------

## 9. Em dashes everywhere

Repeated rhetorical patterns such as "Fast --- simple --- powerful" can
make marketing copy feel generated.

### Prefer

-   natural product language
-   concrete claims
-   specific outcomes
-   varied sentence structure

### AI instruction

> Write like a product team that understands the customer, not like a
> generic AI landing-page generator.

------------------------------------------------------------------------

## 10. Inter / Geist / Space Grotesk by default

These fonts are excellent, but using a fashionable developer-centric
font without considering brand context contributes to sameness.

### Prefer

-   typography selected for the actual brand
-   readable body type
-   distinctive display type only where justified
-   a restrained font pairing

### AI instruction

> Do not automatically install Inter, Geist, or Space Grotesk. First
> determine whether the existing typeface has a reason to change.

------------------------------------------------------------------------

## 11. Colored left stripe

A small colored vertical stripe beside every card, quote, or section is
a common generated styling shortcut.

### Prefer

-   actual hierarchy
-   spacing
-   typography
-   borders only where semantically useful

### AI instruction

> Do not use colored stripes as decorative punctuation.

------------------------------------------------------------------------

## 12. Fake testimonials

Invented testimonials, fake customer names, fake avatars, and
unsupported logos damage trust.

### Prefer

-   real testimonials supplied by the product owner
-   verifiable customer stories
-   real metrics with context
-   screenshots or evidence
-   no testimonial section if authentic material is unavailable

### AI instruction

> Never fabricate social proof. If real proof is unavailable, design the
> page without pretending it exists.

------------------------------------------------------------------------

## 13. Bento grids

Bento grids are useful when content genuinely has different sizes and
priorities. They become generic when every product is presented as a
collection of rounded rectangles.

### Prefer

-   information architecture driven by content
-   varied composition
-   product screenshots
-   diagrams
-   editorial layouts

### AI instruction

> A bento grid is not a personality. Use it only when the content
> benefits from spatial grouping.

------------------------------------------------------------------------

## 14. Terminal windows

Fake terminal blocks are frequently used to make developer products look
technical.

### Prefer

-   real product UI
-   real code examples
-   real workflows
-   actual developer documentation when appropriate

### AI instruction

> Never add a fake terminal solely to signal "developer." If a terminal
> is shown, it should represent an authentic user workflow.

------------------------------------------------------------------------

## 15. "It's not X, it's Y"

This rhetorical structure is overused in AI-generated marketing copy.

### Prefer

-   direct claims
-   concrete explanations
-   specific benefits
-   evidence

### Avoid

> "It's not another tool. It's your new operating system."

### Prefer

> "Review customer requests, assign owners, and track unresolved issues
> from one workspace."

------------------------------------------------------------------------

## 16. Checkmark bullets

A column of green checkmarks followed by generic benefits is another
common SaaS-template pattern.

### Prefer

-   specific capabilities
-   short factual statements
-   meaningful icons only where necessary
-   actual product screenshots

### AI instruction

> Do not use checkmarks as decorative bullet markers for every benefit.
> Use them only when the semantics are genuinely
> "included/verified/complete."

------------------------------------------------------------------------

## 17. Three pricing tiers by default

Three pricing cards are conventional, but not every product needs three
tiers.

### Prefer

-   pricing architecture based on the actual business model
-   one clear plan when one plan is sufficient
-   usage-based pricing when appropriate
-   transparent limits
-   enterprise/contact sales only when genuinely relevant

### AI instruction

> Never invent pricing tiers to fill a page. Do not fabricate prices,
> features, discounts, or "most popular" labels.

------------------------------------------------------------------------

## 18. No real product demos

A marketing page that describes a product without showing it often feels
AI-generated.

### Prefer

-   authentic screenshots
-   product recordings
-   interactive demos
-   realistic workflows
-   annotated UI states

### AI instruction

> If the product has a visual interface, show the interface. Do not
> replace evidence with abstract gradient blobs and feature cards.

------------------------------------------------------------------------

## 19. Excessively soft corner radii

Everything being a huge pill or a 24--32px rounded rectangle makes
components visually interchangeable.

### Prefer

-   a coherent radius scale
-   smaller radii for controls
-   larger radii only for prominent surfaces
-   square-ish geometry where the product aesthetic supports it

### AI instruction

> Choose radius values based on component role. Do not make every
> element equally rounded.

------------------------------------------------------------------------

## 20. Purple + black by default

Dark black backgrounds with electric purple accents are strongly
associated with generic AI/SaaS aesthetics.

### Prefer

-   brand-specific color choices
-   neutral palettes
-   unexpected but accessible accents
-   color derived from product identity

### AI instruction

> Never choose purple and black merely because the product is
> AI-related.

------------------------------------------------------------------------

## 21. No skeleton loaders

A polished product should account for loading states rather than only
the perfect static screenshot.

### Prefer

-   skeleton loading where appropriate
-   meaningful progress states
-   empty states
-   error states
-   optimistic UI when appropriate

### AI instruction

> Build the interface as a real product, not just a screenshot. Consider
> loading, empty, success, error, disabled, and partial-data states.

------------------------------------------------------------------------

## 22. Radial orbs

Glowing circular gradients behind hero content are a common AI
landing-page decoration.

### Prefer

-   meaningful imagery
-   product screenshots
-   diagrams
-   photography
-   restrained background treatment

### AI instruction

> Decorative radial glows should be removed unless they reinforce the
> actual brand or visual concept.

------------------------------------------------------------------------

## 23. Dot grids

Dot-grid backgrounds are another easy way to make a blank hero look
"designed."

### Prefer

-   whitespace
-   meaningful visual composition
-   real diagrams
-   subtle textures only when they serve the identity

### AI instruction

> Never add a dot grid merely because a hero feels empty.

------------------------------------------------------------------------

## 24. Sparkle icons

Sparkles are heavily associated with generic AI features such as
"magic," "AI-powered," and "enhance."

### Prefer

-   precise labels
-   meaningful icons
-   product-specific visuals
-   restrained AI indicators

### AI instruction

> Avoid sparkle icons as generic shorthand for intelligence or quality.

------------------------------------------------------------------------

## 25. Animated arrows

Arrows that continuously bounce, wiggle, or point toward a CTA often
feel like conversion-template decoration.

### Prefer

-   static directional cues
-   actual affordances
-   meaningful motion
-   interaction feedback

### AI instruction

> Motion must explain or respond to something. Never animate an arrow
> simply to attract attention.

------------------------------------------------------------------------

## 26. No Terms of Service

A serious product needs appropriate legal and trust information.

### Prefer

-   Terms of Service when applicable
-   clear legal navigation
-   product-specific legal requirements
-   honest links

### AI instruction

> Do not invent legal text. If legal documents exist, link to them. If
> they do not exist, do not fabricate them.

------------------------------------------------------------------------

## 27. No Privacy Policy

Privacy expectations are part of product credibility.

### Prefer

-   accessible privacy information
-   clear data handling explanations
-   appropriate cookie/consent mechanisms where required

### AI instruction

> Never fabricate a privacy policy. Surface real policy documents when
> provided.

------------------------------------------------------------------------

## 28. Hover animations everywhere

Excessive scale, glow, lift, color changes, and magnetic effects make a
site feel like a design demo rather than a product.

### Prefer

-   subtle feedback
-   predictable transitions
-   accessibility-aware motion
-   state changes that communicate interaction

### AI instruction

> Use motion to clarify state, not to show off.

Respect `prefers-reduced-motion`.

------------------------------------------------------------------------

## 29. Neon colors

Neon cyan, neon green, electric purple, hot pink, and similar colors can
become visual noise when used without a strong brand reason.

### Prefer

-   controlled saturation
-   accessible contrast
-   one recognizable accent
-   semantic color usage

### AI instruction

> Do not use neon colors as a shortcut for "futuristic."

------------------------------------------------------------------------

## 30. Basic pastel colors

Pastel blue/pink/yellow/green feature cards can feel like a generic
AI-generated productivity app.

### Prefer

-   product-specific palette
-   restrained surfaces
-   meaningful accent colors
-   stronger typographic hierarchy

### AI instruction

> Do not assign one pastel color to every card just to create visual
> variety.

------------------------------------------------------------------------

# 3. What "Non-Vibecoded" Actually Means

A non-vibecoded site should feel like the result of **specific decisions
made for a specific product**.

It should answer:

-   Who is this for?
-   What does the product actually do?
-   Why should I trust it?
-   What is the primary action?
-   What evidence supports the claims?
-   What information matters most?
-   What makes this product visually recognizable?
-   What happens when the interface is loading, empty, broken, or
    complete?
-   Does the visual design reinforce the product's function?

The site should feel **edited**, not decorated.

------------------------------------------------------------------------

# 4. Design Principles

## 4.1 Start with hierarchy

Every page should have an obvious hierarchy:

1.  Primary message
2.  Primary action
3.  Supporting proof
4.  Product explanation
5.  Secondary actions
6.  Trust/legal information

Do not make every section equally loud.

## 4.2 Design around the user journey

Before creating sections, identify the user's likely path.

Example:

> Understand problem → see product → understand workflow → verify
> credibility → act

Do not automatically use:

> Hero → logos → three cards → bento → testimonial → pricing → FAQ → CTA

## 4.3 Show evidence

Whenever possible, replace adjectives with evidence.

Weak:

> Powerful AI for modern teams.

Better:

> Automatically groups incoming support requests by issue, urgency, and
> customer.

Best:

> Show the actual interface performing that workflow.

## 4.4 Use content to determine layout

Do not decide on the layout before understanding the content.

If one concept is significantly more important, give it more space.

If a process has sequential steps, use a sequence.

If two things must be compared, use a comparison.

If one screenshot explains the product better than three paragraphs, use
the screenshot.

------------------------------------------------------------------------

# 5. Typography Standard

## Requirements

-   Establish a clear type scale.
-   Use no more than 2 type families unless there is a compelling
    reason.
-   Avoid excessive all-caps.
-   Avoid enormous headlines that dominate the entire viewport without
    need.
-   Keep body text comfortably readable.
-   Use line lengths appropriate for reading.
-   Use font weight to establish hierarchy rather than constantly
    changing font sizes.
-   Do not use a trendy font simply because it is trendy.

## Recommended hierarchy

The exact values should adapt to the product, but the system should have
clear levels such as:

-   Display
-   H1
-   H2
-   H3
-   Body large
-   Body
-   Body small
-   Caption
-   Label

Do not create a new arbitrary font size for every component.

------------------------------------------------------------------------

# 6. Spacing Standard

Use a coherent spacing scale.

Prefer a small set of reusable values over dozens of one-off margins.

The AI should inspect the existing spacing system and consolidate it
where possible.

Avoid:

-   random `margin-top` values
-   arbitrary negative margins
-   inconsistent card padding
-   different gaps for visually identical components

Spacing should communicate grouping.

------------------------------------------------------------------------

# 7. Color Standard

Create semantic design tokens.

At minimum:

-   page background
-   surface
-   elevated surface
-   primary text
-   secondary text
-   muted text
-   border
-   primary action
-   primary action hover
-   success
-   warning
-   error
-   info

Do not use raw hex values throughout components when a design-token
system can express the intent.

Color contrast must remain accessible.

------------------------------------------------------------------------

# 8. Border Radius Standard

Create a small radius system.

For example:

-   small radius: controls
-   medium radius: cards
-   large radius: major surfaces
-   pill: only genuinely pill-shaped controls

Do not make every component a pill.

------------------------------------------------------------------------

# 9. Shadow Standard

Use shadows sparingly.

Ask:

> What physical relationship does this shadow communicate?

If the answer is "none," remove it.

Prefer borders or tonal contrast when elevation is not necessary.

------------------------------------------------------------------------

# 10. Icon Standard

Icons should have:

-   consistent stroke/fill treatment
-   consistent optical size
-   consistent alignment
-   semantic meaning

Do not use icons simply because a card looks empty.

Never use an icon to compensate for weak copy.

------------------------------------------------------------------------

# 11. Motion Standard

Motion should communicate:

-   state change
-   continuity
-   feedback
-   hierarchy
-   spatial relationship

Avoid:

-   endless floating
-   constant pulsing
-   bouncing arrows
-   excessive hover lifts
-   random parallax
-   decorative spinning
-   animation on every component

All meaningful motion should respect reduced-motion preferences.

------------------------------------------------------------------------

# 12. Responsive Standard

The site must not simply shrink the desktop design.

At mobile widths:

-   re-evaluate hierarchy
-   stack or restructure content intentionally
-   reduce decorative elements
-   preserve touch target sizes
-   avoid horizontal overflow
-   keep critical actions visible
-   maintain readable typography
-   avoid giant empty spaces

Test at multiple widths, not just desktop and one phone size.

------------------------------------------------------------------------

# 13. Real Product States

For application interfaces, implement or account for:

### Loading

Use skeletons or meaningful loading indicators where appropriate.

### Empty

Explain what the user can do next.

### Error

Explain what happened and how to recover.

### Success

Confirm the completed action.

### Disabled

Make disabled states visually understandable.

### Partial data

Do not assume every API response is complete.

### Long content

Test realistic long names, long descriptions, large numbers, and large
lists.

### Permission restrictions

Design for users who cannot perform every action.

------------------------------------------------------------------------

# 14. Copywriting Standard

The AI must avoid generic marketing filler.

Avoid:

-   "revolutionize"
-   "supercharge"
-   "unlock"
-   "seamlessly"
-   "next-generation"
-   "game-changing"
-   "powerful"
-   "effortless"
-   "built for the future"

unless the words are genuinely necessary and supported.

Prefer:

-   concrete verbs
-   specific objects
-   measurable outcomes
-   product-specific terminology
-   short explanations

Every important claim should be defensible.

------------------------------------------------------------------------

# 15. Trust Standard

Never fabricate:

-   customer logos
-   testimonials
-   names
-   profile photos
-   review scores
-   usage statistics
-   security certifications
-   awards
-   press mentions
-   case studies
-   pricing
-   integrations
-   compliance claims

If information is unavailable, design around that absence instead of
inventing it.

------------------------------------------------------------------------

# 16. Navigation Standard

Navigation should reflect actual information architecture.

Do not add:

-   unnecessary dropdowns
-   fake resources sections
-   meaningless navigation labels
-   five-level menus
-   links that lead nowhere

The primary navigation should answer what users actually need to access.

------------------------------------------------------------------------

# 17. CTA Standard

Have a clear primary action.

Do not create multiple competing "primary" buttons unless the user
journey genuinely requires them.

CTA text should describe the action.

Prefer:

-   Start free
-   Book a demo
-   Create workspace
-   View documentation
-   Try the calculator

over vague:

-   Get started
-   Learn more
-   Discover
-   Explore

when a more specific label is possible.

------------------------------------------------------------------------

# 18. Cards Standard

Cards should exist because they represent a meaningful grouping.

Before creating a card, ask:

> Would this information be clearer without a box around it?

If yes, remove the card.

Avoid:

-   cards inside cards inside cards
-   identical cards repeated endlessly
-   cards with identical padding and shadows
-   decorative cards with almost no information

------------------------------------------------------------------------

# 19. Hero Standard

The hero should communicate the product quickly.

A good hero usually contains:

1.  What the product is
2.  Who it is for or what problem it solves
3.  Primary action
4.  Supporting evidence or product visual

Avoid filling empty space with:

-   radial orbs
-   dot grids
-   random sparkles
-   giant gradients
-   meaningless floating shapes

If the product has a UI, consider showing it early.

------------------------------------------------------------------------

# 20. Footer Standard

The footer should feel complete and trustworthy.

Include only relevant information, but commonly:

-   product links
-   company links
-   support/contact
-   documentation
-   legal links
-   privacy
-   terms
-   social links when relevant

Do not create a giant footer simply because a template has one.

------------------------------------------------------------------------

# 21. Component Architecture

The code should support the design system.

Prefer reusable components for:

-   buttons
-   inputs
-   cards
-   badges
-   navigation
-   typography
-   spacing
-   dialogs
-   tables
-   alerts
-   empty states

But do not abstract components so aggressively that every unique section
becomes impossible to customize.

Use semantic names.

Bad:

`Box2`, `Card3`, `SectionThing`, `BlueContainer`

Better:

`PricingComparison`, `FeatureList`, `EmptyState`, `ProductPreview`,
`PrimaryButton`

------------------------------------------------------------------------

# 22. Implementation Rules for AI Coding Agents

## Before coding

Perform an audit and write down:

-   current visual strengths
-   current visual weaknesses
-   generic/template signals
-   accessibility problems
-   responsive problems
-   missing product states
-   inconsistent tokens
-   duplicate components
-   misleading content
-   fabricated-looking content
-   opportunities to show real product evidence

Do not immediately rewrite the entire application.

## During coding

-   Reuse existing functionality.
-   Preserve routes and working interactions unless the task requires
    changes.
-   Avoid unnecessary dependencies.
-   Prefer existing project conventions.
-   Keep components maintainable.
-   Keep data flow intact.
-   Do not replace real content with placeholders unless necessary.
-   Do not create fake content to make the page look fuller.
-   Avoid huge CSS overrides that fight the existing system.
-   Centralize repeated design tokens.

## After coding

Perform a visual QA pass.

Check:

-   desktop
-   tablet
-   mobile
-   keyboard navigation
-   focus states
-   reduced motion
-   contrast
-   overflow
-   long text
-   loading
-   empty
-   error
-   success
-   disabled states

Then perform the **genericity test**:

> If the brand name, logo, and copy were removed, would this still look
> like a generic AI startup template?

If yes, make the visual structure more product-specific.

------------------------------------------------------------------------

# 23. Anti-Pattern Replacement Map

  If you see this             Consider replacing it with
  --------------------------- ---------------------------------------------
  Giant gradient hero         Product evidence + restrained background
  Three feature cards         One workflow or product demonstration
  Generic icon cards          Screenshot, diagram, or specific capability
  Fake testimonial            Real evidence or nothing
  Bento grid                  Content-driven composition
  Purple/black AI aesthetic   Brand-derived palette
  Sparkle icon                Specific AI capability indicator
  Radial orb                  Product visual or whitespace
  Dot grid                    Meaningful diagram or clean background
  Checkmark wall              Specific capabilities
  Three pricing cards         Actual pricing model
  Fake terminal               Real code/product workflow
  Glassmorphism               Clear surface hierarchy
  Huge shadows                Borders and tonal contrast
  Excessive pills             Role-based radius system
  Hover gimmicks              Subtle interaction feedback
  Emoji decoration            Product-specific visual language
  Generic headline            Specific outcome
  Fake social proof           Authentic proof
  Decorative animation        Functional motion

------------------------------------------------------------------------

# 24. A Better Landing-Page Recipe

Do not automatically use the following structure, but use it as a
decision framework:

## Section 1 --- Immediate understanding

State:

-   product category
-   audience
-   primary outcome
-   primary action

## Section 2 --- Product evidence

Show the actual product.

## Section 3 --- How it works

Explain the real workflow.

## Section 4 --- Why it matters

Connect capabilities to user outcomes.

## Section 5 --- Proof

Use real customers, metrics, examples, integrations, or case studies
when available.

## Section 6 --- Objections

Address actual concerns:

-   security
-   setup
-   compatibility
-   migration
-   pricing
-   limitations

## Section 7 --- Final action

Make the next step obvious.

## Footer

Complete the trust and navigation layer.

------------------------------------------------------------------------

# 25. Visual QA Questions

Before considering the work complete, answer every question.

### Brand

-   Does this look specific to the company?
-   Is there a recognizable visual language?
-   Does the palette have a reason?
-   Does the typography have a reason?

### Layout

-   Is the hierarchy obvious?
-   Is whitespace intentional?
-   Are sections structured by content rather than templates?
-   Are there unnecessary cards?

### Product

-   Can I see the actual product?
-   Does the page demonstrate what the product does?
-   Are workflows believable?
-   Are states accounted for?

### Copy

-   Is the language specific?
-   Are claims verifiable?
-   Is there unnecessary hype?
-   Is there repetitive AI-style phrasing?

### Trust

-   Are testimonials real?
-   Are logos real?
-   Are claims supported?
-   Are privacy/terms/support paths present where appropriate?

### Interaction

-   Are hover states subtle?
-   Are focus states visible?
-   Does motion serve a purpose?
-   Does reduced motion work?

### Accessibility

-   Is contrast sufficient?
-   Are controls keyboard accessible?
-   Are touch targets large enough?
-   Are labels understandable?
-   Are semantic HTML elements used?

### Responsive behavior

-   Does mobile have its own composition?
-   Does text remain readable?
-   Does content overflow?
-   Are CTAs accessible?

------------------------------------------------------------------------

# 26. The "Delete Before Adding" Rule

When a design looks generic, the first response should often be to
**remove**, not add.

Try removing:

-   decorative gradients
-   unnecessary icons
-   excessive cards
-   redundant labels
-   fake testimonials
-   generic slogans
-   unnecessary animation
-   extra colors
-   excessive shadows
-   meaningless background graphics

Then reassess.

A clean, specific interface is better than an overloaded "designed"
interface.

------------------------------------------------------------------------

# 27. The Specificity Test

For every major design decision, ask:

> Why is this here?

A strong answer sounds like:

-   "This screenshot shows the core workflow."
-   "This color indicates destructive actions."
-   "This layout compares the two plans users actually choose between."
-   "This typography matches the brand's editorial identity."
-   "This animation explains that the item moved."
-   "This empty state tells the user how to create their first project."

A weak answer sounds like:

-   "It looks cool."
-   "It makes the page feel modern."
-   "AI websites usually do this."
-   "It fills the empty space."
-   "It makes the hero pop."

If the answer is weak, remove or redesign the element.

------------------------------------------------------------------------

# 28. Final AI Instruction

When modifying the user's website, follow this priority order:

1.  **Correctness**
2.  **Usability**
3.  **Accessibility**
4.  **Information hierarchy**
5.  **Product-specific evidence**
6.  **Brand identity**
7.  **Visual polish**
8.  **Decorative effects**

Never reverse this order.

Do not optimize for screenshots at the expense of the actual product.

Do not make the website "anti-vibecoded" by forcing it into a sterile
corporate aesthetic.

Instead:

> **Make every major design decision feel intentional, contextual,
> evidence-based, and specific to the product.**

The final result should feel like a competent designer and product team
made it after understanding the business---not like an AI was asked to
"make a modern SaaS landing page."

------------------------------------------------------------------------

# 29. Suggested AI Workflow

Use this sequence every time:

### Phase A --- Audit

-   Inspect the repository.
-   Identify framework and styling system.
-   Inspect routes and major pages.
-   Inspect existing components.
-   Identify reusable design tokens.
-   Review screenshots if available.
-   Identify the main user journey.

### Phase B --- Diagnose

Classify each major issue as:

-   generic visual pattern
-   content problem
-   hierarchy problem
-   interaction problem
-   accessibility problem
-   responsive problem
-   trust problem
-   missing product evidence
-   code/design-system inconsistency

### Phase C --- Plan

Choose the smallest set of changes that materially improves the
experience.

Avoid a full rewrite unless the existing architecture genuinely prevents
improvement.

### Phase D --- Implement

Make the changes using reusable components and semantic design tokens.

### Phase E --- Validate

Check the page visually and functionally at realistic viewport sizes.

### Phase F --- Refine

Remove anything that still looks decorative, generic, redundant, or
unexplained.

### Phase G --- Final test

Ask:

> Does this feel like a real product with a real design system, or like
> a collection of fashionable UI patterns?

Only ship when the answer is the former.

------------------------------------------------------------------------

# 30. One-Sentence Rule

**If an element exists because "AI websites usually have it," remove it;
if it exists because this product and its users genuinely need it, keep
it and make that reason obvious.**
