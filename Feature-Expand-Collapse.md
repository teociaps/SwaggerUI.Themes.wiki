# Expand/Collapse All Operations

Add controls to expand or collapse all operations within a tag group simultaneously.

## Why Use It?

- ✅ **Reduced Clutter** - Collapse all when not needed
- ✅ **Quick Overview** - Expand all to see everything
- ✅ **Time Saver** - No need to click each operation individually

## Visual Example

![expand-collapse all gif]

[Expand-Collapse All GIF]: https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/main/assets/expand-collapse-all-operations.gif

## Quick Start

### Swashbuckle

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableExpandOrCollapseAllOperations();
});
```

### NSwag

```csharp
using AspNetCore.Swagger.Themes;

app.UseSwaggerUi(Theme.Dark, settings =>
{
    settings.EnableExpandOrCollapseAllOperations();
});
```

## Compatibility

**Works with:**

- ✅ All [predefined themes](Predefined-Themes)
- ✅ [Custom themes](Custom-Themes)
- ✅ All other [advanced features](Advanced-Options)
- ✅ [Theme Switcher](Feature-Dynamic-Theme-Switcher)

## Next Steps

- [Enable Other Features](Advanced-Options) - Combine with other UI enhancements
- [Explore All Features](Features) - See what else is available

---

← [Back to Advanced Options](Advanced-Options)
