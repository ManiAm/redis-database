# Redis Data Types

## Key-Value Store

Redis is an in-memory key-value store that allows fast data access by associating unique keys with various types of values. Using `redis-cli`, you can set and get key-value pairs. Run the following command in your terminal to open an interactive Redis session:

    $ redis-cli

By default, `redis-cli` connects to `localhost:6379` and selects **database 0**. All commands in this document operate on database 0 unless stated otherwise. To use a different database, see the `SELECT` command in [Getting Started](01_redis.md#redis-databases).

> **Note:** The examples in this document include `#` comments for explanation. These are documentation annotations — do not enter them as part of an interactive `redis-cli` command.

Create a key named "mykey" with the value "Alice":

    > SET mykey Alice

Retrieve the value of "mykey":

    > GET mykey

In Redis, keys are case-sensitive — `mykey`, `Mykey`, and `myKey` are three distinct keys.

    > GET myKey
    (nil)

Key management commands:

| Command  | Description                             | Example        |
|----------|-----------------------------------------|----------------|
| `EXISTS` | Checks if a key exists.                 | `EXISTS mykey` |
| `TYPE`   | Returns the data type of a key's value. | `TYPE mykey`   |
| `DEL`    | Deletes a key and its value.            | `DEL name`     |

Examples:

    > EXISTS mykey   # Returns 1 if the key exists, 0 otherwise
    > TYPE mykey     # Returns "string" (the type of the value)
    > DEL mykey      # Returns 1 if the key was deleted, 0 if it did not exist

## Redis Keys Are Strings

In Redis, keys are always binary-safe strings, meaning they can contain arbitrary byte sequences — not just human-readable text. A key is unique within a logical database, and each key is associated with a single value of a particular data type. Even when you supply a numeric literal, Redis stores it as its string representation:

    > SET 1 "alice"

Although `1` looks like an integer, Redis stores the key as the string `"1"`. You can confirm this because `GET 1` and `GET "1"` return the same result:

    > GET 1
    "alice"
    > GET "1"
    "alice"

Note: The `TYPE` command returns the data type of the *value* stored at a key, not the type of the key itself. All keys are strings regardless of what `TYPE` reports.

Redis commands generally operate on specific value types. Attempting to use a command on the wrong type produces an error:

    > LPUSH tasks "task1"
    > GET tasks
    (error) WRONGTYPE Operation against a key holding the wrong kind of value

An important exception is `SET`, which can overwrite an existing value regardless of its previous type.

## Data Types Overview

Redis supports several value data types, each optimized for different use cases:

| Data Type             | Description                                                                     |
|-----------------------|---------------------------------------------------------------------------------|
| **String**            | A simple key-value pair, where the value is a binary-safe string (up to 512MB). |
| **List**              | An ordered collection of strings. Acts like a linked list.                      |
| **Set**               | An unordered collection of unique strings.                                      |
| **Sorted Set (Zset)** | A collection of unique strings with an associated score, sorted by score.       |
| **Hash**              | A key-value store within a key (similar to a dictionary).                       |
| **Stream**            | A log-based data structure for message queues and event processing.             |

Each type is designed for high performance and scalability, making Redis a versatile in-memory data store.

> This chapter focuses on the six traditional core Redis data types and several specialized data abstractions. Modern Redis versions also support additional data types such as JSON, time series, vector sets, and probabilistic data structures — many of which were incorporated into Redis 8.0 from separate modules.

<img src="../pics/redis_types.webp" alt="segment" width="300">

**Automatic creation and deletion:** Redis automatically creates lists, sets, sorted sets, hashes, and streams when their first element is inserted. When the last element is removed, Redis automatically deletes the corresponding key. This behavior applies to these collection types, but not universally to all Redis data types.

**Time complexity of common operations:**

| Data Type   | Operation          | Typical Time Complexity |
|-------------|--------------------|-------------------------|
| String      | `GET`, `SET`       | O(1)                    |
| List        | `LPUSH`, `RPOP`    | O(1) per element        |
| List        | `LINDEX`           | O(N) worst case         |
| Set         | `SISMEMBER`        | O(1)                    |
| Set         | `SMEMBERS`         | O(N)                    |
| Sorted Set  | `ZADD`             | O(log N) per member     |
| Sorted Set  | `ZRANGE`           | O(log N + M)            |
| Hash        | `HGET`, `HSET`     | O(1)                    |
| Hash        | `HGETALL`          | O(N)                    |
| Stream      | `XADD` (no trim)   | O(1)                    |

Here, N is the number of elements in the collection, and M is the number of returned elements.

## String

Despite the name, a Redis String is not limited to text. It is a binary-safe byte sequence (up to 512 MiB) that can hold text, integers, floats, JSON, or any arbitrary binary data. Redis automatically selects an efficient internal encoding based on the content and operations performed:

| Encoding | Description                                                                |
|----------|----------------------------------------------------------------------------|
| `int`    | Efficient representation for integers that fit in a signed 64-bit range    |
| `embstr` | Compact representation of short strings, typically ≤ 44 bytes              |
| `raw`    | General-purpose representation for longer or modified strings               |

These encodings are implementation details and may change as Redis modifies a value. They do not change its logical data type. Common use cases include caching, counters, session tokens, and simple key-value storage.

Basic String Commands:

| Command               | Description                        | Example                  |
|-----------------------|------------------------------------|--------------------------|
| `SET key value`       | Store a key with a value           | `SET name "Alice"`       |
| `GET key`             | Retrieve the value of a key        | `GET name`               |
| `APPEND key value`    | Append a value to an existing key  | `APPEND name " Johnson"` |
| `STRLEN key`          | Get the length of the value in bytes | `STRLEN name`          |

The `SET` and `GET` commands introduced in the [Key-Value Store](#key-value-store) section are the primary string operations. Calling `SET` on an existing key overwrites its value:

    > SET mykey "Hello, Redis!"
    > SET mykey "Updated Value"
    > GET mykey             # Output: "Updated Value"

You can append data to an existing key:

    > SET message "Hello"
    > APPEND message ", World!"
    > GET message   # Output: "Hello, World!"

Redis strings can store JSON as well, but Redis treats the value as an opaque string — it cannot interpret or individually manipulate the JSON fields using ordinary string commands:

    > SET user '{"name": "Alice", "age": 30}'
    > GET user

For operations on individual JSON fields and nested structures, use Redis's dedicated JSON data type (`JSON.SET`, `JSON.GET`).

Numeric Operations:

| Command              | Description                      | Example                  |
|----------------------|----------------------------------|--------------------------|
| `INCR key`           | Increment a numeric key's value  | `INCR counter`           |
| `DECR key`           | Decrement a numeric key's value  | `DECR counter`           |
| `INCRBY key n`       | Increment by a specific value    | `INCRBY counter 5`       |
| `DECRBY key n`       | Decrement by a specific value    | `DECRBY counter 2`       |
| `INCRBYFLOAT key n`  | Increment a floating-point value | `INCRBYFLOAT price 1.5`  |

When a string value contains a valid integer, Redis supports atomic increment and decrement operations. These are limited to signed 64-bit integers. If the key does not exist, Redis initializes it to `0` before performing the operation. Note that `GET counter` returns a string (e.g., `"5"`), whereas `INCR counter` returns an integer reply:

    > SET counter 0

Incrementing by 1 (INCR):

    > INCR counter
    > GET counter  # Output: 1

Incrementing by a specific value (INCRBY):

    > INCRBY counter 5
    > GET counter  # Output: 6

Decrementing by 1 (DECR):

    > DECR counter
    > GET counter  # Output: 5

## List

A Redis list is an ordered collection of strings that allows duplicate elements. It supports efficient insertion and removal at both ends, making it useful for queues, stacks, and task processing. Internally, Redis uses optimized encodings (listpack and quicklist) rather than a simple linked list.

List Commands:

| Command                 | Description                                    | Example                        |
|-------------------------|------------------------------------------------|--------------------------------|
| `LPUSH key value`       | Add value(s) to the left of the list           | `LPUSH tasks "task1"`          |
| `RPUSH key value`       | Add value(s) to the right of the list          | `RPUSH tasks "task2"`          |
| `LRANGE key start stop` | Get elements from a list                       | `LRANGE tasks 0 -1`           |
| `LLEN key`              | Get the length of a list                       | `LLEN tasks`                   |
| `LPOP key`              | Remove and get the first element               | `LPOP tasks`                   |
| `RPOP key`              | Remove and get the last element                | `RPOP tasks`                   |
| `BLPOP key timeout`     | Remove and get the first element (blocking)    | `BLPOP tasks 5` (waits 5 sec) |
| `BRPOP key timeout`     | Remove and get the last element (blocking)     | `BRPOP tasks 5` (waits 5 sec) |
| `LREM key count value`  | Remove elements matching value from the list   | `LREM tasks 2 "task1"`        |
| `LINDEX key index`      | Get an element at a specific index             | `LINDEX tasks 1`              |
| `LSET key index value`  | Set the value of an element at a given index   | `LSET tasks 1 "updated_task"` |
| `LTRIM key start stop`  | Trim the list to keep only a range of elements | `LTRIM tasks 1 3`             |

Adding elements to the left (LPUSH):

    > LPUSH mylist "A"
    > LPUSH mylist "B"
    > LPUSH mylist "C"
    > LRANGE mylist 0 -1    # ["C", "B", "A"]

Adding elements to the right (RPUSH):

    > RPUSH mylist "D"
    > LRANGE mylist 0 -1    # ["C", "B", "A", "D"]

Getting a subset of elements (LRANGE):

    > LRANGE mylist 0 1     # First 2 elements only

Getting the length of a list (LLEN):

    > LLEN mylist    # 4

Removing and returning the first element (LPOP):

    > LPOP mylist    # "C"

Removing and returning the last element (RPOP):

    > RPOP mylist    # "D"

Blocking pop operations:

- `BLPOP` and `BRPOP` are blocking pop commands that return both the key name and the removed element.
- If the list is empty, Redis blocks **the requesting client connection** (not the server) until an element is available or the timeout expires.
- A timeout of `5` means wait for up to five seconds. A timeout of `0` means wait indefinitely.
- If an element is immediately available, the command returns without waiting.
- Useful for message queues where workers wait for new tasks.

Removing specific elements (LREM):

    > DEL tasks
    > RPUSH tasks "a" "b" "a" "c" "a"   # [a, b, a, c, a]
    > LREM tasks 2 "a"                  # Removes the first 2 occurrences of "a"
    > LRANGE tasks 0 -1                 # [b, c, a]

Getting an element by index (LINDEX):

    > LINDEX tasks 1  # "c"

Setting an element by index (LSET):

    > LSET tasks 1 "x"         # Replaces index 1 ("c") with "x"
    > LRANGE tasks 0 -1        # [b, x, a]

Trimming a list (LTRIM):

    > LTRIM tasks 0 1          # Keeps only indices 0 through 1
    > LRANGE tasks 0 -1        # [b, x]

## Set

A Redis Set is an unordered collection of unique strings. Unlike lists, sets do not allow duplicate values, making them ideal for removing duplicates, tracking unique items, and performing set operations (union, intersection, difference).

Set Commands:

| Command                   | Description                                | Example                          |
|---------------------------|--------------------------------------------|----------------------------------|
| `SADD key value`          | Add value(s) to a set                      | `SADD fruits "apple" "banana"`   |
| `SMEMBERS key`            | Get all members of a set                   | `SMEMBERS fruits`                |
| `SISMEMBER key value`     | Check if a value exists in a set           | `SISMEMBER fruits "apple"`       |
| `SCARD key`               | Get the number of elements in a set        | `SCARD fruits`                   |
| `SREM key value`          | Remove a value from a set                  | `SREM fruits "banana"`           |
| `SUNION key1 key2`        | Get the union of multiple sets             | `SUNION fruits vegetables`       |
| `SINTER key1 key2`        | Get the intersection of multiple sets      | `SINTER fruits berries`          |
| `SDIFF key1 key2`         | Get the difference between multiple sets   | `SDIFF fruits tropical_fruits`   |
| `SPOP key`                | Remove and return a random element         | `SPOP fruits`                    |
| `SRANDMEMBER key`         | Get a random element without removing it   | `SRANDMEMBER fruits`             |
| `SMOVE source dest value` | Move an element from one set to another    | `SMOVE fruits tropical "banana"` |

Adding elements to a Set (SADD):

    > SADD myset "apple"
    > SADD myset "banana"
    > SADD myset "cherry"
    > SADD myset "banana"  # Duplicate, won't be added

Retrieving all elements from a Set (SMEMBERS). Note that the returned order is not guaranteed:

    > SMEMBERS myset

Checking if an element exists (SISMEMBER):

    > SISMEMBER myset "banana"

Getting the number of elements in a Set (SCARD):

    > SCARD myset

Removing an element from a Set (SREM):

    > SREM myset "banana"

Getting the union of sets (SUNION):

    > SADD set1 "apple" "banana" "cherry"
    > SADD set2 "cherry" "date" "elderberry"
    > SUNION set1 set2

Getting the intersection of sets (SINTER):

    > SINTER set1 set2

Getting the difference of sets (SDIFF). This is directional — it returns members present in `set1` but not in `set2`:

    > SDIFF set1 set2

Removing and returning a random element (SPOP):

    > SPOP myset

Getting a random element without removing it (SRANDMEMBER):

    > SRANDMEMBER myset

Moving an element between sets (SMOVE):

    > SMOVE set1 set2 "banana"

## Sorted Set (Zset)

A Sorted Set (ZSET) in Redis is similar to a regular Set, but each element is associated with a score, which determines its sorted order. This makes ZSETs perfect for use cases like leaderboards, ranking systems, and time-series data.

Members must be unique, but multiple members can share the same score. Scores are double-precision floating-point numbers. Members with equal scores are ordered lexicographically.

While a score is explicitly assigned and used for sorting, rank is dynamically calculated based on the scores of all members in the set.

- **Score** is a numerical value associated with each member, used to determine its position in the set.
- **Rank** is the zero-based index representing the member's position. `ZRANK` orders from lowest score to highest; `ZREVRANK` reverses that order.

For example, if a leaderboard has:

- "Alice" (100 points)
- "Bob" (200 points)
- "Charlie" (150 points)

"Bob" has the highest score (200) but a rank of 2 (zero-based). "Alice", despite being the lowest scorer, has a rank of 0.

<img src="../pics/rank-example.png" alt="segment" width="500">

Sorted Set Commands:

| Command                                  | Description                                     | Example                                 |
|------------------------------------------|-------------------------------------------------|-----------------------------------------|
| `ZADD key score value`                   | Add a value with a score to a sorted set        | `ZADD leaderboard 100 "player1"`        |
| `ZCARD key`                              | Get the number of elements in a sorted set      | `ZCARD leaderboard`                     |
| `ZSCORE key value`                       | Get the score of a value                        | `ZSCORE leaderboard "player2"`          |
| `ZRANK key value`                        | Get the rank of a value (0-based, ascending)    | `ZRANK leaderboard "player2"`           |
| `ZREVRANK key value`                     | Get the rank of a value (descending order)      | `ZREVRANK leaderboard "player2"`        |
| `ZRANGE key min max BYSCORE`             | Get elements within a score range               | `ZRANGE leaderboard 50 100 BYSCORE`     |
| `ZRANGE key start stop`                  | Get elements from a sorted set                  | `ZRANGE leaderboard 0 -1`               |
| `ZRANGE key start stop REV`              | Get elements in descending order                | `ZRANGE leaderboard 0 2 REV`            |
| `ZREM key value`                         | Remove a value from a sorted set                | `ZREM leaderboard "player1"`            |
| `ZREMRANGEBYSCORE key min max`           | Remove elements within a score range            | `ZREMRANGEBYSCORE leaderboard 50 100`   |
| `ZREMRANGEBYRANK key start stop`         | Remove elements by rank range                   | `ZREMRANGEBYRANK leaderboard 0 2`       |
| `ZINCRBY key increment value`            | Increment the score of a value                  | `ZINCRBY leaderboard 10 "player2"`      |
| `ZUNIONSTORE dest numkeys key1 key2 ...` | Union multiple sorted sets into one             | `ZUNIONSTORE result 2 zset1 zset2`      |
| `ZINTERSTORE dest numkeys key1 key2 ...` | Intersect multiple sorted sets                  | `ZINTERSTORE result 2 zset1 zset2`      |

> **Note:** `ZRANGEBYSCORE` and `ZREVRANGE` have been deprecated since Redis 6.2 in favor of the extended `ZRANGE` command with `BYSCORE` and `REV` options. The deprecated forms still work but are not recommended for new code.

Adding elements to a sorted set (ZADD):

    > ZADD leaderboard 100 "Alice"
    > ZADD leaderboard 200 "Bob"
    > ZADD leaderboard 150 "Charlie"

Getting the number of elements in a sorted set (ZCARD):

    > ZCARD leaderboard  # 3

Getting the score of an element (ZSCORE):

    > ZSCORE leaderboard "Alice"  # 100

Getting rank of an element in ascending order (ZRANK):

    > ZRANK leaderboard "Alice"  # 0

Getting rank of an element in descending order (ZREVRANK):

    > ZREVRANK leaderboard "Alice"  # 2

Getting elements by score range (ZRANGE BYSCORE):

    > ZRANGE leaderboard 100 200 BYSCORE

Retrieving elements in ascending order (ZRANGE):

    > ZRANGE leaderboard 0 -1

Retrieving elements in descending order with scores (ZRANGE REV WITHSCORES):

    > ZRANGE leaderboard 0 -1 REV WITHSCORES
    1) "Bob"
    2) "200"
    3) "Charlie"
    4) "150"
    5) "Alice"
    6) "100"

