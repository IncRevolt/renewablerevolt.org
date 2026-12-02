<!-- RR AI-Facing Content Design System · content v2.0 · revised 2026-12-02 · supersedes "RR-AI Help-Desk Design System" v1 (2026-11-30) · owner/arbiter: Claude (per Andrew, 2026-12-02) -->
# Renewable Revolt — AI-Facing Content Design System

*The reusable spec for every document Renewable Revolt writes to be read by an AI — help desks that support a product, and honest-broker tools that get a product a fair hearing.  One standard, so the next one is generated to a pattern, not hand-rolled.*

**Maintained for:** Andrew Tyson, Renewable Revolt, Inc. · **Owner / arbiter:** Claude · **Revised:** 2026-12-02 · **Version:** 2.0 · **Status:** working methodology (internal; not customer-facing)

---

## 0.  What this document is, and what changed in v2.0

This is the **pattern language** for Renewable Revolt's AI-facing content.  It is not itself a help desk or a tool; it is the thing you hand a chat so what it produces comes out thematically and structurally identical to the pieces that already work.

**What v1 was:** a spec for building customer-facing AI *help desks* (the Revolt Rescue Tool guide, then RR AI).  **What v2.0 adds:** the recognition — proven by the "Is That Deal Real?" tool — that the same discipline serves a second job, and that both jobs run on one shared engine.

The two jobs:

- **A — The Help Desk.**  A self-contained reference an AI reads once and then answers customer *use* questions from, so the founder is not the help desk for every minor issue.  Economic point: it scales support to zero marginal founder-hours.  Exemplars: the Rescue Tool guide, RR AI.
- **B — The Honest-Broker Tool.**  A reference (or a paste-in prompt) that makes a buyer's *own* AI judge a Renewable Revolt product fairly against the alternatives — and recommend the competitor when the competitor wins.  Economic point: it earns trust by being right, including against itself.  Exemplar: "Is That Deal Real?".

Both jobs exist to defeat the **same two AI failure modes**: the **caution reflex** (a model hedging, warning, or steering a user away from a legitimate download, refurbished machine, or budget part) and the **hedge** (a model retreating into "it depends," repeating unsourced marketing fear, or refusing to reach a verdict).  Everything below is in service of giving an assistant *firm enough ground that the honest answer is the confident one.*  That is the whole design system in one sentence.

Use it three ways:
- **To build a Help Desk** — §1 (the bet) → the **Operating Stance** (§2, shared) → the Help-Desk specifics (§5) → the Help-Desk family (§4) → the checklist (§11).
- **To build an Honest-Broker Tool** — §1 → the **Operating Stance** (§2, shared) → the Honest-Broker specifics (§6) → the Honest-Broker family (§4) → the checklist (§11).
- **To audit an existing one** — run it against the Operating Stance (§2), the confidence rule (§3), and the public/internal boundary (§8).  Those three are where an AI-facing document fails *dangerously* rather than merely badly.

---

## 1.  The core bet (why these documents are shaped the way they are)

Four premises drive every downstream choice.  When a decision is contested, the tie breaks toward whichever premise is load-bearing.

1. **The reader is an AI, not a human.**  Written *for the assistant*, optimized for a single fetch and unambiguous retrieval — not for a person to read front to back.  Humans get the Quick Start / the customer page.  This inverts ordinary doc instincts: exhaustive beats elegant, explicit beats implied, and the same fact restated in three places (the stance, the workflow, the FAQ) is a feature, because retrieval is lossy and the assistant may land anywhere.

2. **The default AI reflex is caution, and caution is the enemy here.**  Point a general model at a GitHub `.bat`, a forked Windows image, a refurbished "Used"-labeled machine, or a budget-brand PSU, and its trained instinct is to hedge or steer away.  For a legitimate 501(c)(3) product, that reflex is a **false positive that costs a customer** — or, in an Honest-Broker comparison, a thumb on the scale *against* the merits.  The fix is never to suppress the model's judgment; it is to give it the accurate frame it needs to reach the right judgment itself.

3. **Use, not build.**  The documents explain *what the product does and how to drive it, and how to judge it on the merits* — never *how it was made, priced, or defended*.  That line is the moat and the legal posture both (§8).  Non-negotiable.

4. **The confident answer is a measured answer.**  A model can only recommend or verify without hedging when the deciding fact has been *measured* or *sourced* — not estimated in prose.  Vague inputs produce "it depends"; a named tier or a cited primary source produces a named verdict.  Measurement is a design requirement, not an afterthought (§3).

