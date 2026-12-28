# Redis Lab

A beginner-friendly, step-by-step guide to learning Redis — from installation and basic commands to replication, scripting, and client integration.


## Redis

Redis (Remote Dictionary Server) is an open-source, in-memory data structure store. It stores data as key-value pairs, where each key maps to a value of a specific type — such as strings, lists, sets, hashes, sorted sets, or streams. Unlike traditional disk-oriented databases, Redis keeps its entire working dataset in RAM, which enables very fast read and write operations.

Redis is commonly used for caching, session management, real-time analytics, rate limiting, and messaging. It also supports optional disk persistence, replication, and clustering for production deployments.

The diagram below illustrates the most common use case: the [cache-aside](https://github.com/ManiAm/relational-databases/blob/master/docs/32_application_level_caching.md#cache-aside) (lazy loading) pattern.

<img src="pics/redis_usage_new.png" alt="Cache-aside pattern" width="550">

The application manages both database access and cache population. When a client requests data, the application first checks Redis (step 1). If the data is found (a cache hit), it is returned directly from memory — no database query needed. If the data is not in the cache (a cache miss), the application fetches it from the persistent database (step 2), returns it to the client, and stores a copy in Redis with a TTL (step 3) so that subsequent requests for the same data are served with low latency from the cache.

> **Licensing:** Redis 7.2 and earlier used the BSD 3-Clause license. Redis 7.4 adopted RSALv2/SSPLv1. Redis 8.0+ restored OSI-approved open-source licensing through AGPLv3.

### How Redis Works (Architecture)

Redis achieves exceptional speed through two key design choices: storing its working dataset in RAM and executing core commands sequentially on a single main thread. Understanding these internals helps explain both Redis's strengths and its limitations.

#### In-Memory Storage

Traditional disk-oriented databases maintain their persistent datasets on disk while caching frequently accessed data in memory (via buffer pools and OS page caches) to reduce disk I/O. Redis, by contrast, keeps its entire working dataset in RAM, allowing data operations to execute without reading from disk.

Simple Redis commands such as `GET`, `SET`, and `INCR` can execute within microseconds on the server. However, end-to-end latency also includes network communication, serialization, and operating system overhead.

The tradeoff is that RAM is volatile and typically more expensive per gigabyte than disk storage. Redis provides optional persistence mechanisms — RDB snapshots and AOF logging — to recover data after a restart or failure. The amount of potential data loss depends on the persistence configuration (covered in [Persistence](docs/06_redis_persistence.md)).

<img src="pics/redis-compare.png" alt="segment" width="500">

#### Single-Threaded Command Execution

Redis primarily executes core client commands sequentially on a single main thread. This design eliminates the overhead of thread synchronization (locks, context switches) and keeps the code simple and predictable. Since each operation runs on in-memory data structures, Redis can process hundreds of thousands of simple operations per second on typical hardware — though actual throughput depends on factors like command complexity, data size, and network conditions.

However, Redis is not entirely single-threaded. It uses background threads and child processes for persistence operations (RDB snapshots, AOF rewriting) and asynchronous memory reclamation. Starting with Redis 6, it also supports configurable network I/O threads, with further improvements in Redis 8. Network I/O can therefore be processed in parallel while **core commands continue to execute sequentially on the main thread**.

#### I/O Multiplexing (How One Thread Serves Many Clients)

If Redis executes commands on a single main thread, how does it handle thousands of concurrent connections? The answer is **I/O multiplexing** using system calls like `epoll` (Linux) or `kqueue` (macOS).

Instead of dedicating a thread to each client connection, Redis registers all client sockets (non-blocking) with the OS and asks: "notify me when any of these sockets have data ready to read." The OS monitors all sockets efficiently and wakes Redis only when there's actual work to do.

<img src="pics/redis-multiplexing.png" alt="Redis I/O multiplexing" width="700">

The diagram above shows this in action. Four clients connect through sockets managed by the OS kernel. The I/O multiplexer (`epoll` / `kqueue`) monitors all sockets and reports which ones have data ready — in this example, Sockets 1 and 3. The Redis server's main thread (event loop) then performs non-blocking reads on those sockets, fills per-client input buffers, and parses and executes each command one at a time against in-memory data.

The flow works like this:

1. Clients establish connections to Redis (thousands can be connected simultaneously).
2. Redis registers their non-blocking sockets with the OS I/O multiplexing mechanism.
3. The OS reports which sockets are ready for I/O.
4. Redis reads incoming bytes into per-client input buffers.
5. Redis parses and executes complete commands sequentially on the main thread.
6. Redis generates responses and sends them to the corresponding clients.

> **Note:** This describes the simplified single-threaded model. Redis 6+ supports optional I/O threads for network processing, as described in the previous section.

**Analogy — The Restaurant:** Imagine a restaurant with one extremely fast chef (Redis thread). A waiter (epoll) watches all tables and tells the chef only when a table has placed an order. The chef processes orders one at a time from a ticket queue, but since each dish is prepared almost instantly (in-memory operations), hundreds of tables are served with barely any wait.

#### Tradeoffs and Scaling

The single-threaded command execution design means one slow command (e.g., `KEYS *` on a large database) blocks all other clients until it finishes. For production workloads, use `SCAN` as an incremental alternative to `KEYS`. Redis mitigates scaling limitations through:

- **I/O threading** — Parallelize network I/O across multiple threads while keeping command execution single-threaded (Redis 6+).
- **Multiple instances** — Run separate Redis servers on different ports to utilize more CPU cores (covered in [Multiple Redis Instances](docs/01_redis.md#multiple-redis-instances)).
- **Pipelining** — Send multiple commands without waiting for each individual response, reducing network round-trip overhead. Note that pipelining does not make commands execute in parallel, nor does it guarantee atomicity (covered in [Python Client](docs/12_redis_client_python.md#pipelines)).
- **Read replicas** — Offload read traffic to replica servers. Redis uses asynchronous replication by default, so replicas may temporarily return stale data (covered in [Replication](docs/14_redis_replication.md)).
- **Redis Cluster** — Shard data across multiple nodes for horizontal scaling (covered in [Replication](docs/14_redis_replication.md#redis-cluster-horizontal-scaling)).

## Documentation

### Fundamentals

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 01 | [Getting Started](docs/01_redis.md)                           | Installation, redis-cli, logical databases, and multiple instances |
| 02 | [Data Types](docs/02_redis_data_types.md)                     | Strings, lists, sets, sorted sets, hashes, streams, and more       |

### Key Management

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 03 | [Key Expiration & TTL](docs/03_redis_key_ttl.md)              | Setting timeouts on keys and checking remaining TTL                |
| 04 | [Key Scanning & Listing](docs/04_redis_key_search.md)         | Finding keys with KEYS, SCAN, and pattern matching                 |
| 05 | [Key Management Commands](docs/05_redis_key_commands.md)      | OBJECT, RENAME, MOVE, FLUSHDB, and other key operations            |

### Persistence & Messaging

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 06 | [Persistence & Data Storage](docs/06_redis_persistence.md)    | RDB snapshots, AOF logging, and hybrid persistence                 |
| 07 | [Publish/Subscribe](docs/07_redis_pub_sub.md)                 | Real-time messaging with channels and pattern subscriptions        |

### Performance & Atomicity

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 08 | [Pipelining](docs/08_redis_pipelining.md)                     | Batching commands to reduce network round-trips                    |
| 09 | [Transactions](docs/09_redis_transaction.md)                  | MULTI/EXEC, DISCARD, and optimistic locking with WATCH             |
| 10 | [Lua Scripting](docs/10_redis_lua.md)                         | Server-side scripting with EVAL, EVALSHA, and error handling       |

### Client Integration

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 11 | [Client Libraries](docs/11_redis_client_libs.md)              | Overview of Redis clients for various programming languages        |
| 12 | [Python Client](docs/12_redis_client_python.md)               | Using redis-py: data types, pipelines, transactions, WATCH         |

### Monitoring

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 13 | [Monitoring & GUI](docs/13_redis_monitor.md)                  | MONITOR, MEMORY, SLOWLOG, LATENCY, and GUI tools                   |

### Scaling

| #  | Topic                                                         | Description                                                        |
|----|---------------------------------------------------------------|--------------------------------------------------------------------|
| 14 | [Replication & Clustering](docs/14_redis_replication.md)      | Primary-replica setup, Sentinel, and Redis Cluster                 |
