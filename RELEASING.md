# Releasing

The Windows bundle and the Linux builds are the artifacts people download. They
are built by CI from a tag, attached to a draft release, and published by a
person after the notes are written.

## Versioning

Tags are `vX.Y.Z`. The tag is stamped into the binary and into the bundle name,
so any log or zip can be tied back to a commit:

```
LanOps stream proxy v0.2.0
INF Initializing Stream Proxy version=v0.2.0
```

`VERSION.txt` inside the bundle carries the version, the short commit and the
MediaMTX version that was packaged with it.

## What CI does

Everything runs on GitHub Actions. There is no Drone pipeline.

**`ci.yml`** — Linux: `golangci-lint` at the version the repo has always used,
`go test -race ./...`, and a Docker image build. The image is built to prove the
Dockerfile still works and is **not pushed**; Docker Hub publishing is off.

**`windows.yml`** — Windows, the Linux builds and the release, because only a
Windows runner can execute the Windows binary:

1. `go vet` and `go test ./...` on Windows
2. builds `stream-proxy.exe` for windows/amd64
3. **runs it**: with nothing on the MediaMTX address it must print its version,
   refuse to start and exit 1
4. builds `stream-proxy` for linux/amd64 with `CGO_ENABLED=0`, tars it with a
   `.sha256` next to it
5. packages the bundle on Linux with `resources/windows/build-bundle.sh`, so the
   packaging path is exercised on every push to main
6. on tags, attaches the zip, the tarball and their checksums to a **draft**
   release

Nothing is published automatically. The draft is yours to check, describe and
publish.

## What a person does

1. Push a tag: `git tag v0.2.0 && git push origin v0.2.0`
2. Wait for the Actions run to go green. The workflow called `build` builds the
   bundle and the two Linux tarballs and creates the draft.
3. Open the draft release, confirm every asset is attached: the Windows zip at
   around 25 MB and `lanops-stream-proxy-linux-amd64-<version>.tar.gz`, each
   with a `.sha256` beside it.
4. Write the notes: what changed, and anything that has to be done on upgrade.
   Keep the "Not verified" caveat if CI still cannot execute the binary.
5. Publish.

## Required settings

No secrets are needed. The draft release uses the workflow's own `GITHUB_TOKEN`
with `contents: write`, and nothing publishes to Docker Hub.

The old Drone secrets (`dockerhub_username`, `dockerhub_token`,
`discord_webhook_url`) are no longer referenced, and neither are
`DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN`. If image publishing comes back, add
those two and a push step to the `image` job in `ci.yml`.

## Building and releasing by hand

If CI is unavailable, the same artifacts come out of:

```bash
VERSION=v0.2.0 ./resources/windows/build-bundle.sh
# dist/lanops-stream-proxy-windows-v0.2.0.zip

(cd src && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build \
   -ldflags "-s -w -X main.version=${VERSION:-v0.2.0}" \
   -o ../dist/stream-proxy ./cmd/stream-proxy)
tar -C dist -czf "dist/lanops-stream-proxy-linux-amd64-${VERSION:-v0.2.0}.tar.gz" stream-proxy
rm dist/stream-proxy
(cd dist && sha256sum lanops-stream-proxy-linux-*.tar.gz \
   > lanops-stream-proxy-linux-amd64-${VERSION:-v0.2.0}.tar.gz.sha256)
```

Then:

```bash
gh release create v0.2.0 dist/*.zip dist/*.zip.sha256 dist/*.tar.gz dist/*.tar.gz.sha256 \
  --repo LanOps/lanops-stream-proxy --draft --title v0.2.0 --notes "..."
```

Publishing a release creates the tag, which runs both workflows against that
commit, so what is attached and what is on `main` describe the same code.

## Checking a build someone sends you

Unzip it and read `VERSION.txt`. If that is missing, the bundle predates this
process and the startup line in the proxy window is the only version marker.

## Upgrading people on an older bundle

The database gains columns on first start (`AutoMigrate`), so an old `bridge.db`
keeps working. OBS sources are recreated if their URLs no longer match
`MEDIAMTX_RTMP_ADDRESS`. Nothing needs deleting, and a stream an operator had
disabled stays disabled across a reconnect, because a stream is no longer
deleted when its publisher stops.
