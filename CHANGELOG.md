# Changelog

## Version 0.4.2

- Update UTR #25 data to revision 17.

## Version 0.4.1

- Update to Unicode 18.0.
- The Glyph_Part math class is now represented as `"glyph-part"` instead of `"glyphpart"`.

## Version 0.4.0

- Properly isolate text in `codepoint` show rule.
- Provide informative aliases from NamesList.txt under `codepoint(..).info.aliases`.
- Math classes now use their [Typst names](https://typst.app/docs/reference/math/class/#parameters-class).
- Use a Wasm plugin.

## Version 0.3.2

- Fix a bug where some information would not be retrieved properly.

## Version 0.3.1

- Improve `codepoint` show rule.
- Fix a panic occurring when using a codepoint that does not belong to a block.
- Update to Unicode 17.0.0.

## Version 0.3.0

- Add `math-class` attribute to codepoints.
    - Some codepoints have their math class overridden by Typst. This is the Unicode math class, not the one used by Typst.
- The `id` of codepoints now returns a string without the `"U+"` prefix.

## Version 0.2.0

- Codepoints now have an `id` attribute which is its corresponding "U+xxxx" string.
- The `block` attribute of a codepoint now contains a `name`, a `start`, and a `size`.
- Fix an issue that made some codepoints cause a panic.
- Include data from NameAlias.txt.

## Version 0.1.0

- Add the `codepoint` function.
