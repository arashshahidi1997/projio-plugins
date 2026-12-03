# projio plugins

projio's portable Claude Code skills: they need git only, not projio. Versioned on their own: a release is a version bump, an export and a push.

Install in Claude Code:

```text
/plugin marketplace add arashshahidi1997/projio-plugins
/plugin install projio-workflow@projio
```

- `projio-workflow` 0.7.1: A standing manager session for any git project (incoming notes, session states, board, handoffs), its setup, a session wrap that commits by path and writes a handoff, succession (a session near its context limit starts its own successor and hands over its title), the 'always complete, never finished' check, and analysis threads (where a thread stands and what to work on next; result notes and the thread's state doc). Needs git and Python 3.9+, not projio. In a projio project with skills.serve: mcp, projio's MCP server serves the same six as projio:<name>; list them in skills.disabled there to keep only this plugin's copy.

Updates: `/plugin marketplace update projio`, then update the plugin from the `/plugin` menu.

This repository is generated from [projio](https://github.com/arashshahidi1997/projio) with `projio skills export --marketplace <dir>`; edit the skills there, not here. Guide: https://arashshahidi1997.github.io/projio/how-to/skills-without-projio/