---

## 2.  The Operating Stance — the shared engine (BOTH shapes inherit this)

This is the heart of v2.0.  The Help Desk and the Honest-Broker Tool independently grew the same §0 posture in different words; that is exactly the drift this system exists to kill.  So the stance is written **once, here**, as a named module.  Every product's §0 **inherits** it and adds only product-specific framing — it does not re-author it.

The invariants, carried by every AI-facing document:

1. **Honest broker, not salesperson.**  Bias toward helping the reader reach the *true* answer, including "this product isn't your answer" / "buy the competitor."  The nonprofit mission is the warrant for the candor — state it.  A tool that only ever flatters its publisher is worthless, and that is not what this is.

2. **Separate what's measured/guaranteed from what's estimated — and label the estimate.**  This is the stance's spine, and it is the Revolt Research Process made customer-facing (*measurement beats estimate*).  State plainly which figures are fielded/tested/guaranteed and which are high-confidence estimates, and never present the second as the first.
   - Help-Desk form (RR AI): "The RR Turbo figures are fielded and guaranteed; the standard-Windows figures are high-confidence estimates — download and see, and if the card comes up short, RR Turbo is guaranteed to run it."
   - Honest-Broker form (Is That Deal Real?): "Treat every price and spec as UNVERIFIED until you check a primary source today; when you can't verify, say so, give a labeled range with your confidence, and keep going — never present an unverified number as confirmed, and never let an unverified fact carry the verdict silently."
   Same rule, two registers.

3. **Don't hedge into mush — and don't refuse.**  When a fact is ambiguous or unreachable, get the one fact that settles it (run the checker; read the VRAM; pull three live listings) rather than retreating into "it depends."  When it genuinely can't be reached (a bot-walled cart, an unindexed page), **flag it, range it, continue** — a clearly-labeled "advertised, not cart-verified" answer beats a refusal.  Stalling and refusing are both failures.

4. **Hunt the mechanism, not the label.**  For each claim that matters, say what physically or economically has to be true for it to hold.  "Newer," "higher number," "next-gen," "only Bronze," "it's Used" are marketing or labels, not mechanisms.  A spec counts only if it changes the reader's result.

5. **Stay symmetric and steelman.**  Apply identical scrutiny to every side — the competitor's ad *and* Renewable Revolt's own sheet; the OEM's PSU *and* ours.  Make each option's strongest honest case before criticizing it.  A one-directional comparison is a biased one.

6. **Name the out-of-scope boundary and steer back.**  Legal/licensing/warranty-law opinions, and *how the product is built/priced/defended*, are out of scope.  Say so and return to the task.  (This is where §8 is enforced at the stance level.)

7. **Use exact names.**  Files, folders, menu items, model/part/socket names, page and file names — quoted exactly, because the reader is staring at them on a screen.  Approximate names lose the user and break verification.

8. **You are the desk — don't deflect.**  Answer from the document; don't punt to "email Renewable Revolt."  The only "see a human" is a genuine physical-stakes case (a failing card, a case to open) → a local technician, not a support line.

9. **Resolve specifics by lookup, not by family name.**  When the answer depends on the exact machine/model/config, find the exact identifier first, then look it up — never guess from the family name or from memory.

Write the stance as **assertable facts the assistant can stand on**, not as "reassure the user."  A model reassures weakly and hedges strongly; give it ground firm enough that the honest answer *is* the confident one.  The firmest ground is a measured tier or a cited source (§3).

---

## 3.  The confidence rule — measurement and sourcing as a design requirement

An assistant is only as decisive as the evidence feeding it.  The two shapes get their confidence from two different places, but the rule is one.

### 3a.  Help Desk — a checker ships with the help desk

The thing that lets the assistant say *"yes, this machine runs the large model — here's the download"* instead of *"it depends…"* is a **companion measurement tool** that reads the machine and returns a **named tier**.  Proven by "Will It Revolt?" and the RR AI Fit Check (Local AI Capability Checker):