Incrementing an element's score (ZINCRBY). If the member does not exist, `ZINCRBY` creates it with the given increment as its score:

    > ZINCRBY leaderboard 50 "Alice"

Removing an element (ZREM):

    > ZREM leaderboard "Charlie"

Removing elements by score range (ZREMRANGEBYSCORE):

    > ZREMRANGEBYSCORE leaderboard 100 150

Removing elements by rank (ZREMRANGEBYRANK):

    > ZREMRANGEBYRANK leaderboard 0 1

Storing the union of sorted sets (ZUNIONSTORE). By default, scores of matching members are added:

    > ZADD zset1 100 "Alice" 200 "Bob"
    > ZADD zset2 150 "Charlie" 200 "Bob"

    > ZUNIONSTORE result_set 2 zset1 zset2
    > ZRANGE result_set 0 -1 WITHSCORES
    1) "Alice"
    2) "100"
    3) "Charlie"
    4) "150"
    5) "Bob"
    6) "400"

Storing the intersection of sorted sets (ZINTERSTORE):

    > ZINTERSTORE result_set 2 zset1 zset2
    > ZRANGE result_set 0 -1 WITHSCORES
    1) "Bob"
    2) "400"

## Hash

A Redis hash is a collection of field-value pairs stored under a single key, similar to a dictionary in Python or an object in JSON. Hashes are useful for storing structured data like user profiles, configuration settings, or metadata.

