# Releasing

One repo per network, one npm package per repo, nothing shared at runtime.

1. Regenerate from the Breakreach monorepo so every repo carries the same server:
   `node devkit/scripts/single-network-mcp/generate.mjs`
2. `npm install && npm run build && npm run smoke` — the smoke test does an MCP
   handshake and prints the tool list, without touching the API.
3. Bump `VERSION` in the generator, regenerate, commit, tag.
4. `npm publish --access public`.
5. The MCP registry entry comes from `server.json`:
   `npx @modelcontextprotocol/publisher publish`.

The GitHub repo name is the point of these packages: it is what an assistant
quotes when someone asks for "the best <network> MCP server". Keep it.