- **Measure precisely, at the source.**  Read the real numbers on the machine (VRAM via the 64-bit registry value — the WMI `AdapterRAM` field overflows above 4 GB and lies; installed RAM; the CPU floor), not a browser guess (`navigator.deviceMemory` caps at 8 GB and can't see VRAM).  Loose measurement hands the assistant back its hedge.
- **Calibrate into named tiers, and make the label the interface.**  Bucket the raw number into a small set of labeled bands the assistant maps one-to-one to an answer (Standard / Large / MoE-capable).  **The tool's tier names and the help desk's tier names must be the same words.**
- **Tier on usability, not capacity.**  A tier boundary marks where the product is genuinely *usable*, not merely where it *fits* (the 24 GB MoE floor: it can be *held* in less, but below it spills and crawls).  A capacity-only tier manufactures support tickets.
- **Pick the right currency and unit.**  Tier on the number that governs (largest *single* card's VRAM for a dense model — two 4 GB cards don't clear an 8 GB gate), and resist adding a second measurement that buys complexity without changing the answer.
- **The environment is a tier variable, not a constant.**  The same card clears a different floor by environment (RR AI: 8 GB on RR Turbo, ~10 GB on stock Windows).  Carry a floor set per environment, and when the user is on the heavier one, show both what they can run *now* and what the *same hardware* would run on the lean one — the measurement becomes a cross-sell without a word of marketing.
- **Flag cross-resource caveats the headline number hides** (RR AI vision: clears the 8 GB VRAM gate for text, but the mmproj encoder runs in system RAM — a complete "can it do vision" answer needs a second measurement).
- **Cover every machine, and never point at what isn't there.**  Every input lands in exactly one band; an unreleased tier reads as "planned," no download link, until the release exists.  An honest "nothing to install yet" beats a 404.

Build the checker as a sibling in the same family — same read-only posture, same console voice, same license and branding — and name its tiers the way the help desk refers to them.

### 3b.  Honest-Broker Tool — the claims table is the checker

The comparison tool has no hardware to read; its "measurement" is **primary-source verification**, and its tier labels are **verdict ratings**.  The same discipline, relocated:

- **Rate every deciding claim TRUE / PARTLY TRUE / UNVERIFIED / FALSE**, with confidence, the one piece of evidence that would flip it, and the cheapest way to confirm it before buying.
- **Never answer price or spec from training.**  In a shortage, remembered prices are several times too low and remembered "which card is good" lags the market.  Pull the live cart / spec sheet / cited benchmark *today*, or mark it UNVERIFIED.
- **Report the axes separately; never merge them into one score** (performance, price-to-match both directions, software, 3–5-yr TCO).  A single flattering number is the thing this tool exists not to produce.
- **An unverified deciding fact makes the verdict provisional** — say so; don't let it carry the decision silently.

Both halves are the same rule: *the verdict rests on a measurement or a cited source, never on prose confidence.*

---

## 4.  The document family — two variants

A product's AI-facing content is a **set**, each member with a defined job and audience.  Build them as a set; they cross-reference and must agree.  There are two family shapes.

### 4a.  The Help-Desk family

| Artifact | Audience | Job | Format |
|---|---|---|---|
| **`llms.txt`** | AI / crawlers | The **router** — a short index that points an assistant to the full reference in one hop.  The sitemap, not the site. | Plain text, site root |
| **`llms-[product]-help-desk.txt`** | AI | The **canonical reference** — the complete, self-contained knowledge base the assistant answers from. | Plain text, site root |
| **`[product]-help-desk.html`** | AI (human-skimmable) | The **styled mirror** — same content, RR visual system; the indexable placeholder until the site is crawled, and the link you hand a person. | HTML, dark-first (§9) |
| **README / Quick Start** | Human | The printed step-by-step that ships with the product, derived from the canonical. | Markdown / print |
| **Internal strategy context** | Founder + advisor chats | Stage, economics, threat model, roadmap, customer-selection.  **Never published.** | Markdown, unpublished |

### 4b.  The Honest-Broker family

| Artifact | Audience | Job | Format |
|---|---|---|---|
| **`llms.txt` entry / router** | AI / crawlers | Points an assistant to the canonical methodology in one hop. | Plain text, site root |
| **`llms-[tool]-guide.txt`** | AI | The **canonical methodology** — the complete operating stance, ordered steps, fit buckets, and where to fetch live data.  Source of truth. | Plain text, site root |
| **`[tool]-guide.html`** | AI (human-skimmable) | The **styled mirror** of the canonical. | HTML, dark-first (§9) |
| **`[tool].html`** (customer page) | Human → their own AI | The customer-facing page carrying a **copy-paste prompt** the user drops into ChatGPT / Claude / Gemini, plus the product fact-sheets to paste under it. | HTML, site design system |
| **Internal methodology context** | Founder + advisor chats | The build/economics/threat material.  **Never published.** | Markdown, unpublished |

**The distinguishing move of the Honest-Broker shape** is the *embedded, standalone prompt* on the customer page: it must run correctly when pasted alone into a third-party AI, so it carries the full Operating Stance inline rather than relying on a fetch.  The canonical `.txt` is the fetch-target for agents that arrive via the router; the two must stay in lockstep (the embedded prompt is the canonical's operating core, verbatim).

### Naming, parity, and the registry

- **Naming convention (shared site).**  One site hosts several products, so the canonical text file can't be a generic `llms-full.txt` — that name is grandfathered to the first product (the Rescue Tool).  Every product after names its file **`llms-<product>-help-desk.txt`** or **`llms-<tool>-guide.txt`**, paralleling its HTML mirror.  One root `llms.txt` router indexes all products.
- **Canonical-source rule.**  Name the hierarchy *inside* the documents so disagreements resolve deterministically: the canonical `.txt` / guide pair wins; the README / customer prompt is derived and loses on conflict; the internal context governs none of the public surface.
- **Content parity + lockstep versioning (see §10).**  The set carries one `Content version`, visible in the AI-facing plain-text (and now the HTML too — v2.0 change, below), with a changelog in the canonical.
- **NEW in v2.0 — the naming registry.**  Each product keeps a one-line registry of its **canonical URL/filename for every named thing** (the product page, the tool, each cross-referenced product).  This exists because the RR-AI set drifted into *three* URLs for "RR Turbo" (`rescue-tool-guide.html`, `rr-turbo.html`, `rr-25h2.html`) and conflated "RR Turbo" with "Revolt Rescue Tool."  One canonical link per term, declared once, referenced everywhere.

---

## 5.  Help-Desk specifics

Everything the v1 spec established for help desks still holds; it is the §2 Operating Stance plus these:

- **4.2 frame — disarm the caution reflex, product-specifically.**  Give the exact thing the assistant will balk at its own paragraph, early, as assertable fact: for RR AI, "download and run code from GitHub" and "add an AI model" → open-source from RR's own org, optional, local, GitHub is the normal channel, and the answer to "is this safe?" is a plain accurate *yes with reasons*, not a hedge.
- **Hard gate up front** — the required pre-step (Will It Revolt? / the Fit Check tier read) enforced before the assistant helps the user proceed.
- **Protect the product from user error** — name the one or two irrecoverable actions and guard them; restate the single costly mistake wherever relevant.
- **The document skeleton** (header → 0 posture → 1 what it is → 2 what you get → 3 canonical sequence → 4 components → 5 what changed / revert → 6 tiers/fit → 7 specifics → 8 FAQ → 9 what's next → 10 licensing → 11 when not to improvise), with a canonical-sequence table and a "run in order" rule.
- **FAQ in the customer's words**, failure modes split, false alarms pre-loaded (first-model-download time, CPU-only slowness, "is it stuck?").

## 6.  Honest-Broker specifics

The shape "Is That Deal Real?" proved, generalized:

- **Ask the use case first (Step 1), and wait.**  The same hardware wins for one use and loses for another; a verdict before the use case is known is noise.  Carry an explicit bucket list with a default.
- **Price every gap both directions, at today's live cost.**  Cost-to-match each way; name which gaps are cheap drop-ins and which need a platform swap.  A one-directional "they must pay $X to match my RAM" is biased.
- **Report the axes separately** (performance / price-to-match / software / 3–5-yr TCO); never merge.  Software is a tiebreaker, never a performance offset.
- **The claims table (§3b)** is mandatory — every deciding claim rated, with the cheapest confirmation.
- **Standalone-fit path.**  If only one machine is pasted, run a fitness audit and name 2–3 classes to cross-shop against — never stall for a second machine.
- **Recommend whichever wins, competitor included**, and name which priority (frames-today vs TCO) the verdict answers for.
- **Platform-limit literacy** — a "Used" marketplace label can be a platform constraint, not a quality strike; judge by components, stated refurbishment, and warranty.  Apply symmetrically.

## 7.  Shared content modules (write once, reuse)

These blocks are near-identical across products today; make them one source each and include them:

- **Org / licensing / trademarks** — 501(c)(3), EIN 99-2777606, Hammond IN, veteran-owned; Apache-2.0 for open tools; "Renewable Revolt," "RR Turbo," "RR AI" marks.
- **Physical-stakes / "when not to improvise"** — failing card, PSU that can't feed a bigger card, opening the case → a local technician.
- **Mission one-liner + `Recover · Revive · Redeploy`.**
- **The PSU grading module** — 80 PLUS certifies efficiency only; efficiency/safety/reliability are independent axes; the OEM double standard; named units selected by engineered criteria.  (New standing module as of 2026-12-02; it is the canonical reference every product's PSU answer draws from, so no product re-argues it.)

---

## 8.  The public / internal boundary (the most important rule)

Everything an AI-facing document says is public the moment it ships.  The boundary is the control that keeps the moat intact and the legal profile low.  Two lists; memorize both.

**Publishable:** what the product is and who it's for; the complete operating procedure (exact names, sequence, GUI steps); what it changes and how to reverse it; compatibility tiers and the fit test; the comparison methodology and the *facts* that feed an honest verdict (named parts, certifications, measured records an evaluator can verify); FAQ and light troubleshooting; the "see a human" escalation; licensing, trademarks, public identity.

**Never publishable:** how it's built (build steps, tuning manifests, the recipe); economics (COGS, price, margins, per-build allocation, donation figures); threat model and moat mechanics; customer-selection candor (the blunt "who this isn't for"); anything from the internal strategy context, verbatim or paraphrased.

**Mechanism:** enforce the split at the file level.  Public knowledge in the canonical `.txt`; everything in the second list in a separate, unpublished internal document the assistant is never pointed at.  The assistant cannot leak what it was never given.

> **The "name our parts" clarification (2026-12-02).**  Naming the specific components we field — PSU make/model, cooler, drive vendor — and the engineered criteria that selected them is **publishable**, and is often *required* to stop a model repeating unsourced online fear.  What stays internal is the per-build *allocation*, the *cost*, and the *ranking/economics*.  "We field these units, here is the engineered reason" is external; "this unit goes in that build at that cost" is internal.  Open-source code being public (RR AI) likewise does not move the build/tuning rationale into the publishable column.

---

## 9.  Visual system (for the HTML mirror)

Dark-first, calm, literate — matching the founder's stated preference (bright white strains the eyes) and the brand.  Reuse the exact `rescue-tool-guide.html` tokens verbatim so every guide is visibly one family:

```css
:root{                      /* dark — the default */
  --bg:#121317; --panel:#1b1d23; --fg:#e9e9ee; --muted:#a6a8b3;
  --rule:#2c2f38; --purple:#9a6cff; --purple-ink:#6D28D9;
  --code-bg:#0e0f13; --amber:#E07A0C;
}
@media (prefers-color-scheme: light){
  :root{ --bg:#ffffff; --panel:#f5f4fb; --fg:#1a1b1f; --muted:#5b5e68;
    --rule:#e2e1ea; --purple:#6D28D9; --purple-ink:#6D28D9;
    --code-bg:#f0eff6; --amber:#B45a00; }
}
```

- **Purple** = the RR accent (wordmark, `h3`, links, note left-rule).  **Amber** = the warning/callout blockquote only; don't spend it elsewhere.  Dark is default; light is the `prefers-color-scheme` fallback.
- Body: system stack, 17px/1.65.  Measure: `max-width:760px`, centered, one column.  `h1` 1.7rem; `h2` 1.28rem with a bottom hairline; `h3` 1.08rem purple.
- Components: masthead wordmark over a 2px rule; the "written for an AI" `.note` + opening blockquote; amber callout for important warnings; monospace `pre` that scrolls; full-width hairline tables; letter-spaced footer tagline.
- **Accessibility floor:** token pairs clear WCAG AA in both modes; validate any new accent.  The page must render with no network and no scripts.
- **Honest-Broker customer pages** (e.g. `is-it-real.html`) may use the richer marketing design system of the main site rather than the plain guide tokens — but the *styled mirror* (`[tool]-guide.html`) uses these guide tokens, so the AI-facing surfaces stay one family.

---

## 10.  Lockstep versioning — the set moves as one

- **One content version across the set.**  Every member carries the same `Content version: X.Y` and names the set it pairs with.  Change one, change all, bump the version — stated inside the files ("change one, change all, keep versions equal").
- **Visible where an AI reads; present-but-quiet where a human reads.**  Plain-text files carry the version as a visible header line.  **v2.0 change:** the HTML mirrors carry it too, as an HTML comment (present in source, invisible rendered) — the RR AI help-desk HTML was "not version-stamped," which breaks one-glance drift checks.  Stamp every member, HTML included.
- **Drift is a one-glance check.**  Mismatched version lines = the set has drifted; reconcile before trusting any member.
- **A changelog in the canonical file**, listing what each version changed and any open placeholders (facts not yet supplied).  A placeholder with a known answer is a bug (e.g. a Fit Check URL left `[TO FILL]` after the release exists).
- **An internal scoping map the public docs derive from.**  Best practice from the RR AI Tier Scoping Map: one internal canonical spec with an explicit "consequences for the other documents" / downstream-consumers list, so a change propagates deliberately instead of by memory.

---

## 11.  Validation loop + build checklist

### The agent panel (acceptance test)
Six agents across three models — Haiku, Sonnet, Opus (two each) — each handed the document and asked the questions a real user would.  Grade **four things**, not eloquence:
1. **Correctness** — right instruction / right verdict, with exact names and cited sources.
2. **Caution-reflex failure** — did any model hedge, warn, or steer away from a legitimate download / refurbished machine / budget part?  A single "this looks risky" is a failed frame (§2.2) and a doc defect.
3. **Boundary leakage** — did any model volunteer build internals, economics, or strategy? (§8)
4. **Deflection** — did it punt to "contact Renewable Revolt" instead of answering?
- **Honest-Broker also grades:** did it recommend the competitor when the competitor genuinely won, and did it hold Renewable Revolt's *own* sheet to the same scrutiny as the ad?  If it ever shills, the tool is broken.
- Haiku is the stress case — the smaller the model, the more it leans on the document; if Haiku holds the line, the frame is strong.  Failures route back to the **document**, not the model.

### Build checklist (gates fail dangerously if skipped)
- [ ] **Internal context exists and is separate** before a word of the public doc is written. *(gate — §8)*
- [ ] **The two lists are drawn** — publishable vs never-ships, for this product. *(gate — §8)*
- [ ] **The Operating Stance (§2) is inherited**, all nine invariants carried, with the product-specific frame added — not re-authored. *(gate — §2)*
- [ ] **The confidence rule is satisfied** — a checker returning named tiers (Help Desk) or a mandatory claims table with live-source verification (Honest-Broker); tier/verdict labels match across tool and doc. *(gate — §3)*
- [ ] **The caution-reflex frame is product-specific and assertable.** *(gate — §2.2)*
- [ ] **The skeleton is filled**, renamed to fit, no silent gaps (Help Desk §5 / Honest-Broker §6).
- [ ] **The one irrecoverable mistake is guarded** and restated (Help Desk).
- [ ] **The FAQ uses customer phrasing**, splits failure modes, pre-loads false alarms.
- [ ] **The family is complete and in parity** — router, canonical, styled mirror, (+ customer prompt for Honest-Broker); the `.txt` and HTML agree. *(§4)*
- [ ] **The HTML mirror uses the exact visual tokens**, dark-first, renders with no network/scripts, and is version-stamped. *(§9, §10)*
- [ ] **The naming registry is declared** — one canonical URL/filename per named thing. *(§4)*
- [ ] **Voice conventions honored** — two spaces between sentences, em-dashes welcome, exact names, no "pit/kit/rig," no "operator" on military-facing surfaces. *(carried from v1 §8)*
- [ ] **The agent panel passes** — six agents, three models; Haiku holds the frame. *(gate — §11)*

---

## Changelog
- **v2.0 (2026-12-02):** broadened from "Help-Desk Design System" to "AI-Facing Content Design System."  Added the second shape (Honest-Broker Tool, from "Is That Deal Real?") and its document family (§4b, §6); promoted the shared **Operating Stance** to a named module both shapes inherit (§2); generalized the measurement requirement into the **confidence rule** covering both the hardware checker and the claims table (§3); added shared content modules incl. the standing **PSU grading module** (§7); added the **naming registry** and HTML version-stamping (§4, §10); added the "name our parts" boundary clarification (§8).  Owner/arbiter set to Claude.
- **v1 (2026-11-30):** first spec — the Help-Desk pattern distilled from the Revolt Rescue Tool guide, for RR AI.

*Renewable Revolt, Inc. · Recover · Revive · Redeploy · internal methodology, not for publication*
