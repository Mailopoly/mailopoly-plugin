# Changelog

## 1.0.4 — 2026-12-15

- The Claude plugin directory's text check refused 1.0.3: it refuses plugin
  text that holds install steps, commands, settings-file names, bare web
  addresses or email addresses, and the README listed install steps for every
  client. The `claude-directory` branch is now the Claude plugin only: a plain
  README and a Claude-only sign-in skill (both kept in `directory-edition/`),
  the server file, the manifest and the licence. It no longer carries the
  Cursor and Codex manifests, the Cursor server copy, the changelog or the
  marketplace file. Its manifest keeps only the web addresses a published
  remote-server plugin kept (homepage, author and privacy policy) and leaves
  out the schema line, the server file pointer (Claude Code finds that file on
  its own), the repository, the documentation, support and terms addresses,
  and the email address. The README still gives the documentation, support
  and terms pages as plain links. The build fails if refused text comes back.
- `main` is unchanged for Cursor, Codex, OpenClaw and Claude Code installs
  from this repository.
- No change to the server definition.

## 1.0.3 — 2026-12-07

- The Claude plugin directory now refuses a first version that ships any image
  file. The directory therefore follows a second branch, `claude-directory`,
  which is this branch without the logo files and without the Claude manifest's
  `icon` field; the listing icon is held by the directory itself. A workflow
  rebuilds that branch on every push to `main`.
- `main` is unchanged for Cursor, Codex and Claude Code installs: the logo
  stays in the repository.
- No change to the server definition or the `connect-mailopoly` skill.

## 1.0.2 — 2026-11-18

- `.mcp.json` in this repository no longer carries `"auth": "oauth"`: the
  Claude plugin directory accepts only its listed server fields. The server
  definition is otherwise unchanged, and Claude Code, Cursor and Codex sign in
  as before.
- OpenClaw: the package published on ClawHub keeps `"auth": "oauth"` in its
  own `.mcp.json`, so **Accounts → Connect** works as in 1.0.1.

## 1.0.1 — 2026-11-10

- OpenClaw: the server is now declared with `"auth": "oauth"`, so the plugin
  page shows **Accounts → Connect** and sign-in happens in the browser while
  OpenClaw keeps running. In 1.0.0 the server had no sign-in path in OpenClaw:
  `openclaw mcp login` cannot see servers that come from a plugin, and is
  refused while the Gateway runs.
- New `connect-mailopoly` skill, so an assistant with no Mailopoly tools yet
  can tell the user the exact sign-in steps for its app.
- README: OpenClaw install section.

## 1.0.0 — 2026-10-19

- Initial release: plugin manifests for Cursor, Claude Code and Codex pointing
  at the hosted Mailopoly MCP server.
