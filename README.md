# xl-mime

Media types from file names, extensions and contents for [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-mime/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-mime/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-mime
xl pkg install
```

## Usage

```xlang
from "std" import println
from "github.com/hasirciogluhq/xl-mime" import contentType, mimeType

@entry fn main() -> i32 {
    println("{}", mimeType("holiday/IMG_1.JPG").unwrap())       // image/jpeg
    println("{}", &contentType("index.html"))                   // text/html; charset=utf-8
    println("{}", &contentType("data.unknown"))                 // application/octet-stream
    return 0
}
```

| Function | |
|---|---|
| `mimeType(path)` | `Option<str>`, the type of a path, a name or an extension |
| `contentType(path)` | a value for a `Content-Type` header |
| `extensionOf(mime)` | `Option<str>`, the usual extension without a dot |
| `extensionsOf(mime)` | every extension of a type |
| `isCompressible(mime)` | whether gzip and the like make a body of this type smaller |
| `matchesMime(pattern, mime)` | whether a type fits a pattern such as `image/*` |
| `sniff(bytes)` | `Option<str>`, the type of a picture, sound, video, font or archive by its first 262 bytes |
| `parseMime(text)` | `Option<Mime>`, a type with its parameters |

```xlang
local mime = parseMime("Text/HTML; Charset=\"utf-8\"").unwrap()
mime.essence()              // text/html
mime.get("charset")         // Some("utf-8")
mime.toText()               // text/html; charset=utf-8
```

### Good to know

- The table has more than 1200 extensions. When several types claim one, a registered type wins, and the usual one among those.
- A name says nothing about what is in a file. Use `sniff` for files that come from users.
- `sniff` sees a `.docx` or `.jar` as the zip archive it is, and finds nothing in text.
- `.ts` is an MPEG transport stream (`video/mp2t`), as in every registry, and not TypeScript.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

`table.xl` is written by `scripts/table.py` from [mime-db](https://github.com/jshttp/mime-db):

```bash
curl -LO https://raw.githubusercontent.com/jshttp/mime-db/v1.54.0/db.json
scripts/table.py db.json 1.54.0 > table.xl
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0. The table comes from mime-db, which is under the MIT license ([LICENSE-mime-db](LICENSE-mime-db)).
