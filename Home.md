# Overview

The swupd-client package provides a reference implementation of a software update client which performs file level updates of an OS, preferentially using binary deltas whenever possible for efficiency under an assumption that the OS develops with a release process aimed at rapidly deploying small incremental changes.

# Basic client usage

For basics about how to use the client program, see [[this page|https://clearlinux.org/documentation/clear-linux/guides/maintenance/swupd-guide]].

# Testing

* [[Functional-test-suite]]
* [[Coverage-report]]

# Server documentation

The update content is created with swupd-server, which lives in a [[separate repo|https://github.com/clearlinux/swupd-server]], and is documented [[here|https://github.com/clearlinux/swupd-server/wiki]].

# Reporting bugs

See [[Reporting-bugs]].