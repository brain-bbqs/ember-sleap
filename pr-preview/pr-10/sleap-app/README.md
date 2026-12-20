# @talmolab/sleap-app (embed build)

Built output only: the SLEAP web app as a component a host page mounts, for
[brain-bbqs/ember-sleap](https://github.com/brain-bbqs/ember-sleap)'s test run of
the embed contract. Not a Talmo Lab release, and nothing here is upstream.

- Source: [brain-bbqs/sleap-app@2c289a1](https://github.com/brain-bbqs/sleap-app/commit/2c289a144a7137c7f1da8b70a603f083b380787c) on `embed/integration`, which is upstream's [v0.2.0-7](https://github.com/talmolab/sleap-app/releases/tag/v0.2.0-7) with the embed stack on top.
- Rebuild: on that branch, `bun install && bun run build:embed`, then replace this branch's files with `dist-embed/` and this package.json, and commit.

`sleap-app.js` exports `mountSleapApp(el, options)`. The host serves this whole
folder and passes its URL as `options.assetBaseUrl`: the app's stylesheet,
workers, h5wasm and video decoders load from there.
