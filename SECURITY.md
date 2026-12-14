# Security Policy

## Dependency updates

This project uses the newest stable direct dependencies admitted by the pnpm
supply-chain policy. Dependency audit findings are not suppressed and
`pnpm.overrides` is intentionally not used. Transitive findings are removed by
updating their owning direct dependency or by refreshing compatible transitive
versions.

The release gate is:

```sh
mise exec -- pnpm --dir web audit --audit-level critical
```

The complete, unfiltered audit must also be reviewed whenever dependencies are
updated.

## Accepted upstream findings

Last reviewed: 2026-12-14

| Severity | Advisory | Installed path | Patched version | Why it remains | Removal condition |
| --- | --- | --- | --- | --- | --- |
| Low | [GHSA-g7r4-m6w7-qqqr](https://github.com/advisories/GHSA-g7r4-m6w7-qqqr) | `vite@8.4.2 > esbuild@0.27.3` | `esbuild >=0.28.1` | Current Vite selects esbuild 0.27.3. The advisory affects the development server on Windows; production is built in CI and the development server must not be exposed to untrusted networks. | Upgrade Vite when it selects esbuild 0.28.1 or later. |

## Query embedding compatibility

Transformers.js owns the ONNX Runtime version, and the quantized (`q8`) query
model is sensitive to it. Moving from Transformers.js 4.2.0 (ONNX Runtime
1.24.3) to 4.3.2 (ONNX Runtime 1.30.0) changed query vectors by a cosine
similarity of 0.9976 or more, while the fp32 output and the token ids stayed
identical. The distance to the Python reference vectors that produced the
stored passages did not change, so stored embeddings were not regenerated.
Repeat this comparison whenever Transformers.js is updated.