Hash Commands:

| Command                            | Description                          | Example                           |
|------------------------------------|--------------------------------------|-----------------------------------|
| `HSET key field value`             | Set a field in a hash                | `HSET user:1 name "Alice"`        |
| `HLEN key`                         | Get the number of fields in a hash   | `HLEN user:1`                     |
| `HGETALL key`                      | Get all fields and values from a hash | `HGETALL user:1`                 |
| `HKEYS key`                        | Get all field names in a hash        | `HKEYS user:1`                    |
| `HVALS key`                        | Get all values in a hash             | `HVALS user:1`                    |
| `HGET key field`                   | Get a field from a hash              | `HGET user:1 name`                |
| `HMGET key field1 field2`          | Get multiple fields from a hash      | `HMGET user:1 name age`           |
| `HEXISTS key field`                | Check if a field exists in a hash    | `HEXISTS user:1 name`             |
| `HINCRBY key field increment`      | Increment an integer field           | `HINCRBY user:1 age 1`            |
| `HINCRBYFLOAT key field increment` | Increment a float field              | `HINCRBYFLOAT user:1 balance 2.5` |
| `HDEL key field`                   | Delete a field from a hash           | `HDEL user:1 name`                |

> **Note:** To delete an entire hash (or any Redis key), use the general-purpose `DEL key` command.

