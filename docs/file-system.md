# Jumbo File System

## Overview

Implemented a direct indexed file system in C on top of a simulated block device. The file system supported persistent directories, regular files, metadata, append operations, reads, deletion, and block reclamation.

Source code is omitted because course policy prohibits publishing assignment solutions.

## Design

The file system was built around four block types:

- Superblocks
- Directory blocks
- Inodes
- Data blocks

Directory blocks stored file and directory metadata, while inodes tracked file size and direct pointers to data blocks. Block allocation and reclamation were managed through the provided storage layer.

Helper routines simplified common operations such as locating directory entries, adding and removing entries, and identifying block types.

## Features

The implementation supported:

- Mounting and initializing a persistent file system
- Directory creation, navigation, listing, and removal
- File creation, deletion, reading, writing, and metadata retrieval
- Binary safe append operations
- Automatic block allocation and reclamation
- POSIX error reporting

## Write Path

The append implementation handled:

- Empty and existing files
- Partial block writes
- Multi block writes
- Dynamic block allocation
- Metadata updates
- Allocation rollback on failure

Care was taken to ensure failed writes did not leave the file system in an inconsistent state.

## Testing

Testing verified:

- File and directory operations
- Multi block append behavior
- Partial reads
- Persistence across mount and unmount
- Block reclamation after deletion
- Error handling
- Memory correctness using Valgrind

## What I Learned

This project strengthened my understanding of file system design, block based storage, inode management, and metadata consistency. It also reinforced the importance of maintaining correctness during allocation, writes, and recovery from failures.

## Source Code Note

Implementation code is omitted to comply with course policy. I am happy to discuss the file system design, implementation decisions, and debugging process in more depth.