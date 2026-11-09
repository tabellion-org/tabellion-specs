# Design guide

- Status: Draft
- Applies to: the web UI

## Who uses it

Anne, on her own machine, and Thomas, on the hosted service ([personas](personas.md)). Other people use clients; instances exchange data, not screens.

## Method

Progressive disclosure, goal-oriented design, personas, affective interaction design.

Think of buying a car: you see the outside first, then you sit in the cockpit, then you discover more as your capacity grows. The interface works the same way. It never opens on an exploded view of its parts.

## Affects

Every screen serves three affects:

| Affect | Through |
|---|---|
| Reassurance | markers of security and of personal privacy |
| Understanding | helpful documentation and messages |
| Focus | few design elements on a page |

## Journey

1. **Discovery funnel.** The person starts from zero, with an empty record. They either use a prompt, through their own agent, or enter facts by hand. Both ways lead to a working record.
2. **Daily use.** The record, and what waits for the person's review.
3. **Feature activation.** A feature shows up when the person's record or actions call for it, not before.

## Frame

The recurring elements: layout, header, footer, menus. They stay the same from screen to screen and grow with the journey.

## Widgets

A widget carries information, of one of two kinds:

- **Presentation:** tables, graphs, cards.
- **Events:** notices, messages, alerts.

## Rules

- **Own the screen.** The interface uses the full screen, like an editor, with good spacing.
- **Fewer than 5.** By default, a page shows fewer than 5 items of a kind: the limit of instinctive counting. More is one deliberate act away.
- **Stay out of the way.** The interface does not stand between the person and their work.
- **Desktop first, then reflow.** Layouts reflow down to 320 px wide ([APR-0006](../apr/APR-0006-accessibility.md)). A phone UI may be composed from the same widgets.
- **Actions follow the core, display follows this guide.** The core decides what a person may do; the UI decides when to show it.
