---
id: stage-card
name: Stage Card
version: 0.1.2
format: 2
lifecycle: backlog
tier: feature
composition: basic
category: navigation
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-30
---

# CRD: Stage Card

---

# 1 · Requirements

## Purpose

Lets a person say which stage they are in, such as "Stuck" or "Collecting", with one tap. Each
card starts a different flow, so the person gets the guidance that fits their stage.

## Scope

**In scope:**

* One stage per card, described by a title and a short body
* Tinted glass over the Home background of Keep the Spark
* Mobile first (iOS), then web

**Out of scope:**

* Opening a board, with its name, counts and image: Board Card (planned)
* Swiping through a stack of cards, and its arrows and dots: the deck (planned)

## Anatomy

* **Container**: the glass surface, and the whole tap target
* **Title**: names the stage
* **Body**: describes the stage in the person's own words
* **Overlay**: a layer in the title's colour that covers the container

## Functional requirements

* F1: The container always holds one title.
* F2: The container always holds one body.
* F3: A tap anywhere on the container opens the card's one destination.
* F4: The container holds no other interactive element.
* F5: The title is never truncated.
* F6: The body is never truncated.
* F7: At standard text sizes, the container has the same height whatever its text.
* F8: At accessibility text sizes (the five largest in iOS), the container grows to fit its text.
* F9: The container stops growing at the maximum height its screen sets, except under F11.
* F10: The title and body stop growing when the container stops growing.
* F11: The title and body can always reach double their default size, even if the container then
  extends past the visible space.

## States

* S1: Default: the overlay is hidden.
* S2: Hover: the overlay shows, lighter than when pressed.
* S3: Pressed: the overlay shows.
* S4: Pressed: the container shrinks slightly.
* S5: Focus: the focus indicator surrounds the container.

## Behaviour

* B1: Moving the finger or pointer beyond a small tolerance, in any direction, clears the pressed
  state.
* B2: A press cleared by B1 doesn't open the destination on release.
* B3: With reduced motion on, the pressed container keeps its overlay and doesn't shrink.
* B4: In Dark, the container uses a darker glass than in Light.
* B5: With Reduce Transparency on, the container is a solid colour in place of the glass.
* B6: That solid colour is darker in Dark than in Light.

## Content

* [open] C1: The title has a maximum number of characters, set so it fits the container at every
  standard text size.
* [open] C2: The body has a maximum number of characters, set the same way.

## Accessibility

* A1: Assistive technology reads the container as one element.
* A2: The accessible name is the title, a comma, then the body.
* A3: The container has no accessibility hint.
* A4: On iOS, VoiceOver announces the container as a button.

## Integration

**Children:** none

**Used in:** the Home screen of Keep the Spark

## Ruled out

* **Disabled state**: every stage is always a valid answer.
* **A selected state**: a person's stage can change, so each visit asks afresh.
* **Other backgrounds**: the text is only checked for readability on Home.
* **A height that always follows the text**: only four short cards use this component.
* **Unlimited growth at the largest text sizes**: the card would no longer be fully visible.
* **The same glass in Light and Dark**: a large bright card is tiring in the dark.
* **An extra VoiceOver line, such as "Choose this if you are here"**: the screen's heading already
  asks where the person is.
* **The names Card and Path Card**: Card is unclear beside a Board Card, and Path Card doesn't say
  that the person is naming their stage.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| How much movement counts as a wobble rather than a drag (B1)? It must be generous enough for someone with a tremor | Designer | Before build | Open |
| Which tokens hold the glass, its darker version, the two solid colours and the overlays? None exist yet | Designer | Before the Figma build | Open |
| How wide is the card on the narrowest phone? This sets the text limits (C1, C2) | Designer | Before the Figma build | Open |
| How does large text behave on the web? | Designer | Before web | Open |
| Is the card a button or a link on the web? | Designer | Before web | Open |

## Notes

The card already exists in the Keep the Spark web app. Its front card is the visual starting point.
Where the app and this CRD differ, the CRD wins.

In the app, the front card gets part of its mint from the cards behind it. A single card needs a
stronger mint to look the same.

Starting values for the pressed state, to test in Figma: a 10% overlay and a shrink to 98%.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-30: Hover is included now (S2), so the set of states is complete before web.
* 2026-12-30: Double-size text wins over a fully visible card (F11), to meet WCAG 1.4.4 on small
  phones.
* 2026-12-30: Text growth is capped (F10), an exception to the general text size rule, so the card
  stays visible where it can.
* 2026-12-30: Classified as navigation, not containers: its job is to start a flow, not to hold any
  content.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* To ask where someone is, when each answer leads to a different flow

**Patterns:**

* Put the question in the screen's heading, such as "Where are you now?", and let each card be an
  answer
* Let the screen scroll, so the text stays reachable when the card is taller than the screen (F11)

**Content:**

* Title: name the stage in a few words
* Body: one short sentence the person could say themselves, such as "We are going in circles, or
  agreeing too fast"

## Gotchas

* A swipe past the small tolerance never opens the card (B2), so a deck can sit around it safely
