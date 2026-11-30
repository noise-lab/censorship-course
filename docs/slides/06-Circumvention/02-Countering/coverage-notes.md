# 06-Circumvention/02-Countering — instructor notes

Deck for the second Ch. 6 lecture. Its narration becomes the text of book Ch. 6, "Taking
Back Control," which is organized by kind of control, one section per kind, mirroring the
earlier chapters: §6.2 getting around technical controls (the circumvention lecture), §6.3
countering platform controls, §6.4 countering legal controls, §6.5 countering economic
controls. The deck answers a reviewer's question: Ch. 6's tools defeat Ch. 2's network
controls, so what counters the platform, legal, and economic controls of Ch. 3 and Ch. 4?

## Structure (restructured Nov 29, 2026)

The earlier version (Nov 5, 2026) was organized around "seven levers" with a merged
legal-and-economic section. It is now one section per kind of control, each with the same
internal skeleton so the transcript maps onto book subsections:

1. what this kind of control looks like (one slide recapping the earlier chapter);
2. who can act: the individual, a collective, an institution;
3. the levers, one slide each;
4. one worked case;
5. the limits: what the levers cannot reach.

Slide list (38 slides: title, 5 dividers of which one carries content, 32 content slides):

| # | Slide | Book |
|---|---|---|
| 1 | Title | Ch. 6 |
| 2 | You Cannot Tunnel Around a Recommender | 6.1 |
| 3 | Four Kinds of Control, Four Kinds of Counter | 6.1 |
| 4 | Who Can Act (diagram) | 6.1 |
| 5 | Getting Around Technical Controls: Where We Got To (divider with content) | 6.2 |
| 6 | Countering Platform Controls (divider) | 6.3 |
| 7 | Platform Controls: What They Look Like (diagram) | 6.3.1 the control |
| 8 | Who Can Act Against Platform Controls | 6.3.2 who can act |
| 9 | Lever: Audit From the Outside | 6.3.3 levers |
| 10 | Lever: Make the Platform Open the Box (diagram) | 6.3.3 |
| 11 | Lever: Make the Platform Report | 6.3.3 |
| 12 | Lever: Appeal the Decision (diagram) | 6.3.3 |
| 13 | Lever: Leave (Competition, Interoperability, Federation) | 6.3.3 |
| 14 | Case: Appeals Centre Europe | 6.3.4 case |
| 15 | Limits of Countering Platform Controls (GIFCT capture) | 6.3.5 limits |
| 16 | Countering Legal Controls (divider) | 6.4 |
| 17 | Legal Controls: What They Look Like (diagram) | 6.4.1 |
| 18 | Who Can Act Against Legal Controls | 6.4.2 |
| 19 | Lever: Make Legal Demands Visible (diagram) | 6.4.3 |
| 20 | Lever: Carve Out Exceptions | 6.4.3 |
| 21 | Lever: Contest a Takedown (youtube-dl) (diagram) | 6.4.3 |
| 22 | Lever: Litigation and Advocacy Cut Both Ways | 6.4.3 |
| 23 | Lever: Archiving (Keep a Copy) | 6.4.3 |
| 24 | Case: Security Research Under §1201 (diagram) | 6.4.4 |
| 25 | Limits of Countering Legal Controls | 6.4.5 |
| 26 | Countering Economic Controls (divider) | 6.5 |
| 27 | Economic Controls: What They Look Like (diagram) | 6.5.1 |
| 28 | Who Can Act Against Economic Controls | 6.5.2 |
| 29 | Lever: Regulate the Price (Zero Rating) (diagram) | 6.5.3 |
| 30 | Lever: Notice, Appeal, Diversify (Demonetization) | 6.5.3 |
| 31 | Lever: Alternative Rails and Self-Hosting (Cutoffs) (diagram) | 6.5.3 |
| 32 | Lever: Competition Law as a Counter | 6.5.3 |
| 33 | Case: Payment Rails Curate a Game Store (TechCrunch capture) | 6.5.4 |
| 34 | Limits of Countering Economic Controls | 6.5.5 |
| 35 | Putting It Together (divider) | 6.6 |
| 36 | Which Lever for Which Control | 6.6 |
| 37 | Discussion | — |
| 38 | Takeaways | 6.6 |

