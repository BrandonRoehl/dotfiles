# NSLocalizedString and Custom Wrappers

## Project-Specific String Wrappers

A project that routes string lookups through its own function — `appLocalized(_:comment:)`, `LOCSTRING(...)` — can hide the literal from extraction. A wrapper becomes extractable in one of two ways: the argument is a localization-extractable type (i.e. `String.LocalizationValue`, `LocalizedStringKey`), or the macro name is registered in the build settings.

```swift
// AVOID: the parameter is a String, so nothing is extracted. Lookup still
// succeeds for keys that are already in the catalog
func appLocalized(_ key: String, comment: String) -> String
```

```swift
// PREFER: typing the parameter as
// `String.LocalizationValue` makes the literal at the call site resolve to a
// localizable type, so the compiler extracts it and interpolation survives
// as a format specifier.
func appLocalized(_ key: String.LocalizationValue) -> String {
    String(localized: key, bundle: #bundle)
}
```

A wrapper like this cannot take a table, so its strings always land in `Localizable`.

**Call-site comments can not be extracted through this wrapper.** Use the macro-based approach outlined below or write the comments yourself using the `StringCatalogWriteStrings` tool.

## Registering a Wrapper as a Macro

A project committed to an `NSLocalizedString`-style wrapper adds the wrapper's base name to the **Localized String Macro Names** build setting (`LOCALIZED_STRING_MACRO_NAMES`). It is a list, and `NSLocalizedString` and `CFCopyLocalizedString` are present by default. The setting is not limited to C or Objective-C macros: Swift functions are recognized the same way. A registered wrapper has one constraint — the table has to be an argument used at the call site. A table baked into the wrapper's body is invisible to extraction, and those strings land in `Localizable` instead of the table they are looked up from.

A registered base name brings the whole `NSLocalizedString` variant family with it. Their function declarations have to follow exactly the pattern Foundation uses. In Swift each variant can be written two ways — the suffixed name with positional arguments, or the base name with labeled ones. The examples below assume the registered base name is `LOCSTRING`:

| Variant | Arguments | Suffixed, all positional | Base name, all labeled |
|---|---|---|---|
| `LOCSTRING` | key, comment — no table, so `Localizable` | `LOCSTRING(key, comment)` | `LOCSTRING(key, comment:)` |
| `LOCSTRINGFromTable` | key, table, comment | `LOCSTRINGFromTable(key, table, comment)` | `LOCSTRING(key, tableName:, comment:)` |
| `LOCSTRINGFromTableInBundle` | key, table, bundle, comment | `LOCSTRINGFromTableInBundle(key, table, bundle, comment)` | `LOCSTRING(key, tableName:, bundle:, comment:)` |
| `LOCSTRINGWithDefaultValue` | key, table, bundle, value, comment | `LOCSTRINGWithDefaultValue(key, table, bundle, value, comment)` | `LOCSTRING(key, tableName:, bundle:, value:, comment:)` |

**Pick a spelling and stay in it.** The two spellings are not interchangeable argument by argument, and a call that mixes them is recognized as nothing at all:

```swift
// AVOID: Nothing is extracted from any of these.
// Suffixed name, but the comment is labeled. Suffixed function names take only
// positional arguments:
LOCSTRINGFromTable("Explore", "Navigation", comment: "…")

// Suffixed function name with labeled arguments. Labels go with the base name:
LOCSTRINGFromTable("Explore", tableName: "Navigation", comment: "…")

// Base function name, but the table is positional. The base name takes labels:
LOCSTRING("Explore", "Navigation", "…")
```

The names are matched literally too, so an invented suffix such as `LOCSTRINGForTable` is not recognized at all. Note that the label is `tableName:` even though `String(localized:)` spells it `table:`, and that every call needs a comment argument — without one, nothing is extracted. This route gives up interpolation in the key: it must be a plain literal. The table name and comment must be plain literals with every localization API, including `String(localized:)`, or extraction cannot place the string.

Registered macro names do not depend on the **Use Compiler to Extract Swift Strings** build setting (`SWIFT_EMIT_LOC_STRINGS`).

## Interpolation with NSLocalizedString and Registered Macros

**Important caveat:** when using a macro (i.e. `NSLocalizedString`) with a `String` key, an interpolated key is not extracted at all, because only the compiler can resolve the type information required for interpolation. The build succeeds without a warning, and the string never reaches the catalog.

To work around this when using macro-based extraction or `NSLocalizedString` you **have to** write the format specifier into a literal key and use `String.localizedStringWithFormat` to transport runtime values.

```swift
// AVOID: the key is interpolated, so nothing is extracted.
NSLocalizedString("\(places) places visited", comment: "How many places the user already went to.")

// PREFER: String.localizedStringWithFormat for strings with variables
let format = NSLocalizedString("%lld places visited", comment: "How many places the user already went to.")
let formattedString = String.localizedStringWithFormat(format, places)
```

**Note that `String(format:)` is always incorrect when working with localized strings**. `String(format:)` formats numbers without the reader's locale (Latin digits instead of the reader's numbering system), and it doesn't isolate interpolated arguments, so LTR text inside an RTL string can render out of order. **Always prefer `String.localizedStringWithFormat(format, ...)`**
