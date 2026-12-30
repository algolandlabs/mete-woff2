# mete-woff2

Web fonts (WOFF2) for any [Mete](https://github.com/algolandlabs/mete) program,
written and read in Mete; and a font cut by script, so that a page loads only the
letters it shows. It uses std and
[mete-brotli](https://github.com/algolandlabs/mete-brotli).

```sh
mete add algolandlabs:mete-woff2
```

```mete
const std := @import("std")
const woff2 := @import("woff2")

let whole := woff2.encode(bytes)                      // a TTF or OTF as WOFF2

let f := try std.font.parse(bytes)
for s in woff2.slices(f) {                            // latin, cyrillic, ...
	let file := woff2.encode(try woff2.cut(f, s.chars))
	// @font-face { src: url(...); unicode-range: {woff2.ranges(s.chars)} }
}

let font := try woff2.decode(whole, 50000000)         // and back, at most 50 MB
```

A font that is cut keeps its kerning, ligatures, marks, and the axes of a variable
font. No character is lost: what is in no script is the slice `rest`.

| Font | File | Whole WOFF2 | latin | cyrillic |
|---|---|---|---|---|
| Nunito | 126 KB | 42 KB | 19 KB | 13 KB |
| DM Sans (variable) | 239 KB | 89 KB | 75 KB | - |
| Noto Sans | 622 KB | 226 KB | 43 KB | 27 KB |

Packing takes 0.1 to 1 second for a slice: it is work for a build. More, beside
fontTools: [limits, sizes, speed](docs/woff2/limits.md).

## Documentation

[docs/](docs/README.md): [the guide](docs/guide.md), pages by task
([a web page](docs/howto/page.md), [chosen characters](docs/howto/characters.md),
[in a build](docs/howto/build.md), [fonts from strangers](docs/howto/untrusted.md)),
the reference, and [how it works](docs/internals/overview.md) inside. To change
the package, begin with [testing](docs/internals/testing.md).

## Licence

[Apache License 2.0](LICENSE) with the LLVM Exceptions, as Mete itself.
