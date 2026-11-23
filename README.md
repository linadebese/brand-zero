# brand-zero

A flow for giving a brand-new product a small, working brand before it ships: who it's for, what it promises, its name, how it sounds, how it looks, and the files every build agent reads so the product doesn't drift into looking like every other AI build. It's designed around about one hour of my time, with agents doing the rest.

I built it in October 2026 for products that go from idea to live in about two weeks. A real brand programme doesn't fit in that, and shipping with no brand at all is how AI-built products end up looking the same. [Wireside](https://github.com/alisauskaitelin-pixel/wireside) was the first product through it.

---

## What it produced for Wireside

- **The intake:** my answers to the audience questions, kept close to my own words and tagged Locked (my call) or Proposed (the agent's).
- **The position & promise,** checked against what the product could actually do that week.
- **The name.** Three rounds of free knockout checks across trademark registers, domains, app stores and plain search, 14 candidates in the second round alone, before Wireside won. (Free knockout, not legal clearance, and the file says so.)
- **The voice,** built from the lines I wrote myself when I vetoed copy, so the rules come from how I actually talk and not from an adjective list.
- **The look,** from a teardown of six live products in the space (Luma, Partiful, DICE, Resident Advisor, Wispr Flow, ElevenLabs), measured in a headless browser: type sizes, widths, card shapes, motion. Two of them blocked the browser, and the summary says that too.
- **The files agents read:** a one-page BRAND.md, about 20 brand rules written so a machine can check most of them, and one tokens file that holds every colour and size, so no agent hard-codes its own.

---

## The flow

| Step | My part | What comes out |
|---|---|---|
| 0. Door check | One answer: its own brand, or under a parent? | Scope |
| 1. Audience & enemy | Up to ten questions, one at a time | intake.md |
| 2. Position & promise | Pick one of two, or tear both up | platform.md |
| 3. Name & language | Pick one of three names | voice.md |
| 4. Visual | Pick one of three directions, each drawn as a real screen | tokens.css, one distinctive asset |
| 5. Codify | Nothing | BRAND.md, rules.yaml |
| 6. Prove it | A five-minute veto | Go, or fix |

Step 6 builds one real screen, one email and one post from the files alone, then covers the name: if you can't tell it apart from the teardown products, the brand isn't done.

---

## The rules

**Only the name is a one-way door.** Everything else stays small and changeable until the product earns more.

**Questions about behaviour, never feelings.** "What did it feel like when you got there?" got called a stupid question, and it was. "What would make you unsubscribe?" is the one that gave Wireside its promise.

**A promise has to be keepable this week.** Every claim gets checked against what the product does today.

**Nothing nobody asked for.** No taglines, sample posts or campaign copy unless they're asked for. A brand book is how it sounds and looks.

**Every public line passes [copy-check](https://github.com/alisauskaitelin-pixel/copy-check)** at 85 or above, plus my own voice rules.

---

## What it got wrong the first time

The flow keeps a lessons list and gets a line after every product. Wireside's three:

- The brand started after the build, when it should come before any screens.
- The early pitch promised "small things" before anyone checked the event feed, and only 5 of 746 events came from small community sites. That's where the keepable-promise test came from.
- Feeling questions fail with me, behaviour questions work.

---

## What's not here

Wireside's own brand files. The flow is the shareable part, and it reads from my brand and positioning knowledge bases, which stay private.
