This page documents the road map of the project. It will be updated whenever a feature is added, other features not specified here are required, goals are completed or new goals are created.

## Goals

- Be able to run a simple shell.

## Steps

- Create a message passing system.
- Build a vfs.
- Add support for a fat32 initramfs.
- Write an elf loader.
- Create a user space.
- Create a set of system calls \(not all at once\) \(open, write, read, close, thread_create, fork, exec, exit, get_tid, destroy_thread, malloc, free\)
- Write a driver for ahci hard drives.
- Add support for gpt disks.
- Allow mounting of fat32 partitions on the hard disk.
