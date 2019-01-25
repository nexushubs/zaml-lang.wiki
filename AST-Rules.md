## Node Types

| type        | name     | source                  | display name  | description                                                    |
| ----------- | -------- | ----------------------- | ------------- | -------------------------------------------------------------- |
| `root`      | `N/A`    | `N/A`                   | `<root>`      | Root node                                                      |
| `tag`       | `BLOCK`  | `{BLOCK}`<br>`{/BLOCK}` | `{BLOCK}`     | Block container wrapping one or more `<paragraph>` / `{BLOCK}` |
| `paragraph` | `N/A`    | ending with `\n\n`      | `<paragraph>` | Mapping the original paragraph                                 |
| `tag`       | `INLINE` | `{INLINE}{/INLINE}`     | `{INLINE}`    | Block container inside a `<paragraph>`                         |
| `entity`    | `<NAME>` | `[...]{<NAME>}`         | `[<NAME>]`    | Entity                                                         |
| `text`      | `N/A`    | any text                | `(text)`      | Plain text                                                     |

## Rules

| Name          | metadata | attributes | labels | child                              |
| ------------- | -------- | ---------- | ------ | ---------------------------------- |
| `<root>`      | ✓        | ˟          | ˟      | `{BLOCK}`, `<paragraph>`           |
| `<paragraph>` | ˟        | ˟          | ˟      | `{INLINE}`, `[<ENTITY>]`, `(text)` |
| `{BLOCK}`     | ✓        | ✓          | ✓      | `{BLOCK}`, `<paragraph>`           |
| `{INLINE}`    | ˟        | ✓          | ✓      | `{INLINE}`, `[<ENTITY>]`, `(text)` |
| `{ENTITY}`    | ˟        | ✓          | ✓      | only one `(text)`                  |
| `{ENTITY}`    | ˟        | ˟          | ˟      | none                               |
