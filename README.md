# node-tectonic

[![npm](https://img.shields.io/npm/v/node-tectonic)](https://www.npmjs.com/package/node-tectonic)

Compile LaTeX to PDF from Node.js without installing TeX.

This package ships [Tectonic 0.17.0](https://github.com/tectonic-typesetting/tectonic/releases/tag/tectonic%400.17.0)
as a native binary for your platform via an npm optional dependency.
Tectonic downloads LaTeX packages on demand and caches them for later builds.
See [offline deployments](#network-and-offline-deployments) to compile without
network access.

If the first download fails, `compile()` returns `success: false` with
`failure.code === "network"` and an actionable message.

## Install

```bash
npm install node-tectonic
```

npm only downloads the binary package matching your OS and CPU. Installing
with `--omit=optional` skips it; if you hit that, the error message tells you
which package to install by hand.

## CLI

```bash
npx tectonic --version
npx tectonic mydoc.tex
```

Arguments are passed straight through to the tectonic executable.

## API

```js
const { compile } = require("node-tectonic");

const result = await compile({
  tex: String.raw`
    \documentclass{article}
    \begin{document} Hello, \(E = mc^2\). \end{document}`,
  returnBuffer: true,
});
if (!result.success) {
  throw new Error(`${result.failure.message}\n${result.stderr}`);
}
// result.pdfBuffer is the PDF
```

```js
// From a file, writing doc.pdf next to it
await compile({ texFile: "./doc.tex" });

// Into a specific directory, streaming compiler output
await compile({
  texFile: "./doc.tex",
  outputDir: "./build",
  cwd: process.cwd(),
  onStderr: (chunk) => process.stderr.write(chunk),
});
```

`compile()` never throws on compilation errors; check `result.success` and
read `result.failure`, `result.stderr`, and `result.stdout`. It only throws for
bad arguments, a missing binary, or failure to spawn the process.

Options: `tex` or `texFile` (exactly one), `outputDir`, `returnBuffer`,
`cwd`, `args` (extra CLI flags), `bundle` (a bundle URL or local path),
`onlyCached`, `untrusted`, `timeout` (ms), `killSignal`, `env`, `onStdout`,
and `onStderr`. Full types are in `index.d.ts`.

Use `untrusted: true` whenever the LaTeX source itself comes from an untrusted
user. Escaping user values before inserting them into an application-owned
template is still the safer design.

Also exported: `run(args, options)` for raw invocations, `binaryPath()`, and
`tectonicVersion`. `platformPackageName()` returns the optional native package
name selected for the current OS and CPU.

### Network and offline deployments

Tectonic downloads its default TeX resource bundle on demand. For production,
choose one of these strategies:

- allow outbound network access and a writable, persistent OS cache;
- pre-warm and preserve the Tectonic cache in your image or runtime;
- pass `bundle` with a local bundle path or an internally hosted bundle URL.

After all required resources are cached, `onlyCached: true` instructs Tectonic
to use only those cached resources. It does not populate an empty cache.

**Upgrading to 1.2.0 on macOS** — Tectonic 0.17.0 uses
`~/Library/Caches/TectonicProject.Tectonic/` instead of
`~/Library/Caches/Tectonic/`. Before going offline, compile your documents
once with network access and a writable cache, then test with
`onlyCached: true`. Run `npx tectonic -X show user-cache-dir` to check the
active bundle cache path.

### Next.js and serverless deployments

`node-tectonic` starts a native process, so use the Node.js runtime rather than
an Edge runtime:

```ts
// app/api/compile/route.ts
export const runtime = "nodejs";
```

If your framework bundles server dependencies, keep `node-tectonic` external.
For Next.js:

```ts
// next.config.ts
const nextConfig = {
  serverExternalPackages: ["node-tectonic"],
};
export default nextConfig;
```

The platform package resolution uses literal `require()` calls so
static output tracers can include the selected `node-tectonic-*` binary.
Versions through 1.0.1 used a computed package name; applications pinned to
one of those versions need an explicit tracing include such as
`./node_modules/node-tectonic-*/**/*`.

## Supported platforms

| | x64 | arm64 |
|---|---|---|
| macOS | yes | yes |
| Linux | yes | yes (musl, static) |
| Windows | yes | no |

## Development

```
index.js, index.d.ts      API
bin/tectonic.js           CLI shim
lib/platforms.js          platform table and version pin
lib/binary.js             binary resolution
npm/<platform>/           one publishable package per platform
scripts/fetch-binaries.js verifies and extracts release binaries into npm/*/bin
scripts/checksums.json    SHA-256 digests for the pinned release archives
scripts/set-version.js    bumps the version across all manifests
```

The release workflow publishes when you push a version tag. Configure npm
trusted publishing for `release.yml` on all six packages or provide a valid
`NPM_TOKEN` repository secret.

```bash
node scripts/set-version.js 1.2.0
git commit -am "Release node-tectonic 1.2.0"
git tag -a v1.2.0 -m "v1.2.0"
git push origin main v1.2.0
```

The workflow publishes the platform packages before the root package, since
the root's optionalDependencies have to exist on the registry first. Versions
that are already published get skipped, so reruns are safe.

To ship a newer engine, bump `TECTONIC_VERSION` in `lib/platforms.js` and
update `scripts/checksums.json` with the archive digests from the upstream
GitHub release. Run `npm run fetch` to verify all five downloads.

## License

MIT. The platform packages contain unmodified tectonic release binaries,
which are also MIT.
