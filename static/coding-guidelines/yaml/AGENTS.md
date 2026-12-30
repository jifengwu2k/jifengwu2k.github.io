# YAML Coding Guidelines

## Guiding Philosophy

- **Static structured data**: Use YAML exclusively for static structured data. Keep template expressions, runtime interpolation, file includes, embedded scripts, and control-flow logic out of YAML files.
- **A cross between Markdown and JSON, plus `#` comments**, readable at a glance by humans and coding agents:
  - **From Markdown**: 2-space outline indentation, `- ` bullet lists, and unquoted plain strings.
  - **From JSON**: the JSON data model (mappings with string keys, sequences, strings, numbers, `true`/`false`, `null`) and JSON double-quoted string escaping.
  - **Beyond both**: `#` comments, a helpful addition that neither Markdown nor JSON supports.

## Document Structure

- **Single root value**: Put one top-level mapping or sequence in each file, beginning directly with `#` comments or the first entry.
- **Self-contained trees**: Write repeated fields and subtrees out in full. Omit YAML directives, document-boundary markers, anchors, aliases, merge keys, and tags.

## Layout and Collections

- **Indentation**: Indent by 2 spaces per level.
- **Mappings**: Use plain unquoted identifier strings as keys (`service_name`, `timeout_ms`), with one `key: value` entry per line in block style.
- **Sequences**: Write sequences in block style. Under a mapping key, indent `- ` by 2 spaces relative to its parent key, and start nested mapping entries on the same line as `- `:
  ```yaml
  toolchains:
    - name: clang
      version: "18.1"
      flags:
        - -Wall
        - -Wextra
    - name: rustc
      version: "1.83"
  ```
- **Non-empty collections**: Every mapping and sequence contains at least one entry. Represent an absent or empty collection with `null` or by omitting the key.

## Strings and Quoting

- **Single-line scalars**: Keep every string on a single line. Encode embedded line breaks and control characters as escape sequences inside double quotes (`"line 1\nline 2"`), or store multi-line text in separate files.
- **Quote when necessary and only when necessary**:
  - Leave unambiguous plain strings unquoted (`service_name: billing-worker`, `url: https://api.example/v1`).
  - Quote strings whenever an unquoted value would parse as another type (in YAML 1.1 or YAML 1.2) or collide with YAML syntax:
    - **Type-disambiguated strings**: boolean words (`"true"`, `"false"`, `"yes"`, `"no"`, `"NO"`, `"on"`, `"off"`, `"y"`, `"n"`), null words (`"null"`, `"~"`), numeric or version strings (`"18.1"`, `"3.10"`, `"200"`, `"0755"`), colon-separated numbers (`"1:30"`), ISO dates and timestamps (`"2026-12-29"`), and the empty string (`""`).
    - **Syntax-disambiguated strings**: values containing `: ` or ` #`, leading or trailing whitespace, control characters, leading indicator characters (`,`, `[`, `]`, `{`, `}`, `#`, `&`, `*`, `!`, `|`, `>`, `'`, `"`, `%`, `@`, `` ` ``), or leading `-`, `?`, `:` followed by whitespace.
- **JSON string syntax**: Quote strings with double quotes (`"..."`) using standard JSON escape sequences (`\"`, `\\`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX`).

## Primitives: Booleans, Null, and Numbers

- **Booleans**: Lowercase `true` and `false`.
- **Null**: Lowercase `null`.
- **Numbers**: Standard base-10 numbers in the intersection of JSON and strict YAML (`-?(0|[1-9][0-9]*)(\.[0-9]+)?([eE][+-]?[0-9]+)?`), such as `0`, `42`, `-17`, `0.25`, `-3.14`, and `1.25e-4`.

## Complete Example

```yaml
# Worker pool configuration
service_name: billing-worker
version: "3.10"
enabled: true
sample_rate: 0.25
fallback_endpoint: null

limits:
  max_retries: 3
  request_quota: 1000000
  timeout_ms: 2500

upstreams:
  - name: primary
    url: https://api.example/v1
    methods:
      - GET
      - POST
    headers: null
  - name: audit
    url: https://audit.example/v1
    methods:
      - POST
    headers:
      x_country: "NO"
      x_notice: "warning: sampled traffic"
```
