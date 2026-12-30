---
name: localization
sfSymbolName: character.bubble
displayName: Localization
description: "Use before writing or changing SwiftUI, UIKit, or AppKit code that shows text to a person: adding a label, title, button, alert, or message; displaying a number, date, or name; setting a font or text size; or working with a person's region. Also use it when making existing code localizable; adding strings to String Catalogs; or investigating why a string appears untranslated, pluralizes wrongly, formats incorrectly for a region, or is clipped or overlaps other views in some languages. Covers localized string APIs (`Text`, `LocalizedStringResource`, `String(localized:)`, `NSLocalizedString`, custom wrappers), translator comments, bundles in frameworks and Swift packages, plural and device variations, right-to-left languages, fonts and layout for longer translations and tall scripts, and locale-aware formatters. To translate strings, use the `translation` or `translation-coordinator` skill instead."
---
# Localization for Apple Platforms

This skill covers writing code in a way that allows UI strings to be localizable into all languages. For SwiftUI, also read the `swiftui-specialist` skill.

Translating strings is its own task, handled by the `translation` and `translation-coordinator` skills. When you make a change to the project's source code to modify localizable strings, **do not assume that you need to translate them** right now. Do that only when explicitly asked to perform this step.

## Reference Index

Read the following reference files when your task touches their subjects. Do not read all of them up front.

| Reference | Read it when |
|---|---|
| `references/string-variations-and-text-handling.md` | A string contains a count (plural variations, `formatted()`, `StringCatalogWriteTranslation`), changes by device, or uses Markdown / attributed text (`AttributedString(localized:)`, `inflect: true`); or you measure, truncate, or search text that is shown to a person (`count`, `prefix`, `suffix`, `dropFirst`, `dropLast`, `utf16`, `NSRange`, `substring(to:)`, `lineLimit`, `truncationMode`, `lineBreakMode`, `folding(options:)`) |
| `references/text-layout-and-fonts.md` | You size, lay out, investigate clipping, or set the font of a view that displays text, or position views next to it |
| `references/locale-aware-formatting-and-sorting.md` | Displaying or parsing dates, times, durations, numbers, percentages, currencies, measurements, sorting and searching, or reading the current locale |
| `references/right-to-left-languages.md` | Layout, alignment, images, keyboard shortcuts, or strings whose interpolated values may be in another script (file names, URLs, version numbers) |
| `references/nslocalizedstring-and-custom-wrappers.md` | The project uses `NSLocalizedString` or routes localized string lookups through its own function or macro |

## Choosing a Localized String API

| Where you are | What to use |
|---|---|
| SwiftUI views & modifiers | The string literal on its own — it is already a `LocalizedStringKey` or `LocalizedStringResource` |
| A property, model, or anything that hands text to a view later | `LocalizedStringResource` |
| UIKit, AppKit, or logic that needs a `String` | `String(localized:)` |
| A codebase already built on `NSLocalizedString` | `NSLocalizedString` — stay consistent with the project. `String(localized: )` isn't wrong, and can be used for new screens, but consistency should be valued higher. |

Before adding a new string, search for API that surrounding code in the project uses by searching for `String(localized:)`, `Text`, `Button`, `NSLocalizedString`, and others. This will tell you what style the target prefers. Make sure your search covers API that stretches across multiple lines too.

Example where you would use `LocalizedStringResource`:

```swift
struct WorkoutTile {
    let title: LocalizedStringResource
}

let tile = WorkoutTile(title: "Start Workout")
```

`LocalizedStringKey` and `LocalizedStringResource` defer string lookup to display time (or when passed into `String(localized:)`), while `String(localized:)` and `NSLocalizedString` resolve immediately, in whatever locale is current at that moment.

### SwiftUI Views & Modifiers

SwiftUI initializers and modifiers that take a `LocalizedStringKey` — `Text`, `Button`, `.navigationTitle`, and many more — treat a string literal as a localization key. Do not wrap the literal in another localization call.

```swift
// AVOID: Text already treats the literal as a LocalizedStringKey, and
// wrapping resolves the string eagerly, ignoring \.locale overrides
// from the environment
Text(NSLocalizedString("workout_started", comment: ""))
Text(String(localized: "workout_started"))
```

```swift
// PREFER: Pass the string literal directly.
Text("workout_started", comment: "A label indicating that a workout has started")
```

Both opaque keys (`"workout_started"`) and natural-language strings (`"Workout Started"`) work as `LocalizedStringKey` values. Choose whichever convention the project already uses. With opaque keys, the source-language text is set in the String Catalog rather than at the call site.

See *Automatically Managed and Manual Entries* and *Generated Swift Symbols* for more information.

