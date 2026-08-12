Enhance your Swagger UI with powerful interactive features that improve navigation and user experience.
The library provides several advanced features to enhance the Swagger UI experience.

| Feature                                                         | Description                                                                                                                              |
| :-------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| [**Dynamic Theme Switcher**](Feature-Dynamic-Theme-Switcher) 🔥 | Enables runtime theme switching with auto-discovery and remembers user selection.                                                        |
| [**Sticky Operations**](Feature-Sticky-Operations)              | Keeps the operation summary (GET, POST, etc.) sticky at the top of the screen while scrolling through long parameter lists or responses. |
| [**Pinnable Topbar**](Feature-Pinnable-Topbar)                  | Allows the top navigation bar to be pinned so it stays visible while scrolling.                                                          |
| [**Pinnable Filter Bar**](Feature-Pinnable-Filter-Bar)          | Allows the operation filter box to be pinned so it stays visible while scrolling.                                                         |
| [**Back To Top**](Feature-Back-To-Top)                          | Adds a button to quickly scroll back to the top of the page.                                                                             |
| [**Expand/Collapse All**](Feature-Expand-Collapse)              | Adds buttons to expand or collapse all operations at once.                                                                               |

Please refer to the individual pages for detailed configuration and usage instructions.

## Quick Start

### Enable All Features

Enable all advanced features with a single method:

```csharp
app.UseSwaggerUI(Theme.Dark, options =>
{
    // Enable all advanced options including theme switcher
    options.EnableAllAdvancedOptions();
});
```

### Enable Individually

Or enable specific features as needed:

```csharp
app.UseSwaggerUI(Theme.Dark, options =>
{
    // Enable only the features you want
    options.EnableThemeSwitcher();
    options.EnableStickyOperations();
    options.EnablePinnableTopbar();
    options.ShowBackToTopButton();
    options.EnableExpandOrCollapseAllOperations();

    // Opt-in only - not included in EnableAllAdvancedOptions()
    options.EnableFilter(pinnable: true);
});
```

---

**[← Back to Features Overview](Features)**
