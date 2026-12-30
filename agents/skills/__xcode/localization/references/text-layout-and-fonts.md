# Text Layout and Fonts

## Text Length and Layout

Translations can be longer or shorter than the source, and scripts differ in height, so a frame sized for the English text can clip in other languages. Do not hardcode a width or height for text. When a layout might not fit a longer translation, offer an alternative arrangement.

```swift
// AVOID: sized for "Save"; the German "Speichern" does not fit.
Button("Save") { save() }
    .frame(width: 60, height: 28)
```

```swift
// PREFER: ViewThatFits picks the first layout that fits.
ViewThatFits {
    HStack { actionButtons }
    VStack { actionButtons }
}
```

In UIKit and AppKit, the same applies to constant width and height constraints on labels and buttons, and to a fixed `rowHeight`. Let Auto Layout use the intrinsic content size, and use `UITableView.automaticDimension` for rows.

When text still does not fit, let the text system truncate it rather than cutting the string yourself; see *Unicode Text Handling* in `string-variations-and-text-handling.md`.

## Fonts and Script Coverage

The system font covers every script the platform supports, and it selects the right style per language. A font specified by family name covers only what its designer shipped, which can cover less than a system-provided font.

For example: Naskh and Nastaliq are two styles of the same Arabic-script code points; Urdu readers expect Nastaliq, Arabic readers expect Naskh, and the system font routes each correctly. A custom font drawn for Arabic may carry only Naskh — so Urdu renders in Naskh, with no fallback and no warning, because the font is being used exactly as instructed.

```swift
// AVOID: coverage is whatever this family happens to include.
Text(title).font(.custom("MyBrandSans", size: 17))
label.font = UIFont(name: "MyBrandSans", size: 17)
```

```swift
// PREFER: text styles, which also carry Dynamic Type and per-script
// line height.
Text(title).font(.headline)
label.font = UIFont.preferredFont(forTextStyle: .headline)
```

Text styles matter for a second reason: they let line height adapt per script. Scripts with stacked diacritics or tall ascenders need more vertical room than Latin, and a fixed point size does not give it to them, which can clip glyphs.

```swift
// AVOID: fixed point size locks line height.
Text("Welcome").font(.system(size: 17))

// PREFER: text styles let line height adapt per script.
Text("Welcome").font(.body)
```

If the design requires a custom font, confirm its coverage for every script you ship, and fall back to the system font for the rest.

Don't apply letter spacing (`.tracking`, `.kerning`, or `NSAttributedString.Key.kern`) to text in cursive scripts such as Arabic. It adds space between joined letters and breaks words apart.

## Tall Scripts

Thai, Vietnamese, and Devanagari (used for Hindi) stack marks above and below their letters, and need more vertical room than Latin. When a person uses one of these languages, or adds a keyboard for one on their device, text styles raise the line height of text, and text views grow taller. This includes views that show English text.

The layout has to be flexible to allow for that growth. Even with the taller line, the most extreme marks can draw slightly outside the text view's frame, into the space around it. This is intentional, but it means a clip anywhere above the text cuts those marks off.

```swift
// AVOID: clips the card's text along with its image, cutting off marks
// that draw outside the frame.
VStack(alignment: .leading) {
    landmark.image
        .resizable()
        .scaledToFill()
        .frame(height: 120)
    Text(landmark.name).font(.headline)
}
.clipped()
```

```swift
// PREFER: clip only the view that needs it.
VStack(alignment: .leading) {
    landmark.image
        .resizable()
        .scaledToFill()
        .frame(height: 120)
        .clipped()
    Text(landmark.name).font(.headline)
}
```

The same applies to `.clipShape(_:)`, and in UIKit to `clipsToBounds` on a label, text field, or text view or any of its superviews, including `clipsToBounds` set in Interface Builder. AppKit views don't clip by default, so clipping on an `NSView` was set explicitly.

Remove the clip whenever you can. When a clip in UIKit can not be removed, set `sizingRule` to `.oversize` on the label or text field. Its `intrinsicContentSize` and `sizeThatFits(_:)` then leave room for the most extreme vertical marks and the view can grow to fit them.

A container with a fixed height can clip text in subviews as well. Use self-sizing table and collection view cells. With Auto Layout, connect the text view to both the top and the bottom of its container. In manual layout, measure the text with `sizeThatFits(_:)` every time layout runs, rather than using a stored height.

```swift
// AVOID: the cell's height ignores the label, so a taller line clips
// at the bottom edge.
NSLayoutConstraint.activate([
    titleLabel.topAnchor.constraint(
        equalTo: contentView.layoutMarginsGuide.topAnchor),
    contentView.heightAnchor.constraint(equalToConstant: 44),
])
```

```swift
// PREFER: pinned top and bottom, the cell grows with the label.
NSLayoutConstraint.activate([
    titleLabel.topAnchor.constraint(
        equalTo: contentView.layoutMarginsGuide.topAnchor),
    titleLabel.bottomAnchor.constraint(
        equalTo: contentView.layoutMarginsGuide.bottomAnchor),
])
```

Widgets are the exception. A widget has no room to grow, so in a widget, text styles shrink the font for tall scripts instead of raising the line height.

## Views Next to Text

Text grows in both directions: wider for a longer translation, taller for a tall script or a wrapped line. A view placed at a fixed offset stays where it is, and the text runs into it, or the spacing becomes uneven.

```swift
// AVOID: the subtitle sits 22 points below the top, no matter how tall
// the title renders.
ZStack(alignment: .topLeading) {
    Text(title).font(.headline)
    Text(subtitle).font(.subheadline)
        .padding(.top, 22)
}
```

```swift
// PREFER: the stack places the subtitle below the title's actual height.
VStack(alignment: .leading) {
    Text(title).font(.headline)
    Text(subtitle).font(.subheadline)
}
```

In UIKit and AppKit, anchor a neighboring view to the text view's `bottomAnchor` or `trailingAnchor`, not to a constant distance from the container:

```swift
// PREFER: the subtitle follows the title's last baseline, so it moves
// down when the title grows.
subtitleLabel.firstBaselineAnchor.constraint(
    equalToSystemSpacingBelow: titleLabel.lastBaselineAnchor,
    multiplier: 1)
```

A vertical `UIStackView` of labels needs `isBaselineRelativeArrangement = true` to do the same. In manual layout, position each view from the measured size of the text before it, using `sizeThatFits(_:)`, not from a stored height or width.
