# Migration Guide: v2.x → v3.0

This guide helps you migrate from SwaggerUI.Themes v2.x to v3.0.

## ⚠️ Breaking Changes Overview

Version 3.0 introduces **significant API changes** that require code modifications:

| Change | Impact | Effort |
|--------|--------|--------|
| `Style` → `Theme` rename | **High** - All code must be updated | Low - Simple find/replace |
| Unified theme system | **Medium** - No more classic/modern distinction | None - Automatic upgrade |
| Standalone themes | **Low** - New optional feature | None - Opt-in |
| `useMinified` parameter | **Low** - New optional parameter | None - Has default |

**Total Migration Time:** 15-30 minutes for most projects

## API Changes

### Complete Rename: Style → Theme

All `Style` and `ModernStyle` references have been unified under `Theme`.

| Old API (v2.x) | New API (v3.0) |
|----------------|----------------|
| `Style.Dark` | `Theme.Dark` |
| `Style.Light` | `Theme.Light` |
| `Style.Forest` | `Theme.Forest` |
| `Style.DeepSea` | `Theme.DeepSea` |
| `Style.Desert` | `Theme.Desert` |
| `ModernStyle.Dark` | `Theme.Dark` |
| `ModernStyle.Light` | `Theme.Light` |
| `ModernStyle.Forest` | `Theme.Forest` |
| `ModernStyle.DeepSea` | `Theme.DeepSea` |
| `ModernStyle.Desert` | `Theme.Desert` |
| `ModernStyle.Futuristic` | `Theme.Futuristic` |
| `BaseStyle` | `BaseTheme` |
| `new Style("...")` | `new Theme("...")` |

## Quick Migration Guide

### Step 1: Update Built-in Themes

```csharp
// ❌ Before (v2.x)
app.UseSwaggerUI(Style.Dark);
app.UseSwaggerUI(ModernStyle.Dark);

// ✅ After (v3.0)
app.UseSwaggerUI(Theme.Dark);
```

### Step 2: Update Custom Theme Classes

```csharp
// ❌ Before (v2.x)
public class CustomStyle : Style
{
    protected CustomStyle(string fileName) : base(fileName) { }
    public static CustomStyle Custom => new("custom.css");
}

// ✅ After (v3.0)
public class CustomTheme : Theme
{
    protected CustomTheme(string fileName) : base(fileName) { }
    public static CustomTheme Custom => new("custom.css");
}
```

### Step 3: Update Method Signatures

```csharp
// ❌ Before (v2.x)
public void ConfigureStyle(BaseStyle style) { }

// ✅ After (v3.0)
public void ConfigureTheme(BaseTheme theme) { }
```

### Step 4: Test Your Application

1. Build your project
2. Run your application
3. Navigate to your Swagger UI page
4. Verify the theme appears correctly
5. Test advanced features (if enabled)

**That's it!** ✅

## Automated Find & Replace

Use your IDE's find-and-replace feature for quick migration:

| Find | Replace | Regex |
|------|---------|-------|
| `Style\.` | `Theme.` | No |
| `ModernStyle\.` | `Theme.` | No |
| `: Style` | `: Theme` | No |
| `: ModernStyle` | `: Theme` | No |
| `BaseStyle` | `BaseTheme` | No |
| `new Style\(` | `new Theme(` | Yes |
| `new ModernStyle\(` | `new Theme(` | Yes |

**Scope:** Entire solution

## What Changed and Why

### 1. Unified Theme System

**What happened:**
- Removed distinction between "classic" and "modern" themes
- All themes are now based on the enhanced modern implementation
- Removed legacy classic CSS files

**Why:**
- ✅ Simpler API - one `Theme` class instead of multiple
- ✅ Better UX - everyone gets enhanced features
- ✅ Smaller package - fewer embedded files
- ✅ Easier maintenance - less code duplication

**Impact on you:**
- All themes now support advanced features (when enabled)
- No visual changes - themes look the same
- Better performance with optimized CSS

### 2. Clearer Naming

**What happened:**
- `Style` → `Theme` (more accurate terminology)

