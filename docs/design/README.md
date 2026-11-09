# Design

Functional design, data first.

| Document | Holds |
|---|---|
| [personas.md](personas.md) | who uses the system |
| [guide.md](guide.md) | design guide of the web UI |
| [user-stories/](user-stories/README.md) | catalogue, data in/out, detailed stories |
| [data-model.md](data-model.md) | objects, facts and dimensions |
| [functions.md](functions.md) | functions, traced to stories |
| [resources.md](resources.md) | resources exposed by the HTTP API |
| [adapters.md](adapters.md) | adapters by port |
| [mvp-session.md](mvp-session.md) | the MVP session, request by request |
| [ui-functions.md](ui-functions.md) | what the web UI does itself, and the server actions it shows |
| [screens/](screens/) | MVP screens, found by playing Anne's session |
| [ui-api-map.md](ui-api-map.md) | each control of the screens mapped to the contract; build order |
| [data-first.md](data-first.md) | design position and its lineage |
| [cv-adapter.md](cv-adapter.md) | contracts of the `cv` plugin: CV extraction and rendering |
| [cv-standards.md](cv-standards.md) | CV import and export through existing standards |

## Method

1. Take one user story.
2. State what it requires abstractly: data in, data out, functions, data model impacts, open questions.
3. Update the data model and the functions with what the story requires.
