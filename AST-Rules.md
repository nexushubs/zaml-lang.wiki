## Node Types

| node type   | name     | source                         | display name  | description                    |
| ----------- | -------- | ------------------------------ | ------------- | ------------------------------ |
| `root`      | `N/A`    | `N/A`                          | `<root>`      | Root node                      |
| `tag`       | `BLOCK`  | `{BLOCK}`<br>...<br>`{/BLOCK}` | `{BLOCK}`     | Multi paragraph container      |
| `paragraph` | `N/A`    | `N/A`                          | `<paragraph>` | Mapping the original paragraph |
| `tag`       | `INLINE` | `{INLINE}...{/INLINE}`         | `{INLINE}`    | Inline container               |
| `entity`    | `<NAME>` | `[...]{<NAME>}`                | `[<NAME>]`    | Entity                         |
| `text`      | `N/A`    | any text                       | `(text)`      | Plain text                     |
| `fragment`  | `N/A`    | `N/A`                          | `<fragment>`  | Temporary container            |

## Rules

| node          | meta | attr | label | source ending | child                              |
| ------------- | ---- | ---- | ----- | ------------- | ---------------------------------- |
| `<root>`      | ✓    | ✕    | ✕     | `N/A`         | `{BLOCK}`, `<paragraph>`           |
| `<paragraph>` | ✕    | ✕    | ✕     | `\n\n`        | `{INLINE}`, `[<ENTITY>]`, `(text)` |
| `{BLOCK}`     | ✓    | ✓    | ✓     | `\n\n`        | `{BLOCK}`, `<paragraph>`           |
| `{INLINE}`    | ✕    | ✓    | ✓     | `N/A`         | `{INLINE}`, `[<ENTITY>]`, `(text)` |
| `{ENTITY}`    | ✕    | ✓    | ✓     | `N/A`         | only one `(text)`                  |
| `(text)`      | ✕    | ✕    | ✕     | `N/A`         | none                               |
| `<fragment>`  | ✕    | ✕    | ✕     | `N/A`         | any                                |

_Short Names_

- meta: metadata
- attr: attributes
- label: labels
