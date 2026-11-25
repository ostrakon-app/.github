# Ostrakon

Event and counter tracking: create triggers, send events over HTTP, read counts and breakdowns,
follow them live.

Built and run by one person. The server is self-hostable and AGPL. The CLI and the plugin are MIT.

Early stage. The code comes from a private monorepo and is being split into these repos. If a link
below gives a 404, the repo is not public yet.

| Repo | What | Licence |
|------|------|---------|
| [ostrakon](https://github.com/ostrakon-app/ostrakon) | Server (Go) and web app (React), with the docs | AGPL-3.0 |
| [ostra](https://github.com/ostrakon-app/ostra) | Terminal client for the API | MIT |
| [claude-code-plugin](https://github.com/ostrakon-app/claude-code-plugin) | Claude Code plugin | MIT |

Start with the [getting started guide](https://github.com/ostrakon-app/ostrakon/blob/main/docs/guides/getting-started.md).

Hosted instance: `https://ostrakon.dev`

TODO(R3): the domain is not in service yet.

Security reports: the process is the same for the 3 repos. Email security@ostrakon.dev or use
GitHub's private vulnerability reporting, see the `SECURITY.md` of each repo.

TODO(human): the mailbox must be created and tested, and private vulnerability reporting enabled on
the 3 repos, before this goes public.
