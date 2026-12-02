# dsh-plugin-catalog

A static **DSH Community Market standard catalog source** (manifest + single page), served through jsDelivr so it stays reachable on networks where `deepseek1024.com` / `api.dshfind.com` are blocked.

- Manifest: `https://cdn.jsdelivr.net/gh/xiaoliangwang2026/dsh-plugin-catalog@main/catalog-source.json`
- Endpoint: `https://cdn.jsdelivr.net/gh/xiaoliangwang2026/dsh-plugin-catalog@main/v1/plugins`

Contract references (`dsh-community-market/docs/catalog-adapter-guide.zh.md`):

- `catalog-source.json` — `manifestVersion 1.0.0`, `providerId`, `attribution`, `transport.kind=https-json`, endpoint path **must** end with `/v1/plugins` on the manifest origin, port 443, no query/fragment.
- `v1/plugins` — `page` must contain **no `nextCursor`**: the host scans with `limit=100`, so a static file has to answer everything in one page of ≤ 100 items (`docs/schemas/catalog-provider-page.schema.json`, `maxItems: 200` but `effectiveLimit = min(requested, query.maxLimit)`).

## Regenerate

```powershell
cd market-src
node probe-npm.mjs   # pulls public npm metadata (registry.npmjs.org is reachable) -> npm-raw.json
node build.mjs       # -> site/catalog-source.json + site/v1/plugins (top 100 DSH plugin packages)
node validate.mjs    # runs the market's own parseCatalogSource / parseCatalogProviderPage / standardHttpAdapter
git -C site add -A; git -C site commit -m "refresh catalog"; git -C site push
```

Every item carries `package: { registry: "npm", name }`, so installing from this source uses the normal npm path.
`repository` is only emitted when it normalizes to exactly `https://github.com/<owner>/<repo>` (`lib/contracts/identity.js` rejects anything else).
