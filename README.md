# Local-Network-Distributed-Task-Manager

Required Files:

A. Core Modules
  1. protocol.h
  2. taskcfg.h / taskcfg.c
  3. transport.h / transport.c
  4. crc32.h / crc32.c
  5. config.h

B. Server Binary
  1. main.c
  2. clients.c / clients.h
  3. workers.c / workers.h
  4. queue.c / queue.h
  5. dispatch.c / dispatch.h

C. Worker Binary
  1. main.c
  2. discover.c / discover.h
  3. exec.c / exec.h
  4. workdir.c / workdir.h

D. Client Binary

  1. main.c
  2. submit.c / submit.h
  3. commands.c / commands.h

E. Build & Runtime FIles
  1. Makefile 
