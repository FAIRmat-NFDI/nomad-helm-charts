# Contributing

## Pull Request Titles

PR titles drive the automatic changelog. Use the following prefixes so the PR is categorized correctly in the release notes:

| Prefix  | Category     | When to use                                                 |
| ------- | ------------ | ----------------------------------------------------------- |
| `feat:` | New Features | New chart values, new optional components, new capabilities |
| `fix:`  | Bug Fixes    | Template errors, incorrect defaults, broken deployments     |
| `del:`  | Removed      | Removed values, components, or features                     |

You can optionally scope the prefix to the affected chart or component:

```
feat(north): add resource limit configuration
fix(temporal): correct PostgreSQL connection defaults
del(north): remove legacy nodeSelector value
```

To exclude a PR from the changelog entirely, apply the `skip-changelog` label.

## Releases

Charts are released by pushing a `vX.Y.Z` tag on `main` (normally done by the NOMAD
release pipeline). This runs [release.yaml](.github/workflows/release.yaml), which:

1. checks that the tag is on `main` and that the chart is set to the release:
   `version` and `appVersion` in `Chart.yaml` are `X.Y.Z`, `nomad.image.tag` is
   `vX.Y.Z` in `values.yaml` and the kind/minikube values, `jupyterhub.hub.image.tag`
   is `X.Y.Z`;
2. checks that these NOMAD and NORTH images exist, so nomad-distro-template and
   nomad-north have to be released first;
3. runs chart-releaser, which creates the GitHub release `vX.Y.Z` with the packaged
   chart and its release notes, and adds the chart to the Helm repository on `gh-pages`;
4. checks that both the release and the index entry exist.

It is safe to re-run: an existing release is skipped.
