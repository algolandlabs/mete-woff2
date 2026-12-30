# Fonts in a build {#howto-build}

Level: intermediate. Read first: [fonts for a page](#howto-page).

Packing is slow on purpose: 0.2 to 1 second for a slice of an ordinary font. It
is work for a build, done once.

## On several cores {#howto-build.cores}

Slices do not depend on each other:

```mete
const std := @import("std")
const task := std.task
const woff2 := @import("woff2")

fn main() -> ! {
	let f := std.font.regular()
	let sets := [..][[..]['a' as i64, 'b' as i64], [..]['1' as i64, '2' as i64]]
	let mut tasks: [..]task.Handle[i64]
	for chars in sets {
		let one := f.clone()
		let mine := chars.clone()
		tasks.append(task.spawn(fn() -> i64 {
			let small := woff2.cut(one, mine) else []
			len(woff2.encode(small))
		}))
	}
	let mut made := 0
	while len(tasks) > 0 {
		let one := tasks.pop()
		made += if (one.join() else 0) > 0 { 1 } else { 0 }
	}
	print(made)    // 2
}
```

Each needs memory for a few copies of the font and for the search of Brotli.
With many fonts, start no more tasks at once than there are cores.

## Not again {#howto-build.keep}

The same font gives the same file, byte for byte. Put a hash of the font's
bytes into the names (`nunito-latin.3f9a1c.woff2`): a build that finds the file
there has nothing to do, and a server may let browsers keep it for a year.
When you take a new version of this package, make them anew.

## In a release build {#howto-build.release}

`mete build --release`: a debug build packs much slower. In tests, cut
a few characters instead of packing a whole font.
