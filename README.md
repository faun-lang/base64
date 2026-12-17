# base64

Base64 for [Faun](https://github.com/faun-lang/faun), as RFC 4648
writes it: bytes to text and back, in the standard or URL-safe alphabet.

```ruby
import base64 {encode, decode, encode_url, decode_url}

expect encode("foobar".to_utf8()) == "Zm9vYmFy"
expect decode("Zm9vYmE=") == Ok("fooba".to_utf8())
expect encode_url([251, 255]) == "-_8"
expect decode("Zm9v!") == Err(Malformed)
```

`encode` writes the standard alphabet, padded; `encode_url` writes the
URL-safe one, unpadded, as JSON Web Tokens do. Both decoders take a text with
its padding or without it, and refuse anything else encoding would not have
written, a newline included.

## How to add to your project

Each [release](https://github.com/faun-lang/base64/releases)'s notes give
the line to add to your package's `uses`. The
[documentation](https://faun-lang.github.io/base64/) shows each function
with its examples and source.

A program that decodes a line of standard input, and says when it isn't
Base64 ([`examples/decode.fn`](examples/decode.fn)):

```ruby
import std.host {Host}
import base64 {decode}

main! : Host => []
main!(host) -> (
  input = host.stdin().read_to_str!()
  input is Ok(text) else return host.exit!(1)
  decode(text.trim()) is (
    Ok(bytes) then (
      _ = host.stdout().write_all!(bytes)
      host.exit!(0)
    )
    Err(Malformed) then (
      _ = host.stderr().write_all!("not Base64\n".to_utf8())
      host.exit!(1)
    )
  )
)
```

[`examples/encode.fn`](examples/encode.fn) encodes standard input. CI runs
both.

## Releasing

Push a version tag. The release workflow tests the library, bundles it,
publishes the bundle on the tag's release, and publishes the documentation
that `faun docs` writes to GitHub Pages.

Versions follow semver as Faun reads it for 0.x: a breaking change bumps
the minor version, anything else (a new function, a fix, a documentation
change) the patch version. Agents tag patch releases themselves when a merge
changes what users see; the minor version and 1.0 are the owner's decision.