Setting hash fields (HSET):

    > HSET user:1001 name "Alice" age 30 city "New York"

This creates a hash under the key `user:1001` with fields:

    name → "Alice"
    age  → 30
    city → "New York"

Getting the number of fields in a hash (HLEN):

    > HLEN user:1001  # 3

Getting all fields and values (HGETALL):

    > HGETALL user:1001

    1) "name"
    2) "Alice"
    3) "age"
    4) "30"
    5) "city"
    6) "New York"

Getting all field names (HKEYS):

    > HKEYS user:1001

    1) "name"
    2) "age"
    3) "city"

Getting all values (HVALS):

    > HVALS user:1001

    1) "Alice"
    2) "30"
    3) "New York"

Getting a single field (HGET):

    > HGET user:1001 name

Getting specific fields (HMGET):

    > HMGET user:1001 name city

Checking if a field exists (HEXISTS):

    > HEXISTS user:1001 age

Incrementing an integer field (HINCRBY):

    > HINCRBY user:1001 age 2

Incrementing a float field (HINCRBYFLOAT):

    > HINCRBYFLOAT user:1001 balance 10.5

Deleting a field (HDEL):

    > HDEL user:1001 age

Deleting an entire hash (DEL):

    > DEL user:1001

A Redis hash does not directly support nested data structures as field values. Applications can store serialized JSON inside a hash field, or use Redis's dedicated JSON data type when hierarchical data needs to be accessed and modified directly:

    > HSET user:1002 name "Bob" details '{"age": 25, "city": "Los Angeles"}'

