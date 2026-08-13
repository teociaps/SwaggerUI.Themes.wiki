# Pinnable Filter Bar

Add a pin button to keep the operation filter box fixed in place while scrolling.

## Why Use It?

- ✅ **Quick Access** - Filter operations without scrolling back up
- ✅ **User Control** - Users can pin/unpin as needed
- ✅ **Smooth Animation** - Elegant pin/unpin transitions

## Visual Example

![pinnable filter bar gif]

[Pinnable Filter Bar GIF]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/main/assets/pinnable-filter-bar.gif

## Quick Start

### Swashbuckle

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableFilter(pinnable: true);
});
```

> **Note**: Swashbuckle already supported `EnableFilter()` to show the filter box; this release adds the `bool pinnable` overload to also make it pinnable.

### NSwag

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUi(Theme.Dark, settings =>
{
    settings.EnableFilter(pinnable: true);
});
```

> **Note**: `EnableFilter()` (with or without the `pinnable` parameter) is brand new for NSwag - this library previously had no way to enable Swagger UI's native filter box for NSwag at all.

## Persistence

The pinned/unpinned state is saved to the browser's `localStorage` (key `swaggerui-pinnable-filterbar-preference`) and restored automatically on the next page load. If there's no saved preference yet, the filter bar defaults to **unpinned** - unlike the topbar, which defaults to pinned. This is a brand-new opt-in feature with no legacy default to preserve.

## Customization

Style the pinned filter bar:

```css
:root {
  --filterbar-pin-icon-color: #your-icon-color;
  --topbar-pinned-height: 4rem;
  --filterbar-pinned-height: 5rem;
}
```

> **Note**: `--topbar-pinned-height` and `--filterbar-pinned-height` control the vertical offset each pinned element reserves, so the topbar, filter bar, and [Sticky Operations](Feature-Sticky-Operations) stack correctly when multiple are pinned at the same time.

## Compatibility

**Works with:**

- ✅ All [predefined themes](Predefined-Themes)
- ✅ [Custom themes](Custom-Themes)
- ✅ All other [advanced features](Advanced-Options)
- ✅ [Theme Switcher](Feature-Dynamic-Theme-Switcher)

## Next Steps

- [Customize with CSS Variables](CSS-Variables) - Fine-tune filter bar appearance
- [Enable Other Features](Advanced-Options) - Combine with other UI enhancements
- [Explore All Features](Features) - See what else is available

---

← [Back to Advanced Options](Advanced-Options)
