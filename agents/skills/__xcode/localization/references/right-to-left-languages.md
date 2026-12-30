# Right-to-Left Languages

In RTL languages it is important to get right which direction text runs, and in which way the interface directionality points. Keep them apart when diagnosing. Alignment is not directionality.

## Text Direction

The Unicode bidirectional algorithm usually decides text directionality: the first *strong* character in a paragraph sets the paragraph's base direction. Arabic and Hebrew letters are strongly right-to-left, Latin letters are strongly left-to-right.

This is why the highest-risk strings in a right-to-left language are the ones whose first strong character is Latin. Two cases cause this:

- **A translation that begins with literal Latin text**, such as a product name. `"iPhone الخاص بك جاهز."` renders left-to-right unless the translation starts with an RLM.
- **A string assembled in code that begins with an inserted value.** `Text`, `String(localized:)`, `AttributedString(localized:)`, and `String.localizedStringWithFormat` wrap interpolated values in bidi isolates (see below), so a Latin value does not determine the text's direction. However, `String(format:)` without a locale, concatenation with `+`, and `replacingOccurrences(of:with:)` insert the raw value, which then becomes the first strong character.

```swift
// AVOID: if fileName is "Report.pdf", the whole Arabic sentence flows
// the wrong way.
let format = String(localized: "%@ was moved to the Trash")
let message = String(format: format, fileName)

// AVOID:
let message = fileName + String(localized: " was moved to the Trash")
```

```swift
// PREFER
let message = String(localized: "\(fileName) was moved to the Trash", comment: "Confirmation after moving a file. The variable is a file name supplied at runtime and may be in any script.")
```

When literal Latin text is at the beginning of a string, translations into RTL languages have to start with a directional marker. When Latin values are interpolated with the correct APIs, the system takes care of that automatically.

### Embedded Left-to-Right Values

A left-to-right run inside a right-to-left sentence — a version number, an OS name, a URL, a file path — needs *isolating*, not marking. The two mechanisms are different:

- RLM (U+200F) and LRM (U+200E) — directional *marks*. Each injects one strong character at one position and influences neighboring neutral characters, which makes them the right tool for a stray period landing on the wrong side of a sentence
- FSI (U+2068) and PDI (U+2069) — bidi *isolates*. They wrap a substring so the algorithm resolves it independently of its surroundings

The localized APIs above insert isolates around interpolated values automatically. Add them manually only when a value is inserted outside those APIs. Without them, the value's characters take part in the surrounding paragraph's bidi resolution, which fails in two ways:

- **Splitting.** A strong right-to-left character inside the value, such as a misplaced RLM, breaks one left-to-right run into two. The right-to-left paragraph then orders the two runs right-to-left, so `iOS 11.0` renders as `11.0 iOS`.
- **Boundary leakage.** Spaces and punctuation next to the value are neutral and take their direction from their neighbors. They can attach to the value's left-to-right run instead of the sentence, landing on the wrong side.

Wrapping the placeholder as FSI, value, PDI makes the algorithm lay out the value on its own and treat it as a single neutral unit within the sentence, which prevents both failures.

Again, these characters belong in the translation. The engineering concern is the case where a string doesn't follow best-practices (e.g. a sentence assembled in code and not exposed as a full string) and so translators can't re-arrange phrases or add bidi control characters.

## Interface Directionality in SwiftUI

Alignment and edges in SwiftUI are direction-relative: `.leading` and `.trailing` flip with the interface. Absolute x coordinates, such as `.offset(x:)` and `.position(x:y:)`, do not.

```swift
// AVOID: the icon moves 16 points to the right in every language.
Image(systemName: "star.fill")
    .offset(x: 16)
```

```swift
// PREFER
Image(systemName: "star.fill")
    .padding(.leading, 16)
```

When layout logic needs an absolute coordinate, read the interface direction from the environment and mirror the value for right-to-left layouts:

```swift
struct RatingBadge: View {
    @Environment(\.layoutDirection) private var layoutDirection

    var body: some View {
        Image(systemName: "star.fill")
            .offset(x: layoutDirection == .rightToLeft ? -16 : 16)
    }
}
```

`.environment(\.layoutDirection, .leftToRight)` forces a subtree to stay left-to-right. That is correct for content with a fixed direction, such as a code editor or a paragraph whose language is known.

Single-line text aligns naturally by default and needs nothing. For multi-line text, `.multilineTextAlignment(.leading)` aligns lines to the leading edge.

`Text` and `UILabel` align text to the interface direction, not to the language of the text itself.