Use `Text(verbatim:)` to opt a literal out of localization — most often a debug label, such as `Text(verbatim: "Session: \(sessionID)")`, where the literal would otherwise become a key. When the argument is already a `String` variable, `Text(value)` calls the `StringProtocol` overload and skips localization on its own, so `verbatim:` is unnecessary.

### UIKit and AppKit Require Localized String Assignment

UIKit and AppKit do not use this type for their displayed strings. A literal assigned to `label.text` or `button.title` is displayed as written without any localization:

```swift
// AVOID: displayed as-is in every language.
label.text = "Workout Started"
```

```swift
// PREFER
label.text = String(localized: "Workout Started", comment: "A label indicating that a workout has started")
```

### Project-Specific String Wrappers and `NSLocalizedString`

A project that routes every lookup through its own function or macro — `appLocalized(_:comment:)`, `LOCSTRING(...)` — can hide the literal from extraction. Xcode extracts a literal only when it resolves to a localizable type at compile time, or when it is passed to a function or macro whose name Xcode has been told to recognize. `NSLocalizedString` is one of those names, and it comes with its own rules for tables and interpolation. Before you add, change, or debug calls to a wrapper or to `NSLocalizedString`, read `references/nslocalizedstring-and-custom-wrappers.md`.

## String Catalogs

String Catalogs sync strings with code after each build. Use `tableName:` on `Text`, or `table:` on `LocalizedStringResource` and `String(localized:)`, to organize strings into specific String Catalogs. The table name and comment must be plain literals with every localization API, or extraction cannot place the string. When you introduce a new table name, add a String Catalog with that name (`Onboarding.xcstrings` for `table: "Onboarding"`) to the same target as the code that uses it.

If you need to add a new language to a project, use the `LocalizationPlanner` tool. It adds the language to the project, adds necessary String Catalogs, and builds all targets for all platforms. This ensures that the entire code base is synced with String Catalogs. It's a heavy operation, so only do this when you add a new language. A regular build is usually enough to sync new strings.

If a project already uses `.strings` or `.stringsdict` files, add new strings to the existing files rather than asking the developer to migrate. When you add a new screen to such a project, suggest using String Catalogs instead of adding new `.strings` and `.stringsdict` files, because they make working with plurals and agentic features easier.

### String Extraction

**Xcode extracts strings into catalogs in the same target as the source file, regardless of the `bundle` passed for lookup.** A source file that belongs to more targets than its catalog, and looks up strings from its own bundle, displays those strings unlocalized in the targets without the catalog.

**Swift literals need compiler extraction.** Extraction of Swift literals depends on the **Use Compiler to Extract Swift Strings** build setting (`SWIFT_EMIT_LOC_STRINGS`). When literals passed to `Text` or `String(localized:)` never reach the catalog, check that setting before looking anywhere else.

**`.strings` and `.stringsdict` files must be inside the source language's `.lproj` folder.** String Catalogs need not be — a `.xcstrings` file is multilingual by definition and does not live in a language-specific `lproj`.

### Reading and Editing String Catalogs

Read and update a String Catalog through its tools, never by reading or writing the `.xcstrings` file. The file is a generated artifact with a shape the tools maintain; editing it by hand invites conflicts with the next build.

| Tool | Parameters | What it gives you |
|---|---|---|
| `LocalizationStatus` | `queryKind`, `filePath?`, `locale?` | Project-level overview of languages, String Catalog locations, translation completeness, and validation issues |
| `StringCatalogRead` | `filePath`, `query?`, `locale?`, `keyLimit?`, `offset?` | The keys matching a query such as `translation.new` or `extraction.stale`, paginated |
| `StringCatalogReadMetadata` | `filePath`, `stringKeys`, `locale?` | One or many keys' source values, comments, code locations, extraction states, generated symbols, and validation issues |
| `StringCatalogTranslationContext` | `filePath`, `stringKey`, `targetLocaleIdentifier` | One key's source value, comment, code locations, and the plural cases the target locale needs. Used in the translation workflow. |
| `StringCatalogWriteStrings` | `filePath`, `strings?`, `remove?` | Adds or removes manual strings, and can change a string's comment, management state, or symbol generation. Never writes translations |
| `StringCatalogWriteTranslation` | `filePath`, `stringKey`, `targetLocaleIdentifier`, plus exactly one of `translation`, `templateTranslation`, `variationTranslation`, `stringSetTranslation` | Writes a translation or a variation for one key |

## Localizing Variables and Custom Types

Xcode extracts keys from literals that resolve into localizable types at build time. It cannot extract a runtime value, so wrapping a variable at the call site does not help — `Text(LocalizedStringKey(statusName))` produces no catalog entry.

When a value comes from a known, fixed set, model the set with a type that exposes `LocalizedStringResource`. The literals then live in the type, where they are extractable.

```swift
enum Category {
    case appetizers, mains, desserts

    var name: LocalizedStringResource {
        switch self {
        case .appetizers: "Appetizers"
        case .mains: "Mains"
        case .desserts: "Desserts"
        }
    }
}

Text(category.name)
```

