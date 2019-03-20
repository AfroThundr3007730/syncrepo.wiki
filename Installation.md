## Dependencies

Besides the obvious Bash and Coreutils, there are a few binaries needed for some script functions:

* `curl` - web requests and such
* `rsync` - for upstream synchronization
* `debmirror` - for apt repositories
* `clamavmirror` - for ClamAV definitions

The script also uses rsync and apache to serve the repositories over rsync (for mirroring) and HTTP (for clients).

## Manual Steps

TODO: Document the repository setup steps

## Automated Setup

Maybe later...