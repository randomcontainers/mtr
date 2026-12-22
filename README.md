# mtr

Container images with [mtr](https://github.com/traviscross/mtr), which combines traceroute and ping: it finds the hops on the way to a host and keeps probing each of them, so you see where packets are lost or delayed. It has a live display and writes reports as text, JSON, CSV or XML. mtr is compiled from the release tag and runs without root for ICMP traces. The default image adds dig and fping. The images are rebuilt when mtr tags a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by the mtr project. Report problems with the image in this repository and mtr bugs at [traviscross/mtr](https://github.com/traviscross/mtr/issues).

## Quick start

Trace the route to a host in the live display:

```sh
docker run --rm -it ghcr.io/randomcontainers/mtr example.org
```

Press `q` to quit, `d` to switch between the statistics and the charts of recent round-trip times, `n` to switch host names on and off, and `h` for the other keys. The live display needs a terminal, so keep `-it`.

For scripts and tickets, write a report instead. By default mtr sends 10 probes to each hop, one per second, and prints the report about 15 seconds later:

```sh
# Full host names, 20 probes per hop
docker run --rm ghcr.io/randomcontainers/mtr --report-wide -c 20 example.org

# Addresses only, as JSON
docker run --rm ghcr.io/randomcontainers/mtr -n --json example.org > report.json

# Host names and addresses, and the network (AS number) each hop belongs to
docker run --rm ghcr.io/randomcontainers/mtr --report-wide -b -z example.org

# Every host in hosts.txt, one per line, as CSV
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/mtr \
  -n --csv -F hosts.txt > report.csv
```

A hop that shows `???` did not answer. Many routers limit how many replies they send, so loss at one hop matters only when the hops after it show loss as well.

`-z` and `-y` look up the networks in DNS, at `origin.asn.cymru.com`. Write internationalized host names in their ASCII form, `xn--...`.

## Which modes need root

The image runs as UID 1000. mtr hands the probing to a second program, `mtr-packet`, which first tries raw sockets. Those need root and the `NET_RAW` capability; with Docker, `--cap-add NET_RAW` without `--user 0` changes nothing, because the capability does not reach a process that is not root. Without raw sockets it uses the kernel's ICMP ping sockets, which are enough for a complete ICMP trace:

| Mode | As UID 1000, no extra flags | With `--user 0 --cap-add NET_RAW` |
|---|---|---|
| ICMP (default) | every hop | every hop |
| TCP (`-T`) | only the destination, hops on the way show as `???` | every hop |
| UDP (`-u`) | nothing, every hop shows as `???` | every hop |
| SCTP (`-S`) | only the destination | every hop |
| MPLS labels (`-e`) | not shown | shown |
| Intervals below one second (`-i 0.2`) | refused | allowed |

```sh
# TCP connections to port 443, which pass firewalls that drop ICMP
docker run --rm --user 0 --cap-add NET_RAW ghcr.io/randomcontainers/mtr -r -T -P 443 example.org

# UDP probes, as traceroute sends them
docker run --rm --user 0 --cap-add NET_RAW ghcr.io/randomcontainers/mtr -r -u example.org
```

Docker gives root in a container `NET_RAW` by default and Podman does not; `--cap-add NET_RAW` works with both. `mtr-packet` opens its sockets first and then gives up all capabilities for good.

Two limits come from mtr 0.97. In UDP mode without raw sockets, `mtr-packet` receives the replies and then discards them, so the mode is of no use without root. `-M`/`--mark` fails even as root, because `mtr-packet` has given up the capability it needs by the time it sets the mark. SCTP also needs the `sctp` module in the host's kernel. mtr ends a trace early when more than 12 hops are silent, which an unprivileged TCP trace to a distant host runs into; `-U 30` raises that limit.

The programs have no setuid bit and no file capabilities. mtr's own `make install` sets one or the other on `mtr-packet`, but a file with `cap_net_raw+ep` does not start under `--cap-drop ALL`, and `no-new-privileges` disables both.

### Ping sockets

A user may open a ping socket when one of their groups is in the range `net.ipv4.ping_group_range`, which covers IPv6 too. Docker sets that range to `0 2147483647` in every container that has its own network namespace, so ICMP traces work as UID 1000 or any other UID, also under `--cap-drop ALL`. Where the range does not include your group, mtr stops with `Failure to open IPv4 sockets: Permission denied`:

- With `--network host`, the host's setting applies. systemd sets `0 2147483647` by default, and `sysctl net.ipv4.ping_group_range` shows the current value.
- With `--network container:<name>`, the setting of that container applies.
- Podman sets `0 0`. With rootful Podman, pass `--sysctl net.ipv4.ping_group_range="0 2147483647"`.
- Rootless Podman, rootless Docker and Docker with `userns-remap` cannot set that range, because the kernel accepts only group IDs that the container's user namespace maps. Run mtr as root in the container with `--user 0 --cap-add NET_RAW`.

### Networks between the container and the host

On Docker's default bridge network the first hop is the bridge's gateway, and the probes leave through network address translation. On Linux, `--network host` traces from the host's own interfaces, and also gives you IPv6, which the default bridge does not have. Several mtr containers that run at the same time with `--network host` can pick the same ICMP ID, and all but the first then fail with `Address in use`; add `--pid host` to give them different IDs.

Docker Desktop, rootless Docker and rootless Podman pass traffic through a network stack in user space, which may not carry the replies of the hops in between. If a trace shows only the destination there, run it on a Linux host with `--network host`.

## dig and fping in the default image

The default image adds the BIND tools (`dig`, `host`, `nslookup`, `delv` and others) and fping, for the questions that come before and after a trace:

```sh
# Does the name resolve, and to which addresses?
docker run --rm --entrypoint dig ghcr.io/randomcontainers/mtr +short example.org A example.org AAAA

# Which of these hosts answer at all?
docker run --rm --entrypoint fping ghcr.io/randomcontainers/mtr 192.168.1.1 192.168.1.20 example.org

# Which network does 8.8.4.4 belong to? The address goes in with its numbers reversed.
docker run --rm --entrypoint dig ghcr.io/randomcontainers/mtr +short TXT 4.4.8.8.origin.asn.cymru.com
```

## What is in the image

| Area | Details |
|---|---|
| Programs | `mtr` and `mtr-packet` in `/usr/local/bin` |
| Displays | Live display with statistics, character charts and Braille charts (`--displaymode 0` to `3`) |
| Reports | Text (`-r`, `-w`), JSON (`-j`), CSV (`-C`), XML (`-x`) and the raw format for other programs (`-l`) |
| Probes | ICMP, UDP, TCP and SCTP over IPv4 and IPv6 |
| Default image | dig and the other BIND tools, and fping |

Not included: the GTK window (`-g`), the man page (`mtr --help` lists the options, except `-S`/`--sctp`) and the bash completion. `mtr -vv` lists the features mtr was compiled with. The commit and the configure options are in `/usr/local/share/randomcontainers/mtr/buildinfo`.

The environment variable `MTR_OPTIONS` holds options that mtr reads before the ones on the command line.

## Default or slim

Use the default image (`latest`) for general work. It adds dig and fping, so one image tells a name that does not resolve from a host that is down and from a problem on the way (see [dig and fping in the default image](#dig-and-fping-in-the-default-image)). `slim` has mtr and the libraries it needs. Use it to build your own image, or for traces alone.

The default image is also published as `ghcr.io/randomcontainers/mtr-dig-fping`, built in the [mtr-dig-fping](https://github.com/randomcontainers/mtr-dig-fping) repository with the same contents and a different digest.

## Tags

`<version>` is an mtr release such as `0.97`. `<major>` is its first number, `0`, and follows the newest release in that series. mtr's versions have two parts, so there is no shorter form in between.

| Default (with dig and fping) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<major>` | `slim`, `<version>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current mtr version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

mtr writes its reports to standard output, so most traces need no mount. Mount a directory at `/work`, the working directory, when mtr reads host names from a file (`-F`). To run as your own user, which matters when that file is readable only by you:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

`-F -` reads the host names from standard input instead; add `-i` to `docker run` for that.

## Extending the slim image

Use a `slim` tag as the base for your own image. It has no dig or fping, so their updates do not rebuild it. The entrypoint is `["tini", "--", "mtr"]`, so `CMD` holds mtr's options. This image traces the hosts in a file you mount at `/work/hosts.txt` and prints CSV:

```dockerfile
FROM ghcr.io/randomcontainers/mtr:slim-alpine@sha256:...
CMD ["-n", "--csv", "-c", "30", "-F", "/work/hosts.txt"]
```

The image runs as UID 1000, so switch to `USER root` to install distro packages, then back to `USER 1000:1000`. The packages mtr needs are listed in `/usr/local/share/randomcontainers/mtr/runtime-deps`. To pick up new mtr releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/mtr:latest \
  --repo randomcontainers/mtr --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/mtr:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/mtr
```

Images from `ghcr.io/randomcontainers/mtr-dig-fping` are built in [randomcontainers/mtr-dig-fping](https://github.com/randomcontainers/mtr-dig-fping), so use `randomcontainers/mtr-dig-fping` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/mtr:latest --format '{{ json .SBOM }}'
```

mtr is compiled here, so it is not in the SBOM and image scanners do not check it. Its version and commit are in `/usr/local/share/randomcontainers/mtr/buildinfo`.

mtr's tarballs have no checksums or signatures and its tags are not signed, so each version is pinned to the commit of its tag. The build clones the `v<version>` tag of [traviscross/mtr](https://github.com/traviscross/mtr) and stops unless the tag points to the commit recorded in `package.yml`, so a tag that is moved after the version was picked up fails the build. It also stops unless mtr was compiled with IPv6, the live display, JSON output and support for ping sockets.

## Updates

The project checks the `v<version>` tags of [traviscross/mtr](https://github.com/traviscross/mtr/tags) several times a day. A release is picked up once its tag is 24 hours old. The new version and the commit of its tag are then committed to `package.yml` and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new dig or fping image is published, and all of them at least every 7 days, so distro security fixes, including those for ncurses and Jansson, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_COMMIT=<commit from package.yml> \
  -t mtr:local .
```

Use `Dockerfile.alpine` for the Alpine image. It passes `-D_XOPEN_SOURCE_EXTENDED=1` to the compiler, because mtr 0.97 does not compile with musl without it; upstream has [fixed that](https://github.com/traviscross/mtr/pull/669) for the next release. `--build-arg JOBS=<n>` limits the number of parallel compile jobs. The default image is generated from the `combos` entry in `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci).

## Licenses

mtr is licensed under the GNU General Public License, version 2. Two files compiled into it have other terms: `portability/queue.h`, from FreeBSD, is under the three-clause BSD license, and `portability/error.c` is under version 2 of the LGPL. Only the Alpine build compiles `error.c`, because musl has no `error()` function. The image's license label is `GPL-2.0-only AND BSD-3-Clause AND LGPL-2.0-only`.

`/usr/local/share/randomcontainers/mtr/licenses/` has mtr's `COPYING` (GPLv2), `BSDCOPYING` and `AUTHORS`. The Alpine image adds `NOTICE.error`, the header of `error.c`, and `LICENSE.lgpl-2.0`. mtr's source tree has no copy of that license, so it comes from [`licenses/`](licenses/) in this repository. The Ubuntu and Alpine packages in the image keep their own licenses.

The corresponding source for each image:

- mtr: every version has a GitHub release in this repository, named `v<version>`, with `mtr-<version>.tar.gz`, an archive of the commit that was compiled. The build applies no patches. `/usr/local/share/randomcontainers/mtr/source` names the upstream commit and links to that release.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every build option.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The default image adds the BIND tools and fping. Their sources and license files are described in [randomcontainers/dig](https://github.com/randomcontainers/dig#licenses) and [randomcontainers/fping](https://github.com/randomcontainers/fping#licenses). The default image's license label is `GPL-2.0-only AND BSD-3-Clause AND LGPL-2.0-only AND MPL-2.0 AND ISC AND BSD-2-Clause AND MIT AND CC0-1.0 AND BSD-4.3TAHOE AND Unlicense`.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
