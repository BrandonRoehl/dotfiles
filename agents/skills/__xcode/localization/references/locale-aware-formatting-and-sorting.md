# Locale-Aware Formatting and Sorting

Every rule here has the same shape: hand the value to a format style and let it decide, rather than assembling the output yourself. And one rule spans all of them: do not hardcode a locale on anything the reader sees. Every formatter and every format style already uses the reader's locale, and every one of them accepts an override — `formatter.locale = Locale(identifier: "en_US")` on a `DateFormatter`, `NumberFormatter`, or `MeasurementFormatter`, and `.locale(Locale(identifier: "en_US"))` chained onto `.dateTime`, `.number`, `.percent`, `.currency(code:)`, or `.measurement(...)`. Each one replaces the reader's settings with a fixed region's. Omitting the locale, or passing `.current`, is correct.

In SwiftUI views, read the locale from `@Environment(\.locale)` rather than `Locale.current` for locale-dependent logic. The environment carries overrides from previews and from `.environment(\.locale, …)` on a parent view, and `Locale.current` ignores them.

## Dates and Times

Use a format style, or a `DateFormatter` configured with styles or a template. Never assign a format string to `dateFormat`.

```swift
// AVOID: always renders 01/15/2026, which many readers parse as the 1st
// of the 15th month.
let formatter = DateFormatter()
formatter.dateFormat = "MM/dd/yyyy"
label.text = formatter.string(from: workout.date)
```

```swift
// PREFER (SwiftUI)
Text(workout.date, format: .dateTime.month().day().year())

// PREFER (anywhere)
label.text = workout.date.formatted(.dateTime.month().day().year())
```

Field components enable *which* fields appear, and the order of components doesn't matter.

When you need `DateFormatter`use its styles, or a template:

```swift
let formatter = DateFormatter()
formatter.dateStyle = .medium
formatter.timeStyle = .short

// Or, for a custom combination of fields:
formatter.setLocalizedDateFormatFromTemplate("MMMd")
```

`setLocalizedDateFormatFromTemplate` takes the same field letters as `dateFormat` but reorders them per locale. The order within the template is irrelevant. `setLocalizedDateFormatFromTemplate` is always preferred over `dateFormat`.

Three things always produce non-localized output and thus they don't belong in UI code:

- `Locale(identifier: "en_US_POSIX")` — for parsing and producing machine-readable dates, nothing else
- `ISO8601DateFormatter` and `.formatted(.iso8601)` — same
- `Date.VerbatimFormatStyle`, including `.verbatim(...)` — the modern equivalent of assigning `dateFormat`. Passing `locale: .current` to it does not make it adapt; the verbatim pattern overrides ordering and separators regardless

### Durations, Ranges, and Relative Times

| What you have | Use |
|---|---|
| A duration ("2 hours, 30 minutes") | `DateComponentsFormatter`, or `.units(allowed:width:)` |
| A range ("Jan 3–7") | `DateIntervalFormatter` |
| A relative time ("2 hours ago") | `RelativeDateTimeFormatter`, or `.relative(presentation:)` |

```swift
// AVOID
label.text = "\(hours)h \(minutes)m"
```

```swift
// PREFER (SwiftUI)
Text("Complete in \(duration, format: .units(allowed: [.hours, .minutes],
                                             width: .abbreviated))")

// PREFER (anywhere)
label.text = String(
    localized: "Complete in \(duration, format: .units(allowed: [.hours, .minutes],
                                                       width: .abbreviated))")
```

A codebase that already holds a `DateComponentsFormatter` works the same way:

```swift
let formatter = DateComponentsFormatter()
formatter.allowedUnits = [.hour, .minute]
formatter.unitsStyle = .abbreviated

// string(from:) returns nil for values it cannot format, so interpolating
// it directly would print "Optional(...)".
if let remaining = formatter.string(from: remainingSeconds) {
    label.text = String(localized: "Complete in \(remaining)")
}
```

`DateIntervalFormatter` needs `dateStyle` and `timeStyle` set before `string(from:to:)`. It drops components the two dates share, which is why "Jan 3–7" does not repeat the month.

