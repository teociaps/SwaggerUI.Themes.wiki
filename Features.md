Discover everything SwaggerUI.Themes can do to transform your Swagger UI documentation. From beautiful themes to powerful UI enhancements and fine-grained customization—all designed to work together seamlessly.

## Overview

SwaggerUI.Themes provides three main categories of features to enhance your API documentation, plus a separate Extensions package family for functional (non-visual) capabilities:

| Category                                   | What It Enables                              | Quick Start                                 |
| ------------------------------------------ | -------------------------------------------- | ------------------------------------------- |
| **🎨 [Theming](#theming)**                 | Beautiful visual designs and custom branding | Apply a predefined theme or create your own |
| **⚡ [UI Enhancements](#ui-enhancements)** | Interactive features for better navigation   | Enable advanced options with one line       |
| **🔧 [Customization](#customization)**     | Fine-tune colors and icons                   | Override CSS variables                      |
| **🧩 [Extensions](#extensions)**           | Functional enhancements beyond theming       | Install a separate Extensions package       |

## Theming

Transform the look and feel of your Swagger UI with professionally designed themes or create your own custom designs.

### Predefined Themes

Six ready-to-use themes that work out of the box:

| Theme          | Description                                    | Best For                                   | Preview                                      |
| -------------- | ---------------------------------------------- | ------------------------------------------ | -------------------------------------------- |
| **Dark**       | Dark theme with blue accents and high contrast | Night-time development, reduced eye strain | [View →](Predefined-Themes#dark-theme)       |
| **Light**      | Clean, bright theme with subtle colors         | Daytime use, presentations                 | [View →](Predefined-Themes#light-theme)      |
| **Forest**     | Nature-inspired green tones                    | Environmental/eco-friendly APIs            | [View →](Predefined-Themes#forest-theme)     |
| **DeepSea**    | Deep ocean blue palette                        | Data/analytics platforms                   | [View →](Predefined-Themes#deepsea-theme)    |
| **Desert**     | Warm desert sand colors                        | Creative/design APIs                       | [View →](Predefined-Themes#desert-theme)     |
| **Futuristic** | Vibrant neon colors with tech aesthetic        | Modern/cutting-edge projects               | [View →](Predefined-Themes#futuristic-theme) |

**Quick Example:**

```csharp
app.UseSwaggerUI(Theme.Dark);
```

📖 **[Learn more about Predefined Themes →](Predefined-Themes)**

### Custom Themes

Create your own unique themes with four different approaches (from most to least powerful):

| Method                                            | Best For                     | Features                      |
| ------------------------------------------------- | ---------------------------- | ----------------------------- |
| [**Theme Classes**](Method-Theme-Classes) ⭐      | Production custom themes     | Type-safe, auto-discovery     |
| [**Embedded Files**](Method-Embedded-Files)       | Custom branded themes        | CSS variables, organized code |
| [**Standalone Themes**](Method-Standalone-Themes) | Unique, from-scratch designs | Complete independence         |
| [**Inline CSS**](Method-Inline-CSS)               | Quick tweaks, prototyping    | Basic styling, rapid testing  |

📖 **[Learn more about Custom Themes →](Custom-Themes)**

## UI Enhancements

Unlock powerful interactive features that improve navigation and user experience:

| Feature                                                         | Description                                                                  | Enable Method                           |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------- |
| [**Dynamic Theme Switcher**](Feature-Dynamic-Theme-Switcher) 🔥 | Allow users to switch between themes at runtime with auto-discovery          | `EnableThemeSwitcher()`                 |
| [**Sticky Operations**](Feature-Sticky-Operations)              | Keeps operation summary visible while scrolling through long parameter lists | `EnableStickyOperations()`              |
| [**Pinnable Topbar**](Feature-Pinnable-Topbar)                  | Pin the navigation bar to stay visible while scrolling                       | `EnablePinnableTopbar()`                |
| [**Pinnable Filter Bar**](Feature-Pinnable-Filter-Bar)          | Pin the operation filter box to stay visible while scrolling                 | `EnableFilter(pinnable: true)`          |
| [**Back to Top**](Feature-Back-To-Top)                          | Quick scroll-to-top button for easy navigation                               | `ShowBackToTopButton()`                 |
| [**Expand/Collapse All**](Feature-Expand-Collapse)              | Bulk controls to expand or collapse all operations at once                   | `EnableExpandOrCollapseAllOperations()` |

### Enable All Features

Enable all advanced features with a single method:

```csharp
app.UseSwaggerUI(Theme.Dark, options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");
    options.EnableAllAdvancedOptions(); // Includes theme switcher
});
```

### Enable Individually

Or enable specific features as needed:

```csharp
app.UseSwaggerUI(Theme.Dark, options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");

    // Enable only the features you want
    options.EnableThemeSwitcher();
    options.EnablePinnableTopbar();
    options.ShowBackToTopButton();
    options.EnableStickyOperations();
    options.EnableExpandOrCollapseAllOperations();

    // Opt-in only - not included in EnableAllAdvancedOptions()
    options.EnableFilter(pinnable: true);
});
```

📖 **[Learn more about Advanced Options →](Advanced-Options)**

## Customization

Fine-tune your theme's appearance using CSS variables for precise control over colors, icons, and more.

### Quick Example

Override specific CSS variables to customize any theme:

```css
:root {
  --topbar-background: #1a1a2e;
  --topbar-text-color: #eaeaea;
  --operation-get-background: #28a745;
  --operation-post-background: #007bff;
}
```

📖 **[View complete CSS Variables Reference →](CSS-Variables)**

## Extensions

Beyond theming, the separate **Extensions** packages (`AspNetCore.SwaggerUI.Extensions` for Swashbuckle, `NSwag.AspNetCore.Extensions` for NSwag) add functional capabilities to your OpenAPI document generation - independent of the theming library.

| Feature                                | Description                                                 | Enable Method                  |
| --------------------------------------- | ------------------------------------------------------------ | -------------------------------- |
| [**API Counter**](Feature-API-Counter) | Automatically appends operation counts to tag descriptions   | `AppendOperationCountToTags()` |

**Quick Example:**

```csharp
builder.Services.AddSwaggerGen(c => c.AppendOperationCountToTags());     // Swashbuckle
// or
builder.Services.AddOpenApiDocument(c => c.AppendOperationCountToTags()); // NSwag
```

📖 **[Learn more about API Counter →](Feature-API-Counter)**

## Combining Features

All features work together seamlessly. Here are common combinations:

### Example 1: Predefined Theme + All Features

```csharp
app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableAllAdvancedOptions();
});
```

### Example 2: Custom Theme + Selective Features

```csharp
app.UseSwaggerUI(CustomTheme.MyTheme, options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");
    options.EnablePinnableTopbar();
    options.ShowBackToTopButton();
});
```

### Example 3: Full Customization

```csharp
app.UseSwaggerUI(CustomTheme.Brand, options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1");
    options.DocumentTitle = "My Company API Documentation";
    options.RoutePrefix = string.Empty;

    // All advanced features
    options.EnableAllAdvancedOptions();
});
```

## Feature Compatibility

Understanding which features work together:

| Feature Category                            | Works With Predefined Themes | Works With Custom Themes | Works With Standalone Themes | Works With CSS Variables |
| ------------------------------------------- | ---------------------------- | ------------------------ | ---------------------------- | ------------------------ |
| **Dynamic Theme Switcher**                  | ✅ Yes                       | ✅ Yes                   | ❌ No³                       | ✅ Yes                   |
| **Custom Themes** (Inline/Embedded/Classes) | ❌ No¹                       | ✅ Yes                   | ❌ No¹                       | ✅ Yes                   |
| **Predefined Themes**                       | N/A                          | ❌ No¹                   | ❌ No¹                       | ✅ Yes                   |
| **Standalone Themes**                       | ❌ No¹                       | ❌ No¹                   | N/A                          | ⚠️ Manual²               |
| **UI Enhancements**                         | ✅ Yes                       | ✅ Yes                   | ❌ No³                       | ✅ Yes                   |
| **CSS Variables**                           | ✅ Yes                       | ✅ Yes                   | ⚠️ Manual²                   | N/A                      |

**Notes:**

1. Only one theme method can be active at a time. Choose either predefined, custom, or standalone.
2. Standalone themes require manual integration of variables and features.
3. UI enhancements and theme switcher require JavaScript, which standalone themes don't include by default.

### Recommended Combinations

✅ **Best Practices:**

- Predefined theme + UI enhancements + CSS variable overrides
- Custom theme (Embedded/Classes) + UI enhancements + CSS variables + theme switcher
- Inline CSS for quick prototyping, then migrate to Embedded Files for production

❌ **Avoid:**

- Using `InjectStylesheet()` to override theme CSS (breaks theming system)
- Standalone themes with UI enhancements or theme switcher (features won't work)

## Next Steps

Choose your path based on what you want to accomplish:

### I want to...

**...apply a theme quickly**

1. Choose a [predefined theme](Predefined-Themes)
2. Follow the [Getting Started guide](Getting-Started)
3. Apply it: `app.UseSwaggerUI(Theme.Dark);`

**...create a branded theme**

1. Review [Custom Themes overview](Custom-Themes)
2. Choose the [Embedded Files method](Method-Embedded-Files) or [Theme Classes method](Method-Theme-Classes)
3. Check the [CSS Variables reference](CSS-Variables)

**...add interactive features**

1. Pick your theme (predefined or custom)
2. Review [Advanced Options](Advanced-Options)
3. Enable with `options.EnableAllAdvancedOptions()`

**...fine-tune colors and spacing**

1. Start with a base theme
2. Check [CSS Variables reference](CSS-Variables)
3. Override specific variables in your CSS

**...build something completely custom**

1. Review the [Standalone Themes method](Method-Standalone-Themes)
2. Study the [CSS Variables structure](CSS-Variables)
3. Build from scratch with complete freedom

## Need Help?

- **Questions?** Check the [Getting Started guide](Getting-Started)
- **Found a bug?** [Report it on GitHub](https://github.com/teociaps/SwaggerUI.Themes/issues)
- **Feature ideas?** We'd love to hear them!
- **Examples?** Explore the [sample projects](https://github.com/teociaps/SwaggerUI.Themes/tree/main/samples)

Happy theming! 🎨