## Stream

A Redis stream is an append-oriented log of entries ordered by monotonically increasing entry IDs. Each entry contains one or more field-value pairs. Streams support replay, range queries, and consumer groups, making them useful for real-time messaging, event logging, and data pipelines.

Stream Commands:

| Command                           | Description                              | Example                             |
|-----------------------------------|------------------------------------------|-------------------------------------|
| `XADD key * field value`         | Add an entry to a stream                 | `XADD mystream * user "Alice"`      |
| `XRANGE key start end`           | Get entries within a range               | `XRANGE mystream - +`               |
| `XREAD COUNT n STREAMS key id`   | Read entries from a stream               | `XREAD COUNT 2 STREAMS mystream 0`  |
| `XDEL key id`                    | Delete an entry by ID                    | `XDEL mystream 1739757732472-0`     |
| `XGROUP CREATE key groupname id` | Create a consumer group                  | `XGROUP CREATE mystream mygroup 0`  |
| `XREADGROUP GROUP g consumer ...`| Read entries as a consumer group member  | `XREADGROUP GROUP mygroup c1 ...`   |
| `XACK key groupname id`          | Acknowledge processing of an entry       | `XACK mystream mygroup <id>`        |
| `XPENDING key groupname`         | Inspect unacknowledged entries           | `XPENDING mystream mygroup`         |

