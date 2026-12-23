# sharing-links

The Rust parser for [sharing.sh](https://sharing.sh/) links. It turns a public post, video, paper, GitHub or Hugging Face URL into its short share path, and a share path back into the original URL. It makes no network requests.

```toml
[dependencies]
sharing-links = { git = "https://github.com/notes-supply/sharing-links" }
```

```rust
use sharing_links::Link;

let link = Link::parse("github.com/o/r/blob/main/a.rs#L2").unwrap();
assert_eq!(link.share_path, "/gh/o/r/b/main/a.rs?L2");
```

- `link.can_select_lines()` says whether to show a line selector, and `link.lines` holds the selected range.
- When `link.post.can_translate()` is true, offer up to `MAX_LANGUAGES` targets from `Language::all()`.
- Sharing links for raw GitHub files open the rendered page. Hugging Face raw files and downloads keep their original destination.
- Reddit and SoundCloud app links need one request to find the original. `Short::parse` recognizes them and leaves that request to you.

This code comes from [Sharing is Caring](https://github.com/notes-supply/sharing-is-caring), which is moving to a parser written in Blood. Link types added there later may be missing here.

[MIT license](LICENSE)
