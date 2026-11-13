# Task: Design study of the web UI, round 2

- Date: 2026-11-04
- Model: Claude Opus 5.5 (claude-opus-5-5)
- Tool: Claude Code
- Status: Closed, 2026-11-13: the study fed the shipped Vue UI and the owner's PNG drafts; no step remains.
- Asked by: owner
- Priority: before any further UI code

## Why

The first UI of the prototype (`~/code/tabellion-core`, `ui/`) was cluttered. It showed all of the system's complexity at once, instead of guiding the person in and showing more as they go. The cause: it was built from the API's actions, and its brief did not point to the wireframes in `docs/design/screens/`.

## Owner's inputs

- Users of the app: Anne (local) and Thomas (hosted) only. Other personas use clients; instances exchange data, not screens.
- Method: progressive disclosure, goal-oriented design, personas, affective interaction design. Analogy: buying a car means seeing the outside first, then the cockpit, then more depending on capacity. Not to be read literally.
- Scope:
  - the recurring layout elements: layout, menus, header, footer;
  - a discovery funnel, then daily use, then features activated as the person progresses;
  - widgets that carry information, of two kinds:
    - presentation: tables, graphs, cards;
    - events: notices, messages, alerts.
- Main affects, always:
  - reassurance, through markers of security and personal privacy;
  - understanding, through helpful documentation and messages;
  - focus, by limiting the design elements on a page.
- The interface:
  - uses space wisely: good spacing; it owns the full screen, like a real editor;
  - shows fewer than 5 items by default, the limit of instinctive counting, so the person keeps focus;
  - does not get in the way.
- The server can render HTML: what is written, when, why and how can take advantage of that.
- The cognitive challenge is building one's own profile: dotted and ghostly at the start, full in the end; freshness and constant care keep it vibrant. Instead of a completion percentage, a visual zone of the page that has a meaning and makes the UI original: it starts pale, gains colour, turns greyish without care. Not a mascot or an avatar.
- Always present: the footer as proposed (data location and export, privacy markers, demo banner, version and principles). The header as proposed is rejected. The menu must follow the person's intent, not the API's resources.
- Owner's draft of the home page: `~/Documents/projets/tabellion/Tabelio-UI-1.png`.
  - The disc at the top right is the living profile; a shader could make it pop.
  - The footer carries the privacy information.
  - The two ways in are clickable cards with no background or border; the icon has a slight animation.
- Art direction: hints at the old bookkeeping world. Perfect typography, excellent legibility, white space, smart use of serif fonts. Illustrations and icons mix engraving and halftone patterns. Colour is used locally.
- Next objective: a screen with many cards, a data view.
- Owner's drafts, 2026-11-07, in `~/Documents/projets/tabellion/`:
  - `Tabelio-UI-3-Home.png`: three ways in, Test (a demo profile in a throwaway instance), Import (an AI agent connected to the instance reads the CV), Write (by hand). Footer in three columns: Privacy (local, no telemetry, no external resources; grants and access log), Data (export, storage), Assistance (demo mode, about).
  - `Tabelio-UI-2-tables.png`: data view. Search, Group, Filter, and the current grouping; tabs by status with counts (Proposed, Rejected, Accepted); a Cards / Tables switch. Each card: occupation, practice and skill, organisation and period, level.
- Cards suit short lists and small screens with gestures; tables suit long lists and large screens, with column filters. Tabellion core is mostly a table maintenance app, and it must be smooth: DOM data binding is desirable.
- CV import through an agent: a resource page explains to an LLM how to operate. It asks a question about grants: the agent must be allowed, and the person must give that grant.

## Lessons from round 1

- Wireframe 01 (home) already applied progressive disclosure: one promise, two actions, three trust blocks, the data location in the footer. The prototype did not use it.
- ADR-0021 states "an action the server offers appears in the UI without a UI change". Showing every action at all times caused the clutter.
- CLI rules in AGENTS.md (YAML on stdout, information on both channels) applied to a first run give a wall of warnings.

## Open questions

- [x] ADR-0021: agent-drafted lines on what the UI shows removed (also in ADR-0016); the question is the frontend technology only. No APR; display principles live in `docs/design/guide.md`.
- [x] Funnel entry: start from zero; the person uses a prompt (their agent) or goes manual. Both ways must work.
- [x] Phone: desktop first; the UI reflows; a phone UI may reuse the same widgets.

## Steps

Each step is reviewed by the owner before the next one starts.

- [ ] 1. Goals: Anne and Thomas, end goals and experience goals, mapped to reassurance, understanding and focus.
- [ ] 2. Journey: discovery funnel, daily use, feature activation; the trigger that activates each feature.
- [ ] 3. Frame: layout, header, footer and menu at each stage; space and density rules; the fewer-than-5 rule.
- [ ] 4. Widgets: presentation widgets and event widgets; what each one carries, when it shows up.
- [ ] 5. Tone: the feeling and the wording rules for key moments (first visit, empty record, error, success, first share).
- [ ] 6. Screens: rework `docs/design/screens/` against steps 1 to 5. Minimal: layout only, no actions invented.
- [ ] 7. Mock-ups rendered by the server, on Anne's data, for review in a browser.
