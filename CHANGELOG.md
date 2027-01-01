# Changelog

## v1.1.1
### Improvements
- Optimize concatenation.

## v1.1.0
- Fix `to_case` insude `place` macro.
- Add `Ada_Case`.

## v1.0.0
- Proper error handling
- More robust input for macros
- Proper arguments to `to_case` macro

## v0.2.0
- add special case for macro ignore, so that it can ignore following
  macro without the parenthesies (e.g `__ignore__ __tail__(lol)` would expand
  to `lol`)
- Add case conversion