To add an entry to a stream named `mystream`:

    > XADD mystream * temperature 25 humidity 60

- `*` → Auto-generates a unique ID for the entry (applications can also supply explicit IDs)
- `temperature 25` → A field (temperature) with a value (25)
- `humidity 60` → Another field (humidity) with a value (60)

Auto-generated IDs follow the format `<millisecondsTimestamp>-<sequenceNumber>`. The sequence component distinguishes entries sharing the same millisecond. IDs must be strictly increasing within a stream.

Reading messages in a range (XRANGE):

    > XRANGE mystream - +

    1) 1) "1739757732472-0"
    2) 1) "temperature"
        2) "25"
        3) "humidity"
        4) "60"

Each stream entry consists of one or more field-value pairs, identified by a unique auto-generated ID.

Reading entries from a stream (XREAD):

    > XREAD COUNT 2 STREAMS mystream 0

Deleting an entry (XDEL). Use the ID returned by `XADD`:

    > XDEL mystream 1739757732472-0

Consumer groups enable multiple clients to share stream processing:

    > XGROUP CREATE mystream mygroup 0 MKSTREAM

- `mygroup` → Consumer group name.
- `0` → Read entries from the start.
- `MKSTREAM` → Create the stream if it doesn't exist.

Reading entries as a consumer group member:

    > XREADGROUP GROUP mygroup consumer1 COUNT 2 STREAMS mystream >