### What moved where

- "Taking Back Control: Three Kinds of Control" and "Different Controls, Different
  Counters" merged into "Four Kinds of Control, Four Kinds of Counter" (technical row
  added, columns now what it blocks / who imposes it / what the counter looks like).
- "Seven Levers" removed; its closing question ("who pulls it, who pays for it, who does
  it leave out?") now closes each section's "Who Can Act" slide.
- "Who Can Act" diagram is new (built from facts already on the deck and the circumvention
  deck's "Who Pays for Circumvention?").
- Levers 1–5 (audit, data access, transparency, appeal, leave) kept with their content;
  "Where Appeal Can't Reach" (GIFCT) folded into the platform limits slide, where it is the
  hard case for every lever. The GIFCT figure corrected from "~408,000 hashes" to "about
  408,000 distinct items (about 2.4M hashes), 39 members," matching the platform deck's
  verified figures.
- "The Chill Is an Asymmetry" is now the legal recap, with the notice-and-takedown flow
  from the legal deck as its diagram.
- "Contesting a Takedown: youtube-dl" is now a lever slide with a timeline diagram.
- "Make Legal Demands Visible" now carries the Lumen pipeline diagram from the measurement
  deck.
- "Carve Out Exceptions" gained fair use (Lenz, from the old youtube-dl notes), safe harbors
  (§512, §230) and anti-SLAPP (from the legal deck); Felten/SDMI moved to the new legal case
  slide.
- New legal case: "Security Research Under §1201" (Felten/SDMI 2001 to the Oct 2024
  renewal), built from facts already on the deck and the legal deck.
- Zero rating, demonetization, and cutoffs are now the economic section's levers; "Competition
  Law as a Counter" is new (DMA interoperability moved here from "Leave," which keeps it too;
  net-neutrality rules; critical-service regulation as an open proposal).
- New economic case: "Payment Rails Curate a Game Store" (Collective Shout, Steam, itch.io,
  Mastercard/Valve, July–Aug 2025), from this deck's cutoff slide plus the paid-prioritization
  deck's vignette.
- New limits slides for each section, built from the limit lines that were previously
  scattered across lever slides, plus Divino Group v. Google (paid-prioritization deck).
- Matrix transposed: four control rows, lever columns.
- Closing "Next" divider removed; the read-along pointer is on the Takeaways slide.
- Section numbers updated: legal is §6.4 and economic is §6.5 (the old deck said §6.4 for both).

### Pictures (10 Graphviz diagrams, 2 captures; 12 of 32 content slides)

- Diagrams (`{dot}` blocks, rendered by Quarto, no image files): Who Can Act; Platform
  Controls recap; DSA Art. 40 flow; appeal route; notice/counter-notice flow; Lumen
  pipeline; youtube-dl timeline; Felten/SDMI timeline; economic controls recap; zero-rating
  jurisdictions; cutoff chain with counters attached.
- Captures, copied from sibling decks (both tracked there; `images/` is gitignored here, so
  **force-add both**):
  - `images/ce-gifct-impact-2025.png` (from `03-Platform/01-Platform/images/`, GIFCT
    "Our Impact in 2025," captured Oct 27, 2026; landmark rule: kept).
  - `images/captures/techcrunch-mastercard-valve.png` (from
    `04-Legal/03-PaidPrioritization/images/captures/`, TechCrunch Aug 3, 2025, captured
    Nov 10, 2026; current-events motivator: refresh when a bigger payment-rail case lands).
- Font gate (Nov 29, 2026): `.smaller` removed from every slide (root 32px, `.smaller`
  0.85em kept in the header for future use); `.larger` on slides 2, 37, 38.

### Cut order to 18 minutes (26-minute version is the full deck)

Cut in this order until the time fits; each section keeps its recap, one lever, its case,
and its limits so the book skeleton survives:

1. Slide 5 (technical recap divider): say the bridge sentence from slide 3 instead.
2. Slide 32 (competition law): fold the DMA line into slide 13 (Leave) verbally.
3. Slide 23 (archiving): mention in the legal limits slide only.
4. Slide 22 (litigation table): keep only the discussion question, asked on slide 37.
5. Slide 11 (make the platform report): the DSA database line moves to slide 10 verbally.
6. Slide 30 (demonetization levers): the case on slide 33 carries the point.
7. Slides 8, 18, 28 (per-section "who can act"): the opening diagram on slide 4 covers them.
8. Slide 36 (matrix): hand out instead of showing.

Never cut: slides 2–4, the three recaps (7, 17, 27), the three cases (14, 24, 33), the three
limits slides (15, 25, 34), and the takeaways.

## Current-events updates made (point 2)
- 2026-11-29 (restructure): no new facts added. Every date and figure below is carried over
  from the Nov 5 build; the two new case slides and the three limits slides were built from
  facts already on this deck or on the platform, legal, and paid-prioritization decks (cited
  in "What moved where"). One correction: the GIFCT figure now matches the platform deck
  (about 408,000 distinct items, about 2.4M hashes, 39 members).
- 2026-11-05 (initial build): all facts below were verified by web search on this date.
  - **Vignette:** Appeals Centre Europe's second transparency report (May 28, 2026).
    - 24,000+ disputes, Apr 2025–Mar 2026.
    - 59% disagreement with the platform where the content was reviewed.
    - 7,300+ default decisions.
  - **DSA Art. 40 status:** delegated act in force Oct 29, 2025; preliminary breach findings against TikTok and Meta on Oct 24, 2025; Commission roundtable to launch the first vetted requests on May 19, 2026 (49 applications). No public record was found of the first data actually delivered.
  - **Santa Clara Principles 2.0:** published Dec 8, 2021.
  - **DSA Art. 17(1):** requires a statement of reasons for (a) visibility restrictions, demotion included, and (b) restrictions of monetary payments.
  - **Federation and interoperability:**
    - Mastodon: about 10.5M accounts and about 785k monthly active users (2026).
    - Bluesky: 47M registered (Oct 2026). The roughly 10M mobile monthly-active figure is a Similarweb estimate; Bluesky publishes no official count.
    - WhatsApp third-party chats under the DMA: BirdyChat and Haiket, announced Nov 2025.
  - **youtube-dl:** RIAA §1201 notice in Oct 2020; GitHub reinstated the repo on Nov 16, 2020 and pledged a $1M defense fund.
  - **§1201 ninth triennial rule:** issued Oct 25, 2024, effective Oct 28, 2024. The security-research exemption was renewed; the AI-bias exemption was denied.
  - **Archiving:**
    - Hachette v. Internet Archive: 2d Cir. ruled Sept 4, 2024; no cert petition.
    - UMG v. Internet Archive (Great 78): $621M claimed; settled Sept 15, 2025.
    - End of Term 2024/25 crawl reported complete on Aug 24, 2026.
  - **Zero rating (CJEU):**
    - Telenor: **Sept 15, 2020**.
    - Vodafone and Telekom Deutschland: Sept 2, 2021.
    - Telekom România (C-367/24): July 10, 2025.
  - **Payment rails:** Steam changed its policy Jul 16, 2025; itch.io de-indexed adult content Jul 24, 2025 (over 7,000 listings per the paid-prioritization deck; the 20,000+ figure across both stores is a press estimate, Game File via The Guardian). Mastercard's denial and Valve's account: TechCrunch, Aug 3, 2025.
  - **Cloudflare:** dropped Kiwi Farms Sept 3, 2022.

## Corrections to flag in other decks
- `04-Legal/01-Legal`, "What the DSA Still Misses", lists **demonetization** and
  **shadow bans/downranking** as missing.
  - DSA Art. 17(1)(a)–(b) covers both on paper: demotion, and "suspension, termination or other restriction of monetary payments."
  - Suggest rewording the slide to say that reporting and enforcement for these cases are untested. This deck labels the correction on the "Make the Platform Report" slide.
- `04-Legal/03-PaidPrioritization`, "Demonetization Is Hard to See", says the DSA statement
  of reasons does not cover demonetization. Same correction as above.
- The original brief cited a "CJEU 2021 zero-rating ruling."
  - **Telenor** was Sept 15, 2020.
  - The Sept 2, 2021 rulings are the German Vodafone and Telekom Deutschland cases.
  - The deck uses both dates.

## Suggested missing coverage on broad themes (point 3)
- **Middleware and user-chosen ranking.** Third-party feeds and Bluesky custom feeds and labelers are a lever between exit and transparency. The deck mentions labelers only in passing.
- **Algorithmic-choice mandates.**
  - DSA Art. 38: the option of a feed that is not based on profiling.
  - NY SAFE for Kids Act, from the personalization deck.
  - These could be a "design mandate" lever in the platform section.
- **Collective action by creators.** Unions and coalitions (for example, YouTubers Union) as a demonetization counter. Not verified; would strengthen the economic section's "collective" column.
- **Non-EU counters.** The deck's levers skew European. India (TRAI) is the one non-EU institutional lever; Brazil or other jurisdictions would help the discussion's Q1.
- **A technical-section "who can act" and "limits" pair**, if the book's §6.2 is to follow the same skeleton: the circumvention deck's "Who Pays for Circumvention?" and "The Whole Chapter in One Picture" are the raw material.

## Next-year refresh notes
- **ACE figures:** a third report focused on scams was announced for Nov 2026. Swap the case slide when it is out.
- **DSA Art. 40:**
  - Check whether vetted researchers have received data, and whether the TikTok/Meta preliminary findings became fines.
  - Replace "first requests in the pipeline."
- **DSA fines:**
  - Verified: X, €120M (Dec 5, 2025); Temu, €200M (May 28, 2026).
  - A €550M AliExpress fine (Jul 2026) appeared in one secondary source but was **not verified**. Do not use it without the Commission press release.
- **Mastodon and Bluesky user counts** change quarterly.
- **Lumen:** sources conflict on the notice count (43M in mid-2025 vs 75M in June 2026). The slide says "tens of millions." Check lumendatabase.org for an official figure.
- **Next §1201 triennial rulemaking:** due Oct 2027; the legal case slide's last box will need the outcome.
- **Payment-rail case:** refresh the TechCrunch capture if a bigger case lands; the Collective Shout chain is a current-events motivator, not a landmark.
- **GIFCT capture:** the 2026 report (due May 2027) will have a new page; the slide's figures come from the 2025 report.

## Curated images
- `images/ce-gifct-impact-2025.png`: GIFCT "Our Impact in 2025" page, copied from the platform deck (kept under the landmark rule; the case study is told by name every year).
- `images/captures/techcrunch-mastercard-valve.png`: TechCrunch, Aug 3, 2025, copied from the paid-prioritization deck (current-events motivator; refresh rule).
- Candidates if wanted: a capture of the DSA Transparency Database (the legal deck has one at `04-Legal/01-Legal/images/captures/dsa-transparency-db.png`); the ACE report's headline chart; the Wayback capture of a removed federal page (the National Security Archive briefing book has before/after screenshots).

## Source
- **No pptx or `_source-extract.md`.** Rebuilt Nov 29, 2026 from the Nov 5, 2026 version of this deck.
- **Built from the instructor's own materials:**
  - `03-Platform/01-Platform`: audit slides, GIFCT (figures and capture), Oversight Board.
  - `03-Platform/03-Personalization`: Bobble, the DSA Art. 40 vignette.
  - `04-Legal/01-Legal`: DMCA notice/counter-notice (flow diagram), Felten/SDMI, Sandvig v. Barr, ~40% researcher survey, SLAPP and anti-SLAPP, fair use, Stop SESTA, Moody, Murthy, Australia ban, the DSA slides.
  - `04-Legal/03-PaidPrioritization`: Free Basics/TRAI, Cell C and MTN natural experiments, C-367/24, Sixth Circuit 2025, the infrastructure ladder, the Steam/itch.io vignette and capture, Divino Group v. Google, Jiang et al.
  - `05-Measurement/01-Measurement`: transparency reports, Lumen (pipeline diagram), natural experiments, DSA database.
  - `06-Circumvention/01-Circumvention`: "Who Pays for Circumvention?", encrypted DNS, decoy routing.
  - Book outside Ch. 6: Ch. 4 "Demonetization and Infrastructure Censorship" (payment processors, Daily Stormer, Cloudflare); Ch. 5 §5.3–5.4; the Ch. 6 intro (Mastodon legality).
- **Sources for facts** are linked row by row in `speaker-notes.md`.
