# Threading and Synchronization: Ants & Aardvarks

## Overview

Implemented a multithreaded scheduling system in C for a resource contention simulator. The simulator created 11 worker threads competing for access to 3 shared anthills with strict capacity limits and time penalties for synchronization errors.

Source code is omitted because course policy prohibits publishing assignment solutions.

## Problem

Each aardvark ran as an independent thread while competing for limited shared resources. The objective was to maximize throughput while preventing race conditions, deadlocks, invalid resource access, and unnecessary waiting.

## Design

I implemented a shared scheduler that coordinated access to anthills using a global mutex and condition variable.

The scheduler tracked:

- Remaining ants per anthill
- Available slurp slots
- Waiting worker threads

When a thread requested work, the scheduler would select a valid anthill with available capacity, prioritizing the hill with the most ants remaining.

## Synchronization

The implementation used:

- POSIX mutexes
- Condition variables
- Shared state management
- One time initialization protected by a global initialization lock

Resource reservations were made before invoking the simulator to prevent conflicting scheduling decisions between threads.

## Timing

Because the simulator did not explicitly signal when an anthill became available, the scheduler tracked elapsed time and released reserved slots after the slurping phase completed. Waiting threads were then notified that additional capacity was available.

## Error Recovery

If a slurp operation failed, the scheduler restored its internal bookkeeping to keep its view of resource availability consistent with the simulator state.

## Testing

Testing focused on correctness and performance by verifying that the implementation:

- Completed without deadlock
- Avoided invalid resource access
- Maintained high thread utilization
- Reduced unnecessary waiting and penalties
- Consistently completed within the required performance target

## What I Learned

This project strengthened my understanding of concurrent programming in C, particularly coordinating shared resources with mutexes and condition variables. It also reinforced the importance of maintaining consistent shared state, minimizing lock contention, and designing scheduling policies that account for performance. 

## Source Code Note

Implementation code is omitted to comply with course policy. I am happy to discuss the design, synchronization strategy, and implementation details in more depth.