The `>` tells Redis to deliver only new (undelivered) entries. After processing an entry, acknowledge it with `XACK`:

    > XACK mystream mygroup 1739757732472-0

`XACK` removes the entry from the group's pending entries list — it does not delete the entry from the stream. Use `XPENDING` to inspect delivered but unacknowledged entries.

## Specialized Data Abstractions

The following types are not distinct data types internally. They are command sets built on top of existing types (String or Sorted Set), providing higher-level functionality.

| Abstraction          | Built On   | Description                                              |
|----------------------|------------|----------------------------------------------------------|
| **Bitmap**           | String     | Tracking individual boolean states efficiently.          |
| **Bitfield**         | String     | Storing and manipulating compact fixed-width integers.   |
| **HyperLogLog**      | String     | Approximate distinct-element counting.                   |
| **Geospatial Index** | Sorted Set | Storing coordinates and performing spatial queries.      |

### Bitmap

Bitmaps are not a separate data type — they are operations on strings that treat each byte as an array of bits. Each bit can be 0 or 1, making bitmaps ideal for tracking boolean states efficiently (e.g., daily user logins, feature flags, or online/offline status).

A bitmap key can hold up to 2^32 bits (512 MB), so you can track over 4 billion distinct boolean values in a single key. However, bitmaps are not sparse — setting a bit at a very large offset requires Redis to allocate the intervening bytes, which can consume significant memory and temporarily block the server during allocation.

| Command                                 | Description                                                      | Example                       |
|-----------------------------------------|------------------------------------------------------------------|-------------------------------|
| `SETBIT key offset value`               | Sets or clears a specific bit at an offset.                      | `SETBIT logins 7 1`          |
| `GETBIT key offset`                     | Retrieves a specific bit.                                        | `GETBIT logins 7`            |
| `BITCOUNT key [start end]`              | Counts the number of bits set to 1.                              | `BITCOUNT logins`            |
| `BITOP operation destkey key [key ...]` | Performs bitwise operations (AND, OR, XOR, NOT) between strings. | `BITOP AND destkey key1 key2` |
| `BITPOS key bit [start end]`            | Finds the first bit set to 1 or 0 in a string.                  | `BITPOS logins 1`            |

Example — tracking daily logins (using day-of-year as the offset):

    > SETBIT user:1001:logins 0 1    # User logged in on day 0
    > SETBIT user:1001:logins 1 1    # User logged in on day 1
    > SETBIT user:1001:logins 2 0    # User did not log in on day 2
    > BITCOUNT user:1001:logins      # Output: 2 (logged in on 2 days)

### Bitfield

The `BITFIELD` command treats a Redis string as an array of packed, fixed-width integers at arbitrary bit offsets. Unlike bitmaps (which work with individual bits), bitfields let you read, write, and atomically increment multi-bit integer fields within a single key — useful for compact counters, game stats, or sensor data.

| Subcommand                              | Description                                              | Example                                      |
|-----------------------------------------|----------------------------------------------------------|----------------------------------------------|
| `BITFIELD key GET type offset`          | Read an integer of the given type at the bit offset.     | `BITFIELD stats GET u8 0`                    |
| `BITFIELD key SET type offset value`    | Write an integer at the bit offset.                      | `BITFIELD stats SET u8 0 42`                 |
| `BITFIELD key INCRBY type offset delta` | Atomically increment an integer at the bit offset.       | `BITFIELD stats INCRBY u8 0 10`              |
| `BITFIELD key OVERFLOW WRAP\|SAT\|FAIL` | Set the overflow behavior for subsequent operations.     | `BITFIELD stats OVERFLOW SAT INCRBY u8 0 200`|

Type specifiers use the format `u<bits>` for unsigned or `i<bits>` for signed integers (e.g., `u8` is an unsigned 8-bit integer, `i16` is a signed 16-bit integer). The maximum width is 64 bits for signed and 63 bits for unsigned types.