It's important that the result of a formatter is interpolated into a localized string. `String(localized: "Complete in ") + remaining` leaves the translator with two individual strings they can't reorder so it has to be avoided.

## Numbers

A number converted to a string directly always renders digits 0–9 with no grouping separators, regardless of the reader's settings.

```swift
// AVOID
label.text = "\(count)"
label.text = String(count)
label.text = String(format: "%d items", count)
```

```swift
// PREFER
label.text = count.formatted()
label.text = String(localized: "\(count)", comment: "Variable is always the count of items.")
label.text = String(localized: "\(count) items", comment: "Variable is always the count of items.")
```

`String(format:)` is always wrong for user-facing text, because it renders 0–9 for all numbering systems, disregarding the current preferences. `String(localized:)` is the right default for modern Swift code. For `NSLocalizedString`, fall back to the locale-aware `String.localizedStringWithFormat`.

Two details that are easy to miss:

**The numbering system is a separate setting.** A reader can choose their preferred digits independently of their language. Formatters honor that, and so does a number interpolated into a localized string — `Text("\(count)")` or `String(localized: "\(count) items")`. The same literal assigned to a `String`, as in `label.text = "\(count)"`, does not, and neither does a digit you typed into a literal like `"3"`. See `string-variations-and-text-handling.md` for how to vary a string containing a number.

**Percent symbol and placement vary.** Symbol placement and glyph depend on several settings. Hardcoding `"\(value)%"` produces the wrong symbol when the user's numbering system choice is Eastern Arabic, or when they are running their device in a region that is different than their language choice.

```swift
// AVOID: produces %٥٠ when using Eastern Arabic numerals
Text("\(share)%")

// PREFER: produces ٪٥٠ when using Eastern Arabic numerals
Text(share, format: .percent)

// PREFER (anywhere): produces ٪٥٠ when using Eastern Arabic numerals
label.text = share.formatted(.percent)
```

### Parsing Numbers the User Typed

The decimal separator is not a period everywhere. `Double(string)`, `Float(string)`, and `Int(string)` accept only a period, so they silently fail for readers whose separator is a comma.

```swift
// AVOID: returns nil for "3,5", which is how much of the world writes 3.5
if let value = Double(textField.text ?? "") { … }
```

```swift
// PREFER
let value = try? Double("3,5", format: .number, lenient: true)

// PREFER (using a formatter)
let formatter = NumberFormatter()
formatter.numberStyle = .decimal
let value = formatter.number(from: textField.text ?? "")?.doubleValue
```

A string that arrives from a server, a file, or `UserDefaults` is the opposite case. It is machine-readable rather than something a reader typed, so parse it against `en_US_POSIX` instead of following the device preferences.

## Measurements

Distance, temperature, weight, speed: wrap the value in a `Measurement` and let the formatter choose the unit. Do not hardcode a unit symbol, and do not convert by hand.

```swift
// AVOID: the symbol never adapts, and neither does the unit.
label.text = "\(distance) km"

// AVOID: measurementSystem only distinguishes metric from imperial and
// misses regional convention (e.g. the UK is metric but uses miles on roads)
if Locale.current.measurementSystem == .metric {
    label.text = "\(distanceKm) km"
} else {
    label.text = "\(distanceKm * 0.621371) miles"
}
```

```swift
// PREFER
let distance = Measurement(value: distanceKm, unit: .kilometers)
label.text = distance.formatted(.measurement(width: .abbreviated,
                                             usage: .road))
```

Use `usage: ` to supply the right value for the given measure.

Two settings silently disable conversion. `usage: .asProvided` on `Measurement.FormatStyle`, and `unitOptions = .providedUnit` on `MeasurementFormatter`, both mean "display exactly the unit I constructed this with". Use them only when the unit is the point — a climbing route graded in meters stays in meters — never for a value that should follow the reader's region.

## Lists

Joining with a hardcoded separator produces the English convention everywhere.

```swift
// AVOID
Text("Order: \(items.joined(separator: ", "))")
```

