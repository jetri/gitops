# Disabled apps

Application definitions in this folder are **not** deployed: `app-of-apps` only
reads `argocd/new-apps/`. Their manifests under `manifests/<app>/` are kept.

To re-enable an app, move its file back:

```sh
git mv argocd/disabled/<app>.yaml argocd/new-apps/<app>.yaml
```

| App | Disabled | Notes |
|---|---|---|
| hermes-agent | 2026-12-10 | Was crash-looping with vLLM scaled to 0. Before re-enabling, rotate `api-server-key` in `manifests/hermes-agent/base/hermes.yaml` (the current value is public in git history) and store it as a SealedSecret. Its PVs were retained, data is in TrueNAS `home-lab/cluster/hermes`. |