## Interface Directionality in UIKit/AppKit

Constraints using leading and trailing terminology adapt automatically. "Left" and "Right" anchors are absolute and do not.

```swift
// AVOID
view.leftAnchor.constraint(equalTo: container.leftAnchor)
button.contentEdgeInsets = UIEdgeInsets(top: 0, left: 16, bottom: 0, right: 8)
```

```swift
// PREFER
view.leadingAnchor.constraint(equalTo: container.leadingAnchor)

var configuration = UIButton.Configuration.plain()
configuration.contentInsets =
    NSDirectionalEdgeInsets(top: 0, leading: 16, bottom: 0, trailing: 8)
button.configuration = configuration
```

Text alignment defaults to `.natural`, which follows the writing direction. `.left` is absolute — correct only for content that must stay left-aligned regardless of language. Also watch for `NSMutableParagraphStyle.baseWritingDirection` pinned to `.leftToRight`, which overrides direction for the text it styles.

`semanticContentAttribute = .forceLeftToRight` keeps a view's own content left to right, such as the order of a stack view's arranged subviews. Subviews do not inherit it: a stack view inside a forced container still lays out its content right to left. Set it on every view whose content must stay left to right. Like the SwiftUI environment override, it is right for direction-fixed content and wrong everywhere else.

Two cases that need attention beyond constraints:

**Frame-based layout does not mirror.** Code that assigns `frame.origin.x` has to ask:

```swift
if effectiveUserInterfaceLayoutDirection == .rightToLeft {
    // Adjust manual layout.
}
```

**Custom collection view layouts do not mirror by default.** `UICollectionViewFlowLayout` returns `true` from `flipsHorizontallyInOppositeLayoutDirection`, but the base `UICollectionViewLayout` returns `false`. A custom subclass must override it.

The concerns that apply to UIKit also apply to AppKit.

## Images and Symbols

A directional image — an arrow, a chevron, anything implying "forward" or navigation — must flip. A non-directional image must not.

**SF Symbols** encode this in the name. Symbols named `forward` or `backward` (`arrowtriangle.forward.fill`) flip automatically. Symbols named `left` or `right` (`arrow.left`) point in that absolute direction and never flip — which makes using one for a back button a bug, regardless of mirroring. Prefer the directional names for navigation.

**Arrow characters typed into a string** do not flip. `"Next →"` translates to `"التالي →"`, which still points right in Arabic. Put the direction in a symbol instead:

```swift
// AVOID
Button("Next →") { showNextPage() }
```

```swift
// PREFER
Button("Next", systemImage: "chevron.forward") { showNextPage() }

// PREFER: a symbol interpolated into Text flips with the layout direction.
Text("Continue reading \(Image(systemName: "chevron.forward"))")

// PREFER: in UIKit, the symbol image resolves its direction when created.
let attachment = NSTextAttachment(
    image: UIImage(systemName: "chevron.forward")!)
let chevron = try AttributedString(
    NSAttributedString(attachment: attachment), including: \.uiKit)
label.attributedText = NSAttributedString(AttributedString(
    localized: "Continue reading \(chevron)", including: \.uiKit))
```

**Asset catalog images** carry a Direction setting:

| Setting | Effect |
|---|---|
| Fixed (default) | Never flips |
| Left to Right (Mirrors) | Mirrors automatically in right-to-left contexts |
| Right to Left (Mirrors) | Mirrors automatically in left-to-right contexts |
| Both | You supply separate left-to-right and right-to-left artwork |

An image left at Fixed does not flip, so a directional asset needs this set. In code:

```swift
// SwiftUI
Image("nextChevron")
    .flipsForRightToLeftLayoutDirection(true)

// UIKit
imageView.image =
    UIImage(named: "nextChevron")?.imageFlippedForRightToLeftLayoutDirection()
```

AppKit has no equivalent on `NSImage`. Flip manually when the application is right-to-left.

### What Must Not Mirror

- Playback controls — play, fast-forward, rewind — and progress indicators for audio and video
- Clocks
- Musical notation
- The checkmark in a checkbox, and universal signs and marks generally
- Logos, including those containing text
- Photographs, illustrations, artwork, and maps
- Right-handed tools — a pencil, a paintbrush, a magnifying glass
- The digits inside a single number, such as a phone number or a credit card number, and the shapes of the numerals themselves
- The slash in a negation symbol such as `speaker.slash`
- Images that have no direction, such as a clock face or a checkbox