```swift
// "Rice, beans, salsa" in English.
Text("Order: \(items.formatted(.list(type: .and, width: .narrow)))")

// "Rice, beans, and salsa" in English.
Text("Order: \(items.formatted(.list(type: .and)))")

// "Rice, beans, or salsa" in English.
Text("Choose \(items.formatted(.list(type: .or)))")

// PREFER (anywhere)
label.text = String(localized: "Order: \(items.formatted(.list(type: .and)))")
```

## Sorting and Comparison

Swift's `<` on `String` compares Unicode scalar values. That is a stable ordering, and it is not the reader's alphabet. A list sorted with it puts every Latin entry before every Thai one, and misplaces accented letters within Latin too.

```swift
// AVOID: every one of these is codepoint order.
names.sorted()
names.sorted(by: <)
names.sorted { $0.name < $1.name }
items.sorted(using: KeyPathComparator(\.name))
```

```swift
// PREFER
names.sorted { $0.localizedStandardCompare($1) == .orderedAscending }
items.sorted(using: KeyPathComparator(\.name,
                                      comparator: .localizedStandard))
```

Three locale-aware comparators exist:

| Comparator | Behavior |
|---|---|
| `localizedStandardCompare` | Case-insensitive, and orders embedded digit runs numerically, so "App 2" precedes "App 10". Matches how Finder sorts. Use this for anything the reader sees. |
| `localizedCaseInsensitiveCompare` | Case-insensitive, no numeric handling |
| `localizedCompare` | Case-sensitive, no numeric handling |

`String.compare(_:)` and `String.compare(_:options:)` are *not* locale-aware.

### Section Keys

When a list is grouped into sections, the section keys need the same comparator as the items inside them. It is common to get the items right and the headers wrong, which puts a correctly-sorted Thai section after every English one.

```swift
// AVOID: the items are sorted locale-aware, the section keys are not.
let grouped = Dictionary(grouping: contacts) {
    $0.name.prefix(1).uppercased()
}.mapValues { section in
    section.sorted {
        $0.name.localizedStandardCompare($1.name) == .orderedAscending
    }
}
let sections = grouped.keys.sorted()
```

```swift
// PREFER
let sections = grouped.keys.sorted {
    $0.localizedStandardCompare($1) == .orderedAscending
}
```

### Searching

`localizedStandardContains` matches case and diacritics the way a reader expects, so searching "cafe" finds "Café".

```swift
// AVOID
recipes.filter { $0.title.contains(query) }
```

```swift
// PREFER
recipes.filter { $0.title.localizedStandardContains(query) }
```

## Calendars,

**The calendar is not always Gregorian, and the week does not always start on Sunday.** Read `Calendar.current` rather than constructing `Calendar(identifier: .gregorian)`, and take the first weekday from `Calendar.current.firstWeekday` instead of assuming an index. Japanese eras, Hebrew, and Islamic calendars all produce different year and month values for the same instant.

## Names

**Name order varies.** Given-name-first is not universal, and neither is the convention for shortening a name. Use `PersonNameComponents` to store names and format them rather than concatenating fields.

```swift
// AVOID
label.text = "\(person.givenName) \(person.familyName)"
```

```swift
// PREFER
label.text = person.nameComponents.formatted(.name(style: .medium))
```

## Currency

**Currency does not follow the locale.** A reader in Germany looking at a price in dollars should see dollars, formatted German-style. The locale decides the formatting; your data decides the currency code.

```swift
// AVOID: the symbol is hardcoded, and the number is not formatted at all.
label.text = "$\(product.price)"

// AVOID: takes the currency from the reader's region, so a price stored in
// dollars is labelled in euros for a reader in Germany — the number is
// unchanged, only the symbol is wrong, which makes it hard to spot.
Text(product.price,
     format: .currency(code: Locale.current.currency?.identifier ?? "USD"))
```

```swift
// PREFER: formatting from the locale, currency from the value.
Text(product.price, format: .currency(code: product.currencyCode))

// PREFER (anywhere)
label.text = product.price.formatted(.currency(code: product.currencyCode))
```
