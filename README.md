# Slate

A TOML v1.0.0 parser and writer for Cave. `parse` reads a whole document
strictly, as the [specification](https://toml.io/en/v1.0.0) defines it, and
reports the kind, line and column of the first problem. The document is an
arena of typed nodes named by integer ids, read through dotted paths with
defaults or step by step, and it can be built or changed and written back as
TOML.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:slate=../slate/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`slate::parse`). Import a type
only to write its name: `use slate::Document` for a function parameter,
`use slate::DateTime` to build one. `match` arms on a `Kind` or an
`ErrorKind` need no import.

Slate uses only `std`. It was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### Reading a configuration

A node is named by an `i32` id; the root table is id 0. `get` returns the id
of a table member, or -1. Every function accepts -1 (or any other id that
names nothing) and answers "absent", so lookups chain without checks.

```cave
use slate::Kind

fn main() -> i32 {
    let text = std::bytes_from_str("title = \"demo\"\n\n[server]\nhost = \"localhost\"\nport = 8080\ntls = { enabled = true }\n")
    match slate::parse(&text) {
        Ok(doc) => {
            // Dotted paths from the root, with a default for anything missing.
            print(slate::i64_or(&doc, "server.port", 80))               // 8080
            print(slate::bool_or(&doc, "server.tls.enabled", false))    // true
            print(slate::i64_or(&doc, "server.workers", 4))             // 4

            var host: bytes = seq_new()
            let found = slate::string_or(&doc, "server.host", "0.0.0.0", &mut host)
            print(&host)                                                // localhost

            // Or step by step: ids, kinds and typed reads.
            let server = slate::get(&doc, 0, "server")                  // 0 is the root table
            let port = slate::get(&doc, server, "port")
            match slate::kind(&doc, port) {
                Integer => { print("port is an integer") }
                _ => { print("port is something else") }
            }
            match slate::as_i64(&doc, port) {
                Some(v) => { print(v) }                                 // 8080
                None => { }
            }
            print(slate::get(&doc, server, "missing"))                  // -1
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            slate::append_error(&mut msg, e)
            print(&msg)
            return 1
        }
    }
}
```

The `_or` functions return the default both when the path leads nowhere and
when the value there has another type. To tell those apart, look the node up
and ask for its `kind`.

A path is split at every dot, so a key that itself contains a dot (as in
`"example.com" = 1`) is reached with `get`, which takes the key whole.

### Arrays, tables and dates