When a view, model, or view model exposes user-facing text, prefer `LocalizedStringResource` over `String` for the property, because it defers resolution to display time. In an existing codebase that already uses `String` for these properties, follow its convention.

```swift
// AVOID: the string is resolved when the value is created, losing the
// ability to display it in a different locale later.
struct Tip {
    let headline: String
}

let tip = Tip(headline: String(localized: "Tip of the Day"))
```

```swift
// PREFER: LocalizedStringResource resolves at display time.
struct Tip {
    let headline: LocalizedStringResource
}

let tip = Tip(headline: "Tip of the Day")
```

## String Interpolation and Concatenation

```swift
// Extracted as "Welcome, %@"
Text("Welcome, \(userName)")

// Extracted as "%lld of %lld complete"
String(localized: "\(finished) of \(total) complete")
```

`NSLocalizedString` takes a literal key only — interpolating into it fails at extraction and at runtime. To insert runtime values, write format specifiers into the key and pass the loaded localized string with its values to `String.localizedStringWithFormat`.
`String(format:)` is always wrong for user-facing text: it renders 0–9 for all numbering systems, and text inside an RTL string can render out of order. `String(localized:)` with interpolation combines `NSLocalizedString` and `String.localizedStringWithFormat` in a single call, and is the right default for modern Swift code.

Concatenation loses localization entirely. The `+` operator on a string literal produces a `String`, not a `LocalizedStringKey` or `LocalizedStringResource`, so nothing is extracted and nothing is looked up.

```swift
// AVOID: + produces a String. Not localized.
Text("Error: " + statusMessage)
```

```swift
// PREFER
Text("Error: \(statusMessage)")
```

Never assemble a sentence from separately localized fragments. Word order varies between languages, and a translator handed three fragments cannot reorder them.

```swift
// AVOID: breaks in every language that orders these differently,
// and Text + Text is deprecated.
Text(String(localized: "Created by")) + Text(" ") + Text(authorName)
```

```swift
// PREFER: one string, which a translator can restructure freely.
Text("Created by \(authorName)")
```

Keep the ternary operator outside of localization APIs. Make each branch a complete localized string, and choose between them:

```swift
// AVOID: the ternary is inside the localization call.
let title = String(localized: isFollowing ? "Following" : "Follow")
let label = LocalizedStringResource(isFollowing ? "Following" : "Follow")
```

```swift
// PREFER: each branch is a complete localized string.
let title = isFollowing
    ? String(localized: "Following")
    : String(localized: "Follow")
let label: LocalizedStringResource = isFollowing ? "Following" : "Follow"

// PREFER (SwiftUI)
Button(isFollowing
       ? LocalizedStringResource("Following")
       : LocalizedStringResource("Follow")) {
    toggleFollow()
}
```

When a localized string interpolates a value that needs formatting — a percentage, an amount of money, a measurement, a date — interpolate it with a format style instead of typing the symbol into the literal. A translator can move a symbol, but can't match the reader's numbering system or a region that differs from their language. `references/locale-aware-formatting-and-sorting.md` covers each format style.

## Bundles

Apps, app extensions, and XPC services are their own main bundle, so the `bundle` parameter can be omitted. Frameworks and Swift packages are not: without an explicit bundle, the lookup goes to `Bundle.main` and the string appears untranslated at runtime.

```swift
// AVOID: inside a framework or package, this searches the app's bundle.
Text("Saved to Favorites", comment: "Message that a recipe was saved to Favorites")
```

```swift
// PREFER: #bundle resolves to the current target's bundle.
Text("Saved to Favorites", bundle: #bundle, comment: "Message that a recipe was saved to Favorites")
```

Xcode extracts strings into catalogs belonging to the target whose code contains them, but at runtime the lookup defaults to `Bundle.main` regardless. That gap is exactly what the `bundle` parameter closes.

Two target types have no bundle of their own: static libraries and command-line tools. Strings for those targets live in a bundle that something else installs, and the lookup has to name it: `Bundle(for:)` with a class from that bundle, `Bundle(identifier:)`, or a bundle at a known URL. `#bundle` will produce the wrong result.

Naming the bundle is not enough for a command-line tool. Foundation loads every bundle's strings in the main bundle's language, and a pure-binary target without an Info.plist declares no languages, so its strings appear untranslated at runtime. Add an Info.plist to the tool target that sets `CFBundleAllowMixedLocalizations` to `YES`, and turn on **Create Info.plist Section in Binary** (`CREATE_INFOPLIST_SECTION_IN_BINARY`) so the plist is embedded in the executable.

## Casing

