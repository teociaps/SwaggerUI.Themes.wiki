# Sticky Operations

Keep the operations panel visible while scrolling through API documentation.

## Why Use It?

- ✅ **Faster Navigation** - Access operation tags without scrolling back up
- ✅ **Better UX** - Especially useful for large APIs with many endpoints
- ✅ **Always Visible** - Know where you are in the documentation

## Visual Example

![sticky operations gif]

[Sticky Operations GIF]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/main/assets/sticky-operations.gif

## Quick Start

### Swashbuckle

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableStickyOperations();
});
```

### NSwag

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUi(Theme.Dark, settings =>
{
    settings.EnableStickyOperations();
});
```

## Customization

Adjust the sticky offset with CSS:

```css
:root {
    --sticky-operations-top-offset: 80px; /* Adjust based on your topbar height */
}
```

## Compatibility

**Works with:**
- ✅ All predefined themes
- ✅ [Custom themes](Custom-Themes)
- ✅ All other [advanced features](Advanced-Options)
- ✅ [Theme Switcher](Feature-Dynamic-Theme-Switcher)

## Next Steps

- [Customize with CSS Variables](CSS-Variables) - Fine-tune sticky behavior
- [Enable Other Features](Advanced-Options) - Combine with other UI enhancements
- [Explore All Features](Features) - See what else is available

---

← [Back to Advanced Options](Advanced-Options)
