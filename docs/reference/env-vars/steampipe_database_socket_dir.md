---
title: STEAMPIPE_DATABASE_SOCKET_DIR
sidebar_label: STEAMPIPE_DATABASE_SOCKET_DIR
---

# STEAMPIPE_DATABASE_SOCKET_DIR

Sets the directory in which the Steampipe database makes its unix socket, the one Steampipe connects through as the `root` user. By default, the socket is in the database's data directory, under [STEAMPIPE_INSTALL_DIR](/docs/reference/env-vars/steampipe_install_dir).

A unix socket path can be at most 107 bytes long on Linux and 103 on macOS, so an install directory whose path is longer than about 75 bytes stops Steampipe with `the database socket path is too long`. Set `STEAMPIPE_DATABASE_SOCKET_DIR` to a short directory to keep the install directory where it is.

The directory must be one that only you can write to: Steampipe refuses a link, a directory owned by another user, or one that its group or others can write to. If the directory does not exist, Steampipe creates it with mode `0700`. A directory under `$XDG_RUNTIME_DIR` fits on Linux, and one under `$TMPDIR` on macOS.

The variable must be set when the Steampipe service starts. Other Steampipe commands find the socket of a running service without it. If the directory is removed while the service runs, as a logout can remove `$XDG_RUNTIME_DIR`, run `steampipe service stop`, then start the service again.

## Usage

Put the socket of a per-project install in the user's runtime directory:

```bash
export STEAMPIPE_INSTALL_DIR=~/src/my-project/.steampipe
export STEAMPIPE_DATABASE_SOCKET_DIR=$XDG_RUNTIME_DIR/steampipe-my-project
```
