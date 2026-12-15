# Changelog

## 0.1.0

First version.

- `parse`: a strict TOML v1.0.0 parser. Comments; bare, quoted and dotted
  keys; the four string forms with all escapes; decimal, hex, octal and
  binary integers with `i64` range checking; floats, `inf` and `nan`;
  booleans; offset date-times, local date-times, local dates and local times
  with range validation; arrays; inline tables; tables and arrays of tables
  with the definition-conflict rules.
- Typed errors: `ParseError` with an `ErrorKind`, line, column and byte
  offset, and `append_error` for a one-line description.
- Documents as an arena of nodes named by `i32` ids: `kind`, `get`,
  `get_path`, `get_path_from`, `array_len`, `array_at`, `table_len`,
  `table_key_at`, `table_value_at`.
- Typed reads: `as_i64`, `as_f64`, `as_bool`, `as_date_time`, `string_copy`,
  `string_eq`, `string_len`, and reads by dotted path with a default:
  `i64_or`, `f64_or`, `bool_or`, `string_or`.
- Building: `new_document`, `set_string`, `set_i64`, `set_f64`, `set_bool`,
  `set_date_time`, `add_table`, `add_array`, `push_string`, `push_i64`,
  `push_f64`, `push_bool`, `push_date_time`, `push_table`, `push_array`.
- Writing: `serialize`, `serialize_table`, `serialize_value`, and `equal` to
  compare documents.
- Limits: `max_depth` (128 levels), `max_input_len` (64 MiB), `max_nodes`.
- Example: `tomlget`, which prints a value from a TOML file or the file in
  normal form.
