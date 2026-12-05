## [Unreleased]

## [0.3.0] - 2026-12-05

- Support commonmarker 3.0 ([#32](https://github.com/unasuke/middleman-commonmarker/pull/32)). This follows commonmarker 3.0's new defaults, which changes the rendered HTML:
  - Fenced code blocks are no longer syntax highlighted unless `plugins` is set. Set `plugins: {syntax_highlighter: {}}` to get the previous `base16-ocean.dark` highlighting back.
  - Backslash-escaped characters are no longer wrapped in `<span data-escaped-char>`. Set `escaped_char_spans: true` (newly accepted in `set :markdown` and `activate :commonmarker, options:`) to get the previous output back.
  - Invalid `plugins` values raise `TypeError` (instead of `NoMethodError` for a non-Hash), and `plugins: {syntax_highlighter: {}}` now enables the default theme instead of raising.

## [0.2.0] - 2026-10-25

- Add `plugins` option to pass commonmarker plugins (e.g. syntax highlighter theme) ([#18](https://github.com/unasuke/middleman-commonmarker/pull/18))

## [0.1.0] - 2026-05-27

- Initial release
