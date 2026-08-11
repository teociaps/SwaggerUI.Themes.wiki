# Pinnable Topbar

Add a pin button to keep the top navigation bar fixed at the top of the page.

## Why Use It?

- ✅ **Quick Access** - API definitions dropdown always accessible
- ✅ **User Control** - Users can pin/unpin as needed
- ✅ **Smooth Animation** - Elegant pin/unpin transitions

## Visual Example

![pinnable topbar gif]

[Pinnable Topbar GIF]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/main/assets/pinnable-topbar.gif

## Quick Start

### Swashbuckle

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnablePinnableTopbar();
});
```

### NSwag

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUi(Theme.Dark, settings =>
{
    settings.EnablePinnableTopbar();
});
```

## Persistence

The pinned/unpinned state is saved to the browser's `localStorage` (key `swaggerui-pinnable-topbar-preference`) and restored automatically on the next page load. If there's no saved preference yet, the topbar defaults to **pinned**.

## Customization

Style the pinned topbar:

```css
:root {
  --topbar-pinned-background-color: #your-color;
  --topbar-pinned-shadow-color: rgba(0, 0, 0, 0.3);
  --topbar-pin-icon-color: #your-icon-color;
}
```

## Compatibility

**Works with:**

- ✅ All [predefined themes](Predefined-Themes)
- ✅ [Custom themes](Custom-Themes)
- ✅ All other [advanced features](Advanced-Options)
- ✅ [Theme Switcher](Feature-Dynamic-Theme-Switcher)

## Next Steps

- [Customize with CSS Variables](CSS-Variables) - Fine-tune topbar appearance
- [Enable Other Features](Advanced-Options) - Combine with other UI enhancements
- [Explore All Features](Features) - See what else is available

---

← [Back to Advanced Options](Advanced-Options)
