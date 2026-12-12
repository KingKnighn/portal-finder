# Portal finder

One static page that acts as the routing table and inventory of doors for portal links.
A link like `https://<finder>/v/etym/notes` checks the known gateways, keeps only the ones that prove
they're a real Genesis portal (a fresh record signed by the portal key, listing that domain, and matching
the identity it had before), and sends the visitor through the first live one to `etym.vibez/notes`.
It learns new doors from every gateway it reaches. No server, no logs, no trackers.

## Deploy (free, nothing to renew)

Put this folder on a host whose address can't expire like a bought domain:

- **Cloudflare Pages:** create a project, upload this folder. `_redirects` sends `/v/*` to the page.
  Your finder is `https://<project>.pages.dev`.
- **GitHub Pages:** push this folder to a repo and turn on Pages. `404.html` (a copy of `index.html`)
  makes `/v/...` paths work. Your finder is `https://<user>.github.io/<repo>`.

Then tell the portal about it, so share links use it:

- Nodes: `GENESIS_FINDER_BASE=https://<your-finder>` or add `"finder": "https://<your-finder>"` to `~/.genesis/gateways.json`.
- OS build: `EXPO_PUBLIC_PORTAL_FINDER=https://<your-finder>` (inside the OS, links from the finder and from
  any known door, live or dead, open the site straight over the mesh).

## Keep the inventory current

`gateways.json` lists the doors, best first. Set each `identity` to the value from
`https://<domain>/.well-known/genesis-gateway` (field `identity`). A pinned domain that later answers with a
different identity, such as a squatter after it expires, is skipped. If you edit the list, update the
`EMBEDDED` fallback near the top of the script in `index.html` too (and copy it to `404.html`).

Tests: `node tests/verify-portal-finder.js`
