# TerraMetric

**The World, Measured.**

A public interactive country-comparison atlas using an Equal Earth projection. Country boundaries and area data load from public datasets at runtime. The terrain styling is illustrative, not live satellite imagery.

## Automatic deployment

GitHub Actions publishes the root directory to `terrametric.surge.sh` on pushes to `main`.

Create a domain-scoped Surge token while logged into your Surge account:

```sh
surge tokens add --domain terrametric.surge.sh -m "GitHub Actions TerraMetric"
```

Copy the token directly into **Settings → Secrets and variables → Actions → New repository secret** with the name `SURGE_TOKEN`. Never commit or share the token.
