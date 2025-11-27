# Back to Top Button

Add a floating button that scrolls smoothly to the top of the page.

## Why Use It?

- ✅ **Improved Navigation** - One-click return to top
- ✅ **Long Documents** - Essential for APIs with many endpoints
- ✅ **Smart Display** - Only appears after scrolling down
- ✅ **Smooth Scroll** - Animated scroll for better UX

## Visual Example

![back-to-top gif]

[Back-To-Top GIF]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/main/assets/back-to-top.gif

## Quick Start

### Swashbuckle

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUI(Theme.Dark, options =>
{
    options.ShowBackToTopButton();
});
```

### NSwag

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUi(Theme.Dark, settings =>
{
    settings.ShowBackToTopButton();
});
```

## Customization

Customize button appearance:

```css
:root {
  --scroll-to-top-button-background-color: #your-color;
  --scroll-to-top-button-hover-background-color: #your-hover-color;
  --scroll-to-top-button-border-color: #your-border-color;
  --scroll-to-top-button-icon-color: #your-icon-color;
}
```

## Compatibility

**Works with:**

- ✅ All [predefined themes](Predefined-Themes)
- ✅ [Custom themes](Custom-Themes)
- ✅ All other [advanced features](Advanced-Options)
- ✅ [Theme Switcher](Feature-Dynamic-Theme-Switcher)

## Next Steps

- [Customize with CSS Variables](CSS-Variables) - Fine-tune button appearance
- [Enable Other Features](Advanced-Options) - Combine with other UI enhancements
- [Explore All Features](Features) - See what else is available

---

← [Back to Advanced Options](Advanced-Options)
