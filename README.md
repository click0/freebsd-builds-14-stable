# freebsd-builds-14-stable

Ready FreeBSD `stable/14` archives (`base.txz`, `kernel.txz`, `lib32.txz`, ...), published as
[releases](https://github.com/click0/freebsd-builds-14-stable/releases) of this repository.
Kernel configs, scripts and documentation are in
[freebsd-kernel-builds](https://github.com/click0/freebsd-kernel-builds).

A release is named `<config>-<src commit>-r<N>`, with the architecture in front unless it
is amd64. Its download folder is an address for installers:
`https://github.com/click0/freebsd-builds-14-stable/releases/download/<release>`.

To copy a build from [FreeBSD CI](https://artifact.ci.freebsd.org/snapshot/stable-14/), open
[Actions > release](https://github.com/click0/freebsd-builds-14-stable/actions/workflows/release.yaml) > Run workflow.

Releases named `snapshot-<date>-<src commit>` hold only links to the official
[FreeBSD snapshot](https://download.freebsd.org/snapshots/amd64/), which FreeBSD replaces
with each new one. To make one:
[Actions > snapshot](https://github.com/click0/freebsd-builds-14-stable/actions/workflows/snapshot.yaml) > Run workflow.