Arrays and tables are read by position. An array of tables (`[[user]]`) is an
array whose elements are tables. In a path, a number indexes an array.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("ports = [8000, 8001]\n\n[[user]]\nname = \"ada\"\njoined = 2024-03-09\n\n[[user]]\nname = \"bo\"\njoined = 2023-11-30\n")
    match slate::parse(&text) {
        Ok(doc) => {
            let users = slate::get(&doc, 0, "user")
            for i in 0..slate::array_len(&doc, users) {
                let user = slate::array_at(&doc, users, i)
                var line: bytes = seq_new()
                let ok = slate::string_copy(&doc, slate::get(&doc, user, "name"), &mut line)
                match slate::as_date_time(&doc, slate::get(&doc, user, "joined")) {
                    Some(d) => {
                        std::append_str(&mut line, " joined in ")
                        std::append_i64_decimal(&mut line, d.year as i64)
                    }
                    None => { }
                }
                print(&line)                    // ada joined in 2024, then bo joined in 2023
            }

            // The members of a table, in document order.
            for i in 0..slate::table_len(&doc, 0) {
                var key: bytes = seq_new()
                let ok = slate::table_key_at(&doc, 0, i, &mut key)
                print(&key)                     // ports, then user
            }

            // A number in a path indexes an array.
            print(slate::i64_or(&doc, "ports.1", 0))    // 8001
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

The four date and time types share one struct, `DateTime`: `year`, `month`,
`day`, `hour`, `minute`, `second`, `nanosecond`, `offset_minutes`, and
`has_date`, `has_time`, `has_offset` saying which parts the value has. Parts
that are absent are zero. `kind` tells the four apart as `OffsetDateTime`,
`LocalDateTime`, `LocalDate` and `LocalTime`.

### Errors

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("name = \"demo\"\n\n[server]\nport = 8080\nport = 8081\n")
    match slate::parse(&text) {
        Ok(doc) => { return 0 }
        Err(e) => {
            match e.kind {
                DuplicateKey => { print("a key is set twice") }
                _ => { print("some other problem") }
            }
            print(e.line)                       // 5
            print(e.column)                     // 1
            print(e.offset)                     // 36
            var msg: bytes = seq_new()
            slate::append_error(&mut msg, e)
            print(&msg)                         // line 5, column 1: duplicate key
            return 1
        }
    }
}
```

A `ParseError` has a `kind`, a 1-based `line`, a 1-based `column` counted in
bytes, and the 0-based byte `offset`. The first problem in document order is
the one reported.

| `ErrorKind` | Meaning | Example |
|---|---|---|
| `TooLarge` | the input is longer than `max_input_len()` | |
| `InvalidUtf8` | bytes that are not UTF-8 (overlong forms and surrogates included) | |
| `ControlCharacter` | a control character TOML forbids, or a carriage return without a line feed | a NUL in a comment |
| `UnexpectedEnd` | the input ends inside a key, value, array, inline table or header | `a = [1, 2` |
| `UnexpectedCharacter` | a character that cannot be where it is | `a = 1 b = 2`, `a = {x = 1,}`, a newline in an inline table |
| `InvalidKey` | a key is missing or malformed | `= 1`, `a..b = 1`, `[]` |
| `InvalidValue` | a value is missing or is no TOML value | `a = `, `a = True`, `a = .5` |
| `UnterminatedString` | a string is not closed; the position is its opening quote | `a = "abc` |
| `InvalidEscape` | an unknown escape, too few hex digits, or not a Unicode scalar value | `"\q"`, `"\uD800"` |
| `InvalidNumber` | a malformed integer or float | `01`, `1__0`, `0x`, `+0x1`, `5.`, `1e` |
| `IntegerOutOfRange` | an integer outside the `i64` range | `9223372036854775808` |
| `FloatOutOfRange` | a float too large to be finite | `1e400` |
| `InvalidDateTime` | a malformed date or time, or a field out of range | `2023-02-29`, `24:00:00`, `07:32` |
| `DuplicateKey` | a key is set twice, or a header names a key that holds a plain value | `a = 1` then `a = 2` |
| `DuplicateTable` | a table is defined twice | `[a]` then `[a]`; `a.b = 1` then `[a]` |
| `NotATable` | a dotted key or header passes through a value that is not a table | `a = 1` then `a.b = 2` |
| `ImmutableTable` | a dotted key or header would add to an inline table | `a = {}` then `a.b = 1` |
| `StaticArray` | a header would add to an array written as a value | `a = []` then `[[a]]` |
| `TooDeep` | nesting deeper than `max_depth()` | |

### Writing TOML

Build a document from `new_document`, or change one that was parsed, and
`serialize` it. The functions that add a value return the new node's id, or
-1 when they refuse (see the table below); they never trap.

```cave
fn main() -> i32 {
    var doc = slate::new_document()
    let title = slate::set_string(&mut doc, 0, "title", "demo")
    let server = slate::add_table(&mut doc, 0, "server")
    let port = slate::set_i64(&mut doc, server, "port", 8080)
    let ratio = slate::set_f64(&mut doc, server, "ratio", 0.75)
    let tags = slate::add_array(&mut doc, server, "tags")
    let t0 = slate::push_string(&mut doc, tags, "a b")
    let t1 = slate::push_string(&mut doc, tags, "c")
    let users = slate::add_array(&mut doc, 0, "user")
    let ada = slate::push_table(&mut doc, users)
    let name = slate::set_string(&mut doc, ada, "full name", "Ada \"A\" Example")
    let admin = slate::set_bool(&mut doc, ada, "admin", true)

    var out: bytes = seq_new()
    slate::serialize(&doc, &mut out)
    let w = fs::write_all(1, &out)

    // What was written reads back as the same document.
    match slate::parse(&out) {
        Ok(again) => { print(slate::equal(&doc, &again)) }      // true
        Err(e) => { return 1 }
    }
    return 0
}
```

This prints

```toml
title = "demo"

[server]
port = 8080
ratio = 0.75
tags = ["a b", "c"]

[[user]]
"full name" = "Ada \"A\" Example"
admin = true
```

and then `true`.

`serialize` writes one normal form, whatever the input looked like:

- in each table, the plain values first, as `key = value` lines in their
  order; then each sub-table as a `[section]`, and each non-empty array that
  holds only tables as `[[sections]]`;
- other arrays on one line, with any tables inside them as inline tables;
- a table whose members are all sections gets no header of its own;
- keys bare when they can be (`A-Z a-z 0-9 _ -`), otherwise quoted;
- strings as basic strings on one line, with `\"`, `\\`, `\b`, `\t`, `\n`,
  `\f`, `\r` and `\uXXXX` for other control characters;
- integers in decimal; floats as the shortest text that reads back to the
  same value (`1e+21`, `0.1`, `-0.0`), and `inf`, `-inf`, `nan`;
- dates and times with `T` between date and time, the fraction without
  trailing zeros, and the offset as `Z` or `+HH:MM`.

Comments, blank lines and the original spelling of values are not kept.
Parsing the output gives a document that is `equal` to the original, and
serializing that gives the same text again.

## API

All functions are in the module `slate`. `doc` is a `&Document` (or
`&mut Document` for the functions that change it), and ids are `i32`.

### Parsing and errors

| Function | Does |
|---|---|
| `parse(input: &[u8]) -> Result<Document, ParseError>` | Parses a TOML 1.0.0 document. |
| `append_error(out: &mut bytes, e: ParseError)` | Appends `line L, column C: description`. |
| `max_depth() -> i32` | The nesting limit, 128. |
| `max_input_len() -> i32` | The input limit, 67108864 bytes. |
| `max_nodes() -> i32` | The limit on nodes in one document, 67108864. |

### Reading

| Function | Does |
|---|---|
| `kind(doc, id: i32) -> Kind` | The node's type; `Kind::Missing` when the id names nothing. |
| `get(doc, table: i32, key: &str) -> i32` | The member of a table with exactly this key, or -1. |
| `get_path(doc, path: &str) -> i32` | The node at a dotted path from the root, or -1. |
| `get_path_from(doc, from: i32, path: &str) -> i32` | The same, starting at node `from`. |
| `array_len(doc, id: i32) -> i32` | The number of elements; 0 when not an array. |
| `array_at(doc, id: i32, i: i32) -> i32` | Element `i`, or -1. |
| `table_len(doc, id: i32) -> i32` | The number of members; 0 when not a table. |
| `table_key_at(doc, id: i32, i: i32, out: &mut bytes) -> bool` | Appends the key of member `i`; false when there is none. |
| `table_value_at(doc, id: i32, i: i32) -> i32` | The value of member `i`, or -1. |
| `as_i64(doc, id: i32) -> Option<i64>` | An integer's value. |
| `as_f64(doc, id: i32) -> Option<f64>` | A float's value; an integer is converted. |
| `as_bool(doc, id: i32) -> Option<bool>` | A boolean's value. |
| `as_date_time(doc, id: i32) -> Option<DateTime>` | The value of any of the four date and time kinds. |
| `string_copy(doc, id: i32, out: &mut bytes) -> bool` | Appends a string's text; false when not a string. |
| `string_eq(doc, id: i32, text: &str) -> bool` | Whether the node is a string equal to `text`. |
| `string_len(doc, id: i32) -> i32` | A string's length in bytes, or -1. |
| `i64_or(doc, path: &str, default: i64) -> i64` | The integer at a path, or the default. |
| `f64_or(doc, path: &str, default: f64) -> f64` | The float (or integer) at a path, or the default. |
| `bool_or(doc, path: &str, default: bool) -> bool` | The boolean at a path, or the default. |
| `string_or(doc, path: &str, default: &str, out: &mut bytes) -> bool` | Appends the string at a path, or the default; true when found. |
| `equal(a: &Document, b: &Document) -> bool` | Whether two documents hold the same data. |

`equal` compares tables without regard to the order of their keys, and
arrays in order. Types must match (`1` is not `1.0`), NaN equals NaN, and
`0.0` does not equal `-0.0`. Whether a table was written inline, with dotted
keys or under a header makes no difference.

### Building and writing

| Function | Does |
|---|---|
| `new_document() -> Document` | A document with an empty root table. |
| `set_string(doc, table: i32, key: &str, value: &str) -> i32` | Sets a key to a string. |
| `set_i64(doc, table: i32, key: &str, value: i64) -> i32` | Sets a key to an integer. |
| `set_f64(doc, table: i32, key: &str, value: f64) -> i32` | Sets a key to a float. |
| `set_bool(doc, table: i32, key: &str, value: bool) -> i32` | Sets a key to a boolean. |
| `set_date_time(doc, table: i32, key: &str, value: DateTime) -> i32` | Sets a key to a date, time or date-time. |
| `add_table(doc, table: i32, key: &str) -> i32` | Adds an empty table under a new key. |
| `add_array(doc, table: i32, key: &str) -> i32` | Adds an empty array under a new key. |
| `push_string(doc, array: i32, value: &str) -> i32` | Appends a string to an array. |
| `push_i64(doc, array: i32, value: i64) -> i32` | Appends an integer. |
| `push_f64(doc, array: i32, value: f64) -> i32` | Appends a float. |
| `push_bool(doc, array: i32, value: bool) -> i32` | Appends a boolean. |
| `push_date_time(doc, array: i32, value: DateTime) -> i32` | Appends a date, time or date-time. |
| `push_table(doc, array: i32) -> i32` | Appends an empty table. |
| `push_array(doc, array: i32) -> i32` | Appends an empty array. |
| `serialize(doc, out: &mut bytes)` | Appends the document as TOML. |
| `serialize_table(doc, id: i32, out: &mut bytes) -> bool` | Appends one table as a TOML document of its own. |
| `serialize_value(doc, id: i32, out: &mut bytes) -> bool` | Appends one node as a TOML value on one line. |

Each `set_`, `add_` and `push_` function returns the id of the node it made,
or -1 having changed nothing when:

- the id given is not a table (for `set_` and `add_`) or not an array (for
  `push_`);
- `add_table` or `add_array` names a key that exists;
- a `set_` function names a key that holds a table or an array (a `set_`
  function replaces an existing string, number, boolean or date in place,
  keeping its id and its position);
- the new node would be deeper than `max_depth()`, or the document already
  holds `max_nodes()` nodes;
- a `DateTime` is not valid: no part present, an offset without both a date
  and a time, or a field out of range.

There is no function that removes a node.

## What is accepted

Slate implements TOML 1.0.0 and rejects everything else, with one exception:
a UTF-8 byte order mark at the very start of the input is skipped.

Where the specification leaves a choice:

- A CRLF inside a multi-line string is stored as a single LF.
- Second 60 is accepted when the minute is 59 (a leap second), and otherwise
  rejected. `23:59:60` and `1990-12-31T15:59:60-08:00` are valid; `23:58:60`
  is not.
- Fractional seconds are kept to nanoseconds; further digits are dropped
  (truncated, not rounded).
- Years run from 0000 to 9999. Days are checked against the month and leap
  years. Offsets run from `-23:59` to `+23:59`; `Z` and `-00:00` are offset 0.
- Integers must fit in an `i64`; one that does not is `IntegerOutOfRange`.
- Floats are converted by `std::parse_f64`, which is correctly rounded. A
  float too large to be finite is `FloatOutOfRange`; one too small becomes
  zero.
- `nan`, `+nan` and `-nan` all read as NaN; the sign is not kept.
- A dotted key may add to a table that so far exists only as the parent
  named in a header: after `[a.b.c]` and `[a]`, the line `b.d = 1` is
  accepted, and `b` then counts as defined (a later `[a.b]` is
  `DuplicateTable`). The specification does not settle this case.

## Limits

- **Input size:** at most 67108864 bytes (64 MiB); longer input is
  `TooLarge`.
- **Nesting:** at most 128 levels below the root, counting arrays, inline
  tables, dotted keys and header names alike; deeper is `TooDeep`. The
  parser, `serialize` and `equal` recurse once per level, so their stack use
  is bounded.
- **Memory:** a document holds about 110 bytes per value, plus its keys and
  strings. Input made only of very short values therefore needs many times
  its own size: an array of one million integers written in 2 MB of text
  was measured at about 110 MB once parsed (in 0.2 s, with a release build).
- **Time:** parsing, `serialize` and `equal` are linear in the size of the
  document. Keys are found through a hash index (FNV-1a over the table's id
  and the key). The hash is not keyed, so a document constructed to collide
  can make lookups in a table slow.
- **Nodes:** a document holds at most 67108864 nodes. `parse` cannot reach
  this within its input limit.
- `Document` and `Node` have public fields because Cave has no private
  ones. They are not part of the API: use the functions.

## Example

`examples/tomlget` prints a value from a TOML file, or the whole file in
normal form:

```sh
quarry build --compiler /path/to/cave --manifest examples/tomlget/quarry.manifest
cd examples/tomlget
./quarry-out samples/cargo.toml package.name            # example-crate
./quarry-out samples/cargo.toml bin.1.path              # src\bin\helper.rs
./quarry-out samples/cargo.toml dependencies.tokio      # that table, as TOML
./quarry-out samples/server.toml server.routes.1.methods    # ["POST", "PUT"]
./quarry-out samples/server.toml                        # the file, normalised
./quarry-out samples/broken.toml                        # line 5, column 1: duplicate key
```

## Tests

```sh
cave test tests/slate_test.cave --dep slate=src
```

The tests follow the categories of the
[toml-test](https://github.com/toml-lang/toml-test) suite: valid and invalid
documents for keys, strings, integers, floats, booleans, dates and times,
arrays, inline tables, tables, arrays of tables, comments, control characters
and encoding. They were written from the specification, not copied from that
suite, and the specification's own examples are included as whole documents.
Every invalid case checks the error's kind and line. Every valid document is
also serialized, parsed again and compared. A larger document is parsed cut
off at every byte, and with each byte replaced in turn, to check that damaged
input gives an error and never a trap.

## License

MIT or Apache-2.0, at your option.
