# Overview

The swupd-client project builds a binary called `swupd`, installed in `/usr/bin`, that is used as the software updater on a distro enabled for SWUPD.

# Basic usage

The `swupd` command is the entry point for all software update actions that can be taken; these actions are implemented as subcommands of `swupd`.

## Interactive help

To discover what subcommands are available to swupd, run any of the following commands:

```
# swupd
# swupd -h
# swupd --help
```

To discover what command line options are available to a swupd subcommand, run one of the following, where SUBCMD is the chosen subcommand:

```
# swupd SUBCMD -h
# swupd SUBCMD --help
```

## Updating the System

Performing a software update is simple:

```
# swupd update
```

After `swupd update` completes, your system will be updated to the latest build provided by your distro.

## Verifying the Update

`swupd` allows one to check the integrity of a software update by running:

```
# swupd verify
```

The verify action will report statistics about the currently installed build version.

# Useful Options

## Common Update/Verify Options

If your DevOps uses a special "staging" format for pre-release builds, you can update to that build version by overriding the format option:

```
# swupd update -F staging
# swupd verify -F staging
```

## Update Options

To display the currently installed build version and the latest build version, run:

```
# swupd update -s
```

## Verify Options

If you want `swupd verify` to modify the installed content to match the current version after verifying content, fixing any issues it encounters, use the -f option:

```
# swupd verify -f
```

To verify/fix a specific build version , use the `-m` option to specify the target version. This allows one to "update" to a specific build version other than the latest, or downgrade to a previous version.

```
# swupd verify -f -m 5000
```

# Other Swupd Actions

## Adding Bundles

Individual bundles can be installed on the current system:

```
# swupd bundle-add <bundle1> [<bundle2> ...]
```

## Removing Bundles

Similarly, bundles can be removed (uninstalled) from the system:

```
# swupd bundle-remove <bundlename>
```

# Checking file hashes

Every file on the system tracked by SWUPD has an special hash value associated with it. To display this hash for a file (e.g. /usr/bin/bash), run:

```
# swupd hashdump /usr/bin/bash
```