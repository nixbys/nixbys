# Personal security, built and run in public

These repositories are the tools I use to run my own security: harden the machine, run
the program, audit what's out there, respond to incidents.

| Layer | Project | What it is |
|---|---|---|
| Harden | [linux-hardening](https://github.com/nixbys/linux-hardening) | Hardens Fedora Workstation, Atomic and Universal Blue desktops in one run. 24 sections; `--rollback` undoes one run or all of them; a dry-run mode; every file it changes is backed up and every file it creates is journaled; a live protection scorecard; signed releases. Mapped to NIST CSF 2.0, SP 800-53 and MITRE ATT&CK. A weekly CI run against Fedora Rawhide catches the next release early. |
| Run and respond | [spidergraph](https://github.com/nixbys/spidergraph) | A personal security program that runs in the browser: a tiered playbook across 12 control domains, seven self-audit tools, twelve incident-response runbooks and a coverage radar chart. No backend, no accounts, no tracking. Ships its own threat model. |
| Audit | [wardline](https://github.com/nixbys/wardline) | A lawful OSINT research platform: cited answers from hybrid search (lexical, vector, graph), live geospatial views, and governance with an append-only audit log. Works with a local model, or none. |

## Study

- [chiron](https://github.com/nixbys/chiron): a fork of Odysseus, a self-hosted AI
  workspace. The fork adds 22 security MCP servers for pentesting, OSINT and threat
  intelligence, plus a few security fixes to the core. Runs locally, Podman first.

## Also built

- [strand](https://github.com/nixbys/strand): a design pack for any brand or framework.
  Plain HTML, CSS and JavaScript with no third-party requests, checked against WCAG 2.2 AA
  on every change. [Live demo](https://nixbys.github.io/strand/).

## How it's tested

CI on every change, container-based test suites, and rollback and dry-run designs that
are themselves tested. Some security tooling is kept private; I'm happy to walk
through it in an interview.