Bake the casing you want into the string rather than transforming it at runtime with `.textCase(_:)`, `.localizedUppercase`, or `.localizedCapitalized`. A runtime transform forces one casing decision onto every translation, and some languages capitalize differently or not at all.

```swift
// AVOID
Text("Section Header").textCase(.uppercase)

// PREFER
Text("SECTION HEADER")
```

If a transform is genuinely unavoidable, use `.localizedUppercase` or `.localizedCapitalized` rather than `uppercased()` or `capitalized`. The localized forms honor the reader's locale, which matters for Turkish dotted and dotless I and for German ß, among others.

## Comments for Translators

A translator sees the string and your comment. They usually do not see the surrounding code, the screen, or your variable names. Describe what the element is and what it does, especially when the source text is ambiguous.

```swift
// AVOID: It's ambiguous if "Edit" is a noun or a verb
Text("Edit")
```

```swift
// PREFER
Text("Edit", comment: "Section header above a proposed edit for a note.")
```

Describe placeholders by position, not by Swift name — the translator sees `%1$@` and `%2$lld`, never `finished` and `total`.

```swift
// PREFER
Text("Completed \(finished) of \(total)", comment: "Progress label. The first variable is the number of finished items; the second is the total.")
```

## Automatically and Manually Managed Strings

**Automatically managed strings** are those Xcode extracts from code. Each build scans the source code, adds keys it finds, and marks keys it no longer finds as **stale**, or removes them outright when they have no translations and no source value entered in the catalog. Do not add or remove these by hand: change the code, build, and the catalog follows. If a string becomes stale because it was moved to another catalog, move the translation as well.

**Manually managed strings** are those not automatically extracted by Xcode. You add, remove, or edit with `StringCatalogWriteStrings`. Xcode records usage information when it finds code that uses them, but they will not get marked as stale or removed automatically when code changes. They can be loaded either via their key, or by referencing a Swift symbol in code that Xcode generates.

Prefer to use automatically managed strings, unless a) the code you're working with prefers manually managed strings, or b) the key is not reachable from Swift source code in this target: a string looked up dynamically by key, or one whose call site lives somewhere Xcode's extraction does not reach.

### Generated Swift Symbols

Xcode generates Swift symbols for manually managed strings in an extension on `LocalizedStringResource`.
- An entry in the default `Localizable.xcstrings` is a static member of `LocalizedStringResource` itself.
- An entry in any other catalog is nested in the catalog's namespace: `My Cool Table.xcstrings` becomes `LocalizedStringResource.MyCoolTable`.

```swift
// Localizable.xcstrings
Text(.startWorkout)

// Navigation.xcstrings
Text(.Navigation.explore)
```

An entry without format specifiers becomes a static property of type `LocalizedStringResource`. An entry with them becomes a function, and naming a specifier in the catalog value — `%1$(friendsPosts)lld` — names the parameter:

```swift
// Key: "subtitle" Value: "%1$(friendsPosts)lld from friends, %2$(curatedPosts)lld curated" File: Discover.xcstrings
Text(.Discover.subtitle(friendsPosts: 3, curatedPosts: 12))
```

Named format specifiers must keep one name throughout all translations. When changing their positions within a string, use positionals but keep the naming the same: `"%1$(friendsPosts)lld from friends, %2$(curatedPosts)lld curated"` -> `"%2$(curatedPosts)lld curated, %1$(friendsPosts)lld from friends"`

Outside SwiftUI, pass the symbol to the initializer you would otherwise hand a literal:

```swift
label.attributedText = NSAttributedString(
    AttributedString(localized: .Discover.headline))
```

Keys for Swift symbols should describe their purpose instead of their English value: `headline` indicates how the string is used, not the title of the headline. A purpose-based key stays accurate when the source text changes, so the symbol doesn't have to be renamed. It also gives two uses that share an English value separate keys, so each can be translated to fit its context.

A generated symbol also resolves its own table and bundle. Inside a framework or Swift package, that removes the failure described in *Bundles* — there is no `bundle:` argument to forget.

When a target already uses generated symbols, follow that pattern for new strings: add the entry to the catalog, then reference its symbol in the code you write. `StringCatalogWriteStrings` gives you the symbol name when adding/modifying a string — `StringCatalogReadMetadata` reads it. Don't derive the symbol name yourself.

#### Validation Issues with Generated Symbols

Swift symbols generated for manual strings have to be unique. Two similar keys can have collisions in their Swift symbol name, for example when their only difference is the casing. `StringCatalogReadMetadata` reports existing validation issues.

If renaming is not an option, you can disable Xcode generating symbols for a manual string by passing `generateSymbol: false` for its key to `StringCatalogWriteStrings`. This can be desirable for manual strings whose keys are constructed in code, and that are never accessed by a Swift symbol. Prefer this over disabling symbol generation for the entire target via the build setting `STRING_CATALOG_GENERATE_SYMBOLS`.
