# String Variations and Text Handling
## Plural Variations

A string that contains a countable noun needs different forms for various counts, and how many forms depends on the language. You cannot predict them, and you should not try — the String Catalog knows which cases a language requires.

The rule that matters at the call site: **the number must be interpolated into the string.** A plural variation selects a form by looking at a numeric argument. If there is no numeric argument, there is no axis to vary on.

```swift
// AVOID: the count is baked into the literal. Nothing to vary on, and
// the digits will not adapt to a reader whose numbering system is not
// 0–9 either.
Text("5 items")
```

```swift
// PREFER: the count is an argument, extracted as "%lld items".
// The catalog can vary this string by plural.
Text("\(itemCount) items")
```

Variations in a String Catalog do not express variations between singular and plural, but rather pluralization categories. When the string doesn't contain an interpolated number and should be different for singular vs. plural, the switch has to be applied in code:

```swift
// AVOID: Don't use String Catalog variation for strings that don't show a number to the reader:
Button("Delete items")
// String Catalog variation:
// "Delete %lld item".one = "Delete item"
// "Delete %lld item".other = "Delete items"
```

```swift
// AVOID: don't split singular / plural variations into two fragments
let item: LocalizedStringResource = itemCount == 1 ? " item" : " items"
Button("Delete \(item)") {}
```

```swift
// PREFER: Separate strings containing the entire sentences for singular and plural
let deleteSingleItem = LocalizedStringResource("Delete item", comment: "Title of button to delete just one item")
let deleteMultipleItems = LocalizedStringResource("Delete items", comment: "Title of button to delete more than one item")
Button(itemCount == 1 ? deleteSingleItem : deleteMultipleItems) {}
```

### Editing Variations in a String Catalog

Write variations with `StringCatalogWriteTranslation`. The `translation` skill explains everything you need to know about using this tool.

## Varying on a Formatted Number

Large counts should be formatted: `12,345` in English, `12.345` in German, and native digits for readers whose numbering system is not 0–9. `.formatted()` does this, but returns a `String`, so the string is extracted into the catalog as `%@` — and you cannot apply a plural rule to a string.

```swift
// AVOID: reads as "You walked 1 steps today" for a single step. The
// argument is a String, so there is no numeric value to vary on.
Text("You walked \(stepCount.formatted()) steps today")
```

To fix this, pass the number twice. Once formatted, for display; once raw, purely to carry the numeric value the plural rule reads.

```swift
// The formatted count is displayed. The raw count is passed so the
// catalog has a numeric argument to vary the sentence on.
Text("You walked \(stepCount.formatted()) steps today \(stepCount)")

// Extracted as: "You walked %1$@ steps today %2$lld"
```

The extracted source value would print the number twice, so **the source language must be varied first.** The template drops `%2$lld` from the output, keeping it only as the argument in the substitution:

```json
{
  "stringKey": "You walked %1$@ steps today %2$lld",
  "targetLocaleIdentifier": "en",
  "templateTranslation": {
    "template": "You walked %#@steps@ today",
    "substitutions": [
      {
        "name": "steps",
        "argNum": 2,
        "formatSpecifier": "lld",
        "variants": {
          "plural.one":   "%1$@ step",
          "plural.other": "%1$@ steps"
        }
      }
    ]
  }
}
```

The variant, not the template, positions the number. `%1$@` prints the formatted count; the substitution reads argument 2 to decide which variant to use. Because the number sits inside the variant, a language that places the count after the noun, or omits it in one case, can do that per plural case.

Because the format string carries an argument that is never displayed, say so in the comment. Otherwise the next reader will think it is a bug.

```swift
Text("You walked \(stepCount.formatted()) steps today \(stepCount)", comment: "Daily step count. The first variable is the formatted step count and is the only one displayed; the second is the same count as a number, used only to select the plural form.")
```

When you encounter a `%@` that turns out to be a formatted number, treat it as a defect in the code rather a translation problem. The call-site has to be changed in order to make the variation work.


## Markdown and Attributed Strings

`LocalizedStringKey` parses Markdown, so inline styling can live in the string itself rather than in a stack of concatenated `Text` views.

```swift
// AVOID: three fragments a translator cannot reorder or restructure.
Text("Signed in as ") + Text(accountName).bold()
```

```swift
// PREFER: one translatable sentence, styled inline.
Text("Signed in as **\(accountName)**")
```

Outside SwiftUI, `AttributedString(localized:)` does the same thing and returns a value you can assign to an `AttributedString`- or `NSAttributedString`-based control.

```swift
let notice = AttributedString(
    localized: "Signed in as **\(accountName)**",
    comment: "Status line. The variable is the signed-in account name.")
```

Plain `String` APIs do not parse Markdown. `String(localized:)` on a string containing `**` returns the asterisks, and they render as asterisks.

Markdown can be used to automatically make numbers and nouns agree ("Automatic Grammar Agreement"). Writing `AttributedString(localized: "^[\(itemCount) items](inflect: true)")` automatically inflects "items" based on `itemCount`. Because this structure is not supported for all languages, prefer String Catalog variations. Only use automatic grammar agreement when you can prove that all of your target languages support it.

## Unicode Text Handling

A `String` is a collection of `Character`, and a `Character` is an extended grapheme cluster, so counting, slicing, and iterating a `String` never splits an emoji, a combining sequence, or a Hangul syllable apart. `"👨‍👩‍👧".count` is 1.

Other representations must be handled carefully. `utf16` offsets, `NSRange` lengths, and byte counts are all indices within a lower-level encoding, and an index that is safe in one is almost certainly wrong in another.

```swift
// AVOID: an NSRange length counts UTF-16 code points, so 20 can land in the
// middle of a surrogate pair or a combining sequence and corrupt it.
let snippet = (recipeTitle as NSString).substring(to: 20)
```

Slicing at the `Character` level is not the right tool to make a text fit a space-constrained UI. The letter before a cut simply takes its final form instead of its medial one — but the word now reads as though it ended there. And if the translation carries bidi isolates, a cut can keep an opening FSI while dropping its closing PDI, leaving the isolate unterminated and affecting how the rest of the paragraph resolves; see `right-to-left-languages.md`.

The same applies to `suffix`, `dropFirst`, `dropLast`, and manual range subscripting whenever the input came from a localization API.

```swift
// AVOID: A German compound runs longer than its English source, a CJK glyph
// is about twice as wide as a Latin one, and the reader gets no visual
// indication telling them that text was removed.
Text(String(recipeTitle.prefix(20)))
```

```swift
// PREFER: let the text system truncate. It measures actual rendered width
// and visually indicates truncation.
Text(recipeTitle)
    .lineLimit(1)
    .truncationMode(.tail)
```

```swift
// PREFER (UIKit)
label.lineBreakMode = .byTruncatingTail
```

`folding(options: .diacriticInsensitive)` is the right tool for a comparison or search key, and the wrong tool for anything displayed. Arabic tashkeel and Hebrew niqqud are crucial in proper nouns and in religious, pedagogical, and dictionary text; folding them out corrupts the string.

```swift
// PREFER: fold for the search key, display the original.
struct Entry {
    let displayName: String

    var searchKey: String {
        displayName.folding(options: [.diacriticInsensitive,
                                      .caseInsensitive],
                            locale: .current)
    }
}
```
