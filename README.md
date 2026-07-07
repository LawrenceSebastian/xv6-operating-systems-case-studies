# Systems Programming Case Studies

This repository documents selected systems programming projects completed in C. Source code is omitted because course policy prohibits publishing assignment solutions.

The focus is on system design, implementation decisions, debugging, testing, and the operating systems concepts behind each project.

## Case Studies

### [Threading and Synchronization: Ants & Aardvarks](docs/threading-synchronization.md)

Designed a multithreaded scheduler for a resource contention simulator with 11 worker threads, 3 shared resources, strict capacity limits, and real time penalties for synchronization errors.

Focus areas:
- POSIX threads
- Mutexes and condition variables
- Shared state management
- Deadlock avoidance
- Performance optimization

### [Jumbo File System](docs/jumbo-file-system.md)

Implemented a direct indexed file system in C on top of a simulated block device, including persistent directories, inodes, file metadata, append only writes, reads, deletion, error handling, and block reclamation.

Focus areas:
- File system design
- Block allocation and reclamation
- Inode management
- Binary data handling
- Metadata consistency
- Failure recovery

## Tools

- C
- POSIX threads
- Simulated block storage
- Make
- Valgrind
- Git

## Note

Implementation code is omitted to comply with course policy. I am happy to discuss the design decisions and implementation details in more depth.