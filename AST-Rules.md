## Node Types

| type        | name     | source                  | display name  | description                    |
| ----------- | -------- | ----------------------- | ------------- | ------------------------------ |
| `root`      | `N/A`    | `N/A`                   | `<root>`      | Root node                      |
| `tag`       | `BLOCK`  | `{BLOCK}`<br>`{/BLOCK}` | `{BLOCK}`     | Multi paragraph container      |
| `paragraph` | `N/A`    | `N/A`                   | `<paragraph>` | Mapping the original paragraph |
| `tag`       | `INLINE` | `{INLINE}{/INLINE}`     | `{INLINE}`    | Inline container               |
| `entity`    | `<NAME>` | `[...]{<NAME>}`         | `[<NAME>]`    | Entity                         |
| `text`      | `N/A`    | any text                | `(text)`      | Plain text                     |

## Rules

| name          | metadata | attributes | labels | source ending | child                              |
| ------------- | -------- | ---------- | ------ | ------------- | ---------------------------------- |
| `<root>`      | ✓        | ✕          | ✕      | `N/A`         | `{BLOCK}`, `<paragraph>`           |
| `<paragraph>` | ✕        | ✕          | ✕      | `\n\n`        | `{INLINE}`, `[<ENTITY>]`, `(text)` |
| `{BLOCK}`     | ✓        | ✓          | ✓      | `\n\n`        | `{BLOCK}`, `<paragraph>`           |
| `{INLINE}`    | ✕        | ✓          | ✓      | `N/A`         | `{INLINE}`, `[<ENTITY>]`, `(text)` |
| `{ENTITY}`    | ✕        | ✓          | ✓      | `N/A`         | only one `(text)`                  |
| `{ENTITY}`    | ✕        | ✕          | ✕      | `N/A`         | none                               |