**Why:**
- ✅ Industry standard - matches WordPress, VS Code, etc.
- ✅ More accurate - themes include CSS + JavaScript, not just styles
- ✅ Better alignment - matches package name "SwaggerUI.Themes"

**Impact on you:**
- Simple find/replace in your code
- More intuitive API for new users

### 3. Removed Classic Styles

**What was removed:**
- ~~`Style` class (classic version)~~
- ~~Classic CSS files (`dark.css`, `light.css`, etc.)~~

**What replaced them:**
- `Theme` class with modern implementation
- All built-in themes are now enhanced versions

**Impact on you:**
- Automatic upgrade to modern features
- No action needed beyond API rename

## New Features in v3.0

After migrating, you can take advantage of new capabilities:

### 1. Standalone Themes

Create completely independent themes without dependencies:

```csharp
// New in v3.0
app.UseSwaggerUI(assembly, "standalone.custom.css");
```

[Learn more about standalone themes](Custom-Themes#standalone-themes)

### 2. Minification Control

Choose between minified and original CSS:

```csharp
// New in v3.0
public class MyTheme : Theme
{
    // Use minified in production, original when debugging
    public MyTheme() : base("my-theme.css", useMinified: !Debugger.IsAttached) { }
}
```

[Learn more about minification](Custom-Themes#controlling-minification)

### 3. All Features on All Themes

Advanced features are no longer restricted to "modern" themes:

```csharp
// Now works with ANY theme
app.UseSwaggerUI(Theme.Forest, options =>
{
    options.EnableAllAdvancedOptions();
});
```

[Explore advanced options](Advanced-Options)

### 4. Dynamic Theme Switcher

Runtime theme switching with automatic theme discovery:

**New in v3.0:**
```csharp
// Enable theme switcher
app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableThemeSwitcher();
});

// Automatically discovers all themes in SwaggerThemes folder
// Users can switch themes without page reload
```

**Features:**
- ✅ Automatic theme discovery from `SwaggerThemes` folder or custom theme classes
- ✅ Persists user preference in localStorage
- ✅ No page reload required to change the theme
- ✅ Works with predefined and custom themes
- ✅ Customizable which themes to show or to exclude from the available list

**Benefits:**
- Let users choose their preferred theme
- Better accessibility (light/dark mode preferences)

**Comparison:**

| Feature | v2.x | v3.0 |
|---------|------|------|
| Theme Switching | Server-side only (requires restart) | ✅ Runtime switching with persistence |

[Learn more about Dynamic Theme Switcher](Feature-Dynamic-Theme-Switcher)

### 5. Nested SwaggerThemes Folders

Better theme organization with subfolder support:

**v2.x - Flat Structure Only:**
```
SwaggerThemes/
├── corporate-main.css
├── corporate-alt.css
├── dev-debug.css
├── prod-branded.css
└── marketing-bold.css  ❌ Hard to organize
```

**v3.0 - Nested Folders Supported:**
```
SwaggerThemes/
├── Corporate/
│   ├── main.css
│   └── alternate.css
├── Development/
│   └── debug.css
├── Production/
│   └── branded.css
└── Marketing/
    └── bold.css  ✅ Well organized
```

**Usage:**
```csharp
// Reference by unique filename
app.UseSwaggerUI(assembly, "main.css", options => { });
```

**Benefits:**
- ✅ Better organization for large projects
- ✅ Logical grouping by team, environment, or brand
- ✅ Easier theme discovery and maintenance
- ✅ Works seamlessly with theme switcher auto-discovery
- ✅ No breaking changes - flat structure still works

**Migration:** 
No action required - existing flat structures continue to work perfectly. Nested folders are opt-in.

**Build Configuration:**
```xml
<ItemGroup>
  <!-- Recursively include all CSS files -->
  <EmbeddedResource Include="SwaggerThemes\**\*.css" />
</ItemGroup>
```

[Learn more about nested folder organization](Method-Embedded-Files#nested-folder-organization)

### 6. Coexist Regular and Standalone Themes

Same-name themes can now coexist with improved filename matching:

**The Problem (v2.x):**
You couldn't have both regular and standalone versions of the same theme:
```
SwaggerThemes/
├── corporate.css
└── standalone.corporate.css

// Searching for "corporate.css" would incorrectly match both ❌
```

**The Solution (v3.0):**
Exact filename matching with `standalone.` prefix handling:
```
SwaggerThemes/
├── corporate.css              ← Regular version
├── standalone.corporate.css   ← Standalone version

// Searching for "corporate.css" matches ONLY "corporate.css" ✅
// Searching for "standalone.corporate.css" matches ONLY "standalone.corporate.css" ✅
```

**Usage:**
```csharp
// Explicitly choose which version
app.UseSwaggerUI(assembly, "corporate.css", options =>
{
    options.EnableAllAdvancedOptions(); // Regular with features
});

app.UseSwaggerUI(assembly, "standalone.corporate.css", options => 
{
    // Standalone - no features, complete independence
});
```

**Benefits:**
- ✅ Maintain both versions in same folder
- ✅ Choose appropriate version per scenario
- ✅ Better organization and flexibility
- ✅ Clear separation via `standalone.` prefix
- ✅ No breaking changes - existing code works unchanged

[Learn more about standalone variants](Method-Standalone-Themes#standalone-vs-regular-theme-variants)

## Migration Checklist

Use this checklist to ensure complete migration:

- [ ] Update all `Style.*` to `Theme.*`
- [ ] Update all `ModernStyle.*` to `Theme.*`
- [ ] Update custom theme base classes
- [ ] Update method parameters (`BaseStyle` → `BaseTheme`)
- [ ] Remove "modern." prefix from CSS filenames (optional)
- [ ] Build and test application
- [ ] Verify themes render correctly
- [ ] Test advanced features (if used)
- [ ] Update team documentation
- [ ] Update code comments

## Common Migration Issues

### Issue: Namespace not found

**Error:**
```
The type or namespace name 'Style' could not be found
```

**Solution:**
Make sure you have the correct using statement:

```csharp
using AspNetCore.Swagger.Themes;
```

### Issue: Themes not loading

**Problem:** Theme doesn't appear after migration

**Solution:**
1. Clear browser cache (Ctrl+Shift+R)
2. Clear local storage in browser DevTools
3. Restart your application
4. Verify CSS files are embedded resources

### Issue: Advanced features not working

**Problem:** Pinnable topbar, back-to-top, etc. not showing

**Solution:**
Make sure you're enabling them:

```csharp
app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableAllAdvancedOptions();
});
```

## Before & After Examples

### Example 1: Basic Usage

```csharp
// ❌ v2.x
using AspNetCore.Swagger.Themes;
app.UseSwaggerUI(Style.Dark);

// ✅ v3.0
using AspNetCore.Swagger.Themes;
app.UseSwaggerUI(Theme.Dark);
```

### Example 2: With Options

```csharp
// ❌ v2.x
app.UseSwaggerUI(ModernStyle.Light, options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "API");
    options.EnablePinnableTopbar();
});

// ✅ v3.0
app.UseSwaggerUI(Theme.Light, options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "API");
    options.EnableAllAdvancedOptions();
});
```

### Example 3: Custom Theme

```csharp
// ❌ v2.x
public class CorporateStyle : ModernStyle
{
    protected CorporateStyle(string fileName) : base(fileName) { }
    public static CorporateStyle Corporate => new("corporate.css");
}
app.UseSwaggerUI(CorporateStyle.Corporate);

// ✅ v3.0
public class CorporateTheme : Theme
{
    protected CorporateTheme(string fileName) : base(fileName) { }
    public static CorporateTheme Corporate => new("corporate.css");
}
app.UseSwaggerUI(CorporateTheme.Corporate);
```

## Need Help?

- **Stuck?** Check the [Getting Started](Getting-Started) guide
- **Questions?** Open an [issue on GitHub](https://github.com/teociaps/SwaggerUI.Themes/issues)
- **Examples?** See [sample projects](https://github.com/teociaps/SwaggerUI.Themes/tree/main/samples)

## Next Steps

After successful migration:

- 🎨 [Explore all themes](Predefined-Themes)
- 🔧 [Create custom themes](Custom-Themes)
- ⚡ [Enable advanced features](Advanced-Options)
- 🎯 [Customize with CSS variables](CSS-Variables)

Welcome to v3.0! 🎉
