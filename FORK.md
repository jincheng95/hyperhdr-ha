# Fork notes

Personal fork of [Shaffer-Softworks/hyperhdr-ha](https://github.com/Shaffer-Softworks/hyperhdr-ha),
maintained at `jincheng95/hyperhdr-ha` and installed through HACS as a custom repository.

Pushing to `upstream` is disabled at the git level (`remote.upstream.pushurl = DISABLED`).
Only `origin` is writable.

## Versioning scheme

Fork releases append a **fourth numeric segment** to the upstream version they are based on:

```
v<UPSTREAM_MAJOR>.<MINOR>.<PATCH>.<FORK_ITERATION>
```

The fork iteration starts at `1` and increments for each fork-only release built on the
same upstream base. It resets to `1` whenever the fork is rebuilt on a newer upstream tag.

```
v1.0.0        upstream
v1.0.0.1      fork, first change on top of upstream 1.0.0
v1.2.1        upstream
v1.2.1.1      fork, rebuilt on upstream 1.2.1
v1.3.3        upstream
v1.3.3.1      fork, rebuilt on upstream 1.3.3
v1.3.3.2      fork, second change on the same base
v1.3.5.1      fork, rebuilt on upstream 1.3.5
v1.4.5.1      fork, rebuilt on upstream 1.4.5               <- current
```

Ordering is monotonic under HACS's `AwesomeVersion` comparison, which compares segment by
segment: `1.0.0 < 1.0.0.1 < 1.0.0.2 < 1.0.1 < 1.1.0 < 1.1.0.1`. A new upstream release
therefore always outranks every fork build on the previous base, so HACS will never offer a
stale fork build as an upgrade over a newer upstream one, and never mistake an upstream
version for a downgrade.

`custom_components/hyperhdr/manifest.json` carries the same string without the leading `v`.

## Cutting a fork release

Upstream's `release.yml` workflow is `workflow_dispatch`-only and creates a release branch
plus a pull request. That ceremony is unnecessary here, so releases are cut locally instead.
`hacs.json` keeps upstream's `zip_release: true` / `filename: hyperhdr.zip`, so the release
must carry a `hyperhdr.zip` asset whose contents sit at the **zip root** (`manifest.json`,
`__init__.py`, …) — HACS unpacks that into `custom_components/hyperhdr/`.

```sh
VERSION=1.4.5.2                       # bump the fourth segment
# edit custom_components/hyperhdr/manifest.json -> "version": "$VERSION"
git commit -am "chore: bump manifest to $VERSION"
rm -f hyperhdr.zip
( cd custom_components/hyperhdr && zip -r ../../hyperhdr.zip . -x "*__pycache__/*" -x "*.pyc" )
git add hyperhdr.zip && git commit -m "build: hyperhdr.zip for v$VERSION"
git tag "v$VERSION" && git push origin master "v$VERSION"
gh release create "v$VERSION" hyperhdr.zip --title "v$VERSION" --notes "..."
```

## Picking up a new upstream release

```sh
git fetch upstream --tags
git merge upstream/master        # resolve manifest.json version by hand
# set manifest version to <new upstream>.1, then cut a release as above
```

Conflict-prone files:

- `manifest.json` conflicts on the `version` field every time. The fork's `name`, `codeowners`
  and URL changes sit beside it.
- `hacs.json` can conflict on `name`.
- `manifest.json` also conflicts when upstream adds a key beside `documentation`, as v1.3.1 did
  with `dependencies: ["ffmpeg"]`. Keep upstream's key and the fork's URL.

After every merge, grep the integration for `async_set_config` and
`async_update_smoothing_config`. The only `setconfig` call should be the one inside
upstream's `config_write.async_write_config_section`. Any other hit is a partial write that
would reset the instance config.

## Local changes vs upstream

### Branding

`manifest.json` and `hacs.json` carry the name `HyperHDR (jincheng95 fork)`, `@jincheng95` is
added to `codeowners` (HACS renders codeowners as the repository authors), and
`documentation` / `issue_tracker` point at this fork rather than upstream.

### `light.py` — no fork delta

Upstream [#119](https://github.com/Shaffer-Softworks/hyperhdr-ha/pull/119) (433d7d2) makes the
same deletion as the fork's d4170d7. Both stop the second un-scale that walked solid colours
toward white on every brightness change. #119 also caches the full-brightness RGB for the
session and floors solid-colour brightness at 12. The fork took upstream's `light.py` verbatim
in v1.2.1.1 and now carries no change to it.

### `smoothing_config.py`, `select.py` — no fork delta

HyperHDR's `setconfig` treats its payload as the whole instance config. A fragment fails schema
validation, auto-correct re-creates every missing required section (`leds`, `device`, `network`,
`general`) from defaults, and the result is saved. A smoothing-only write reset the 241-LED
layout on 2026-08-23.

The fork carried a full-config guard (`async_patch_config_section`) from v1.1.0.x to v1.3.3.1.
Upstream v1.3.5 (#139, issue #137) ships the same read-modify-write in `config_write.py`, used
by the smoothing entities and the HDR Tone Mapping select, so the fork took upstream's files
verbatim in v1.3.5.1. Upstream refuses a write only when `device` or `leds` is missing from the
`getconfig` reply (the fork also checked `network` and `general`). A real `getconfig` reply
carries all four, so the narrower check changes nothing in practice.

The entities register on this install because the server has `localAdminAuth: false`. The web
UI also saves whole configs, so an API write and a UI save can overwrite each other.

### Upstream v1.3.x and v1.4.x — taken as is

The LED Colors camera now serves HLS by transcoding to H.264 with ffmpeg (#120, #123, #126), so
the manifest depends on Home Assistant's `ffmpeg` integration. The HyperHDR version warning
cutoff moved to 22.0.0.0. Upstream also committed a stray `tools.yaml` (a Portainer tool list)
at the repo root. The fork keeps it to avoid a standing delta, and it never reaches the zip.

v1.3.4 and v1.3.5 retry instances that fail to connect at startup (#132), log in before
`getconfig` when an admin password is set (#129), make camera and priority light names
translatable (#133), and move to `hyperhdr-py-sickkick` 0.2.4. Upstream also committed a stray
`smoothing_config-137.patch` at the repo root, kept for the same reason as `tools.yaml`.

v1.4.5 closes the LED Colors imagestream 30 s after the last viewer leaves (#131), so HyperHDR
stops JPEG-encoding frames nobody watches. The first snapshot after an idle spell waits up to
3 s for a fresh frame. It also adds a Basque translation (#145).

### Deliberately NOT changed

`async_turn_on` still writes the server-side adjustment (`brightness` % / `luminanceGain`) in
addition to scaling the RGB. If that adjustment *does* apply to colour priorities on a given
HyperHDR build, brightness is effectively applied twice and the dimming curve is squared —
50 % renders as 25 %. Upstream asserts it does *not* apply to colour priorities (that assertion
is the entire premise of issue #99), but upstream never verified it against physical LED
output; their notes list "Physical LED appearance" under "Not automated".

Removing the adjustment write is therefore **not** safe without measuring it first, since it
would reintroduce #99 on any build where upstream's premise is wrong. To settle it on a given
server: set a solid colour, then change *only* `luminanceGain` via the HyperHDR JSON-RPC API
(`{"command":"adjustment","adjustment":{"luminanceGain":0.2}}`) without touching the colour
priority, and watch whether the strip dims. If it does, the adjustment write can be dropped
from the solid-colour path in a future fork release.

Note also that `luminanceGain` is an **instance-global** setting, so it dims a running
video-grabber ambilight too. Any automation handing the instance over to capture should set
brightness back to 100 % as it does so.
