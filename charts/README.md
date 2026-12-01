# Bundled charts

`raw-2.0.0.tgz` is the unmodified `raw` chart 2.0.0 from [bedag/helm-charts](https://github.com/bedag/helm-charts/tree/master/charts/raw) (Apache License 2.0, see `raw-2.0.0.LICENSE`).

- Source: https://github.com/bedag/helm-charts/releases/download/raw-2.0.0/raw-2.0.0.tgz
- sha256: `83996d0a1a43c34fb0bf1472d241c92d7148ade2a392e76414c430ddf350d520` (matches the digest in https://bedag.github.io/helm-charts/index.yaml)

The `Use bundled bedag/raw chart` step in `action.yml` points `chart: bedag/raw` (version 2.0.0) at this file, so Helm does not download it from GitHub releases during `Helmfile render`.