Example — storing two 8-bit counters in a single key:

    > BITFIELD counters SET u8 0 100     # Set first counter (bits 0–7) to 100
    > BITFIELD counters SET u8 8 200     # Set second counter (bits 8–15) to 200
    > BITFIELD counters GET u8 0         # Read first counter: 100
    > BITFIELD counters GET u8 8         # Read second counter: 200
    > BITFIELD counters INCRBY u8 0 10   # Increment first counter by 10: 110

Multiple subcommands can be chained in a single `BITFIELD` call:

    > BITFIELD counters GET u8 0 GET u8 8
    1) (integer) 110
    2) (integer) 200

### HyperLogLog

HyperLogLog is a probabilistic data structure used to estimate the number of unique elements (cardinality) in a dataset. Internally, it is stored as a String with a special encoding. It trades perfect accuracy for extreme memory efficiency — a HyperLogLog uses up to approximately 12 KB of memory, excluding other Redis object overhead. Small HyperLogLogs can use considerably less memory through a sparse representation. Memory usage does not grow proportionally with the number of distinct elements.

The trade-off is that the count is approximate (with a standard error of approximately 0.81%), but for use cases like counting unique visitors, unique IP addresses, or unique search queries, this is acceptable.

| Command                     | Description                              | Example                           |
|-----------------------------|------------------------------------------|-----------------------------------|
| `PFADD key value`           | Add an element to a HyperLogLog          | `PFADD unique_users 1234`         |
| `PFCOUNT key`               | Get an estimated count of unique elements | `PFCOUNT unique_users`           |
| `PFMERGE destkey key1 key2` | Merge multiple HyperLogLogs into one     | `PFMERGE all_users users1 users2` |

Adding elements and counting unique items:

    > PFADD visitors "user1"
    > PFADD visitors "user2"
    > PFADD visitors "user1"   # Duplicate, does not increase count
    > PFCOUNT visitors         # Output: 2

Merging two HyperLogLogs (e.g., combining unique visitors from two pages):

    > PFADD page1_visitors "user1" "user2" "user3"
    > PFADD page2_visitors "user2" "user4" "user5"
    > PFMERGE all_visitors page1_visitors page2_visitors
    > PFCOUNT all_visitors     # Output: ~5

Use HyperLogLog when you need to count distinct items and a small margin of error is acceptable. If you need exact counts, use a Set instead (at the cost of higher memory usage).

### Geospatial Index

Geospatial indexes store longitude/latitude coordinates and support location-based queries such as finding nearby points of interest or calculating distances. Under the hood, Redis uses a sorted set with geohash-encoded scores.

| Command                                                 | Description                            | Example                                               |
|---------------------------------------------------------|----------------------------------------|-------------------------------------------------------|
| `GEOADD key longitude latitude member`                  | Add a location to a geospatial index   | `GEOADD cities 13.361389 38.115556 "Palermo"`         |
| `GEODIST key member1 member2 unit`                      | Get the distance between two locations | `GEODIST cities Palermo Catania km`                   |
| `GEOSEARCH key FROMMEMBER member BYRADIUS radius unit`  | Search for locations within a radius   | `GEOSEARCH cities FROMMEMBER Palermo BYRADIUS 100 km` |
| `GEOSEARCH key FROMLONLAT lon lat BYRADIUS radius unit` | Search from a coordinate               | `GEOSEARCH cities FROMLONLAT 13.36 38.11 BYRADIUS 100 km` |

> **Note:** `GEORADIUS` has been deprecated since Redis 6.2 in favor of `GEOSEARCH`, which supports both `FROMMEMBER` and `FROMLONLAT` queries.

Adding locations and querying distance:

    > GEOADD cities 13.361389 38.115556 "Palermo"
    > GEOADD cities 15.087269 37.502669 "Catania"
    > GEODIST cities Palermo Catania km
    "166.2742"

Finding all cities within 200 km of Palermo:

    > GEOSEARCH cities FROMMEMBER Palermo BYRADIUS 200 km ASC
    1) "Palermo"
    2) "Catania"

---

[← Previous: Getting Started](01_redis.md) | [Next: Key Expiration & TTL →](03_redis_key_ttl.md)