What decides the rest: direction that comes from the reading order should flip, and direction that belongs to the content does not flip. Progress advances the way the language runs, so sliders, download bars, and rating controls flip — with the glyphs at each end and any numerals that show progress. Navigation flips too, which is why Back points right in Arabic. A media timeline looks like a progress indicator, but it marks a position in fixed recorded content, so it keeps its direction.

**An icon that faces a direction flips; one that has no direction does not.** A walking figure walks forward, so the image should be flipped. In `speaker.slash` the speaker flips while the slash keeps its angle. A clock or a checkbox faces nowhere and stays as it is.

**A right-handed tool is not a reading cue.** Most people are right-handed in every language, so flipping a pencil produces a left-handed pencil, not a localized one. In a symbol that combines a tool with a base image, flip the base and leave the tool.

**Digits and sequences differ.** Inside one number the digits never reverse, regardless of which numbering system renders them. A sequence that communicates order does reverse, like any other ordered row.

**Charts follow reading order, except for time.** Swift Charts mirrors the horizontal axis in right-to-left layouts, so ordered categories run from right to left, and the y-axis moves to the left edge. It mirrors a time axis as well, but time on a chart runs from left to right in right-to-left languages too. Use `.environment(\.layoutDirection, .leftToRight)` on a chart whose x-axis shows time, or a physical direction such as positions along a west-to-east line.

**An image whose meaning depends on reading direction needs a second version, not a flip.** A mirrored map is factually wrong, a mirrored logo reads as a different mark.

**The slash in a negation symbol is notation, not a picture.** In `speaker.slash` it carries the meaning "off". SF Symbols draws that slash at the same angle in both directions, so mirroring it in a custom symbol localizes nothing and only makes the symbol inconsistent with every other negated symbol on the system.

## Keyboard Shortcuts

A shortcut can carry direction the same way an arrow glyph can, so the system mirrors those too. When interface direction flips, the system swaps key equivalents containing brackets `[]`, braces `{}`, parentheses `()`, angle brackets `<>`, and the arrow keys. For example, Safari's `⌘[` for Back and `⌘]`for Forward trade roles in RTL languages.

Keyboard shortcut mirroring is on by default, so a navigational shortcut needs no manual adjustment. The decision to make is about shortcuts that look directional but are not.

```swift
// Mirrored by default: Back follows reading order.
Button("Back") { goBack() }
    .keyboardShortcut("[", modifiers: .command)

// Not mirrored: aligning text to the right edge means the right edge in
// every language.
Button("Align Right") { alignRight() }
    .keyboardShortcut("}", modifiers: .command,
                      localization: .withoutMirroring)
```

```swift
// UIKit
let alignRight = UIKeyCommand(
    title: String(localized: "Align Right", comment: "Menu command that aligns text to the right edge."),
    action: #selector(alignRight),
    input: "}",
    modifierFlags: .command)
alignRight.allowsAutomaticMirroring = false

// AppKit
let alignRightItem = NSMenuItem(
    title: String(localized: "Align Right", comment: "Menu command that aligns text to the right edge."),
    action: #selector(alignRight),
    keyEquivalent: "}")
alignRightItem.keyEquivalentModifierMask = .command
alignRightItem.allowsAutomaticKeyEquivalentMirroring = false
```

In addition to automatically mirroring the key equivalent character, the UI frameworks also re-map characters based on the currently active keyboard: `[` on the US keyboard becomes `ü` on a German one.

In rare circumstances, an app needs to turn off automatic adjustment:

| Framework | Type | Turn off layout remapping |
|---|---|---|
| SwiftUI | `KeyboardShortcut.Localization` | `.custom` |
| UIKit | `UIKeyCommand` | `.allowsAutomaticLocalization` |
| AppKit | `NSMenuItem` | `.allowsAutomaticKeyEquivalentLocalization` |

UIKit and AppKit also offer an app-wide opt-out — `applicationShouldAutomaticallyLocalizeKeyCommands(_:)` on `UIApplicationDelegate`, `applicationShouldAutomaticallyLocalizeKeyEquivalents(_:)` on `NSApplicationDelegate`.

### Shortcuts That Must Not Mirror

Opt out when the direction is a fact about the content or the physical world rather than about reading order:

- Text alignment — align-left stays align-left, and the ⌘{ / ⌘} pair keeps its meaning
- Media transport — seeking forward or back, next and previous track; the timeline does not reverse
- Anything bound to a physical axis — a hardware layout, a fixed screen position, a game's movement keys

Navigation is the opposite case. Back and Forward, previous and next page, and anything meaning earlier or later in reading order do flip, so opting them out leaves an RTL reader with a Back shortcut that points forward.
