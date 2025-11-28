# Migration Guide: v2.x → v3.0

This guide helps you migrate from SwaggerUI.Themes v2.x to v3.0.

## Contents

- [Breaking Changes Overview](#️-breaking-changes-overview)
- [API Changes](#api-changes)
- [Migration Steps](#migration-steps)
  - [Step 1: Update Built-in Themes](#step-1-update-built-in-themes)
  - [Step 2: Update Custom Theme Classes](#step-2-update-custom-theme-classes)
  - [Step 3: Handle legacy filename prefixes (`classic.` / `modern.`)](#step-3-handle-legacy-filename-prefixes-classic--modern)
  - [Step 4: Test Your Application](#step-4-test-your-application)
- [Automated Find & Replace](#automated-find--replace)
- [What Changed and Why](#what-changed-and-why)
  - [1. Unified Theme System](#1-unified-theme-system)
  - [2. Clearer Naming](#2-clearer-naming)
  - [3. Removed Classic Styles](#3-removed-classic-styles)
- [New Features in v3.0](#-new-features-in-v30)
  - [Standalone Themes](#1-standalone-themes)
  - [Minification Control](#2-minification-control)
  - [All Features on All Themes](#3-all-features-on-all-themes)
  - [Dynamic Theme Switcher](#4-dynamic-theme-switcher)
  - [Nested Folder Structure](#5-nested-swaggerthemes-folders)
- [Migration Checklist](#migration-checklist)
- [Common Migration Issues](#common-migration-issues)
- [Before & After Examples](#before--after-examples)
- [Need Help?](#need-help)
- [Next Steps](#next-steps)

## ⚠️ Breaking Changes Overview

Version 3.0 introduces **significant API changes** that require code modifications:

| Change                   | Impact                                          | Effort                                                                                                            |
| ------------------------ | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `Style` → `Theme` rename | **High** - All code must be updated             | Low - Simple find/replace                                                                                         |
| Unified theme system     | **Medium** - No more classic/modern distinction | Low - Automatic upgrade; embedded files with `classic.`/`modern.` prefixes are normalized to the new theme system |
| Standalone themes        | **Low** - New optional feature                  | Low - Opt-in; simple find/rename with new `standalone.` prefix                                                    |
| `useMinified` parameter  | **Low** - New optional parameter                | None - Has default (true for predefined themes and false for custom ones)                                         |

## API Changes

### Complete Rename: Style → Theme

All `Style` and `ModernStyle` references have been unified under `Theme`.

| Old API (v2.x)           | New API (v3.0)     |
| ------------------------ | ------------------ |
| `Style.Dark`             | `Theme.Dark`       |
| `Style.Light`            | `Theme.Light`      |
| `Style.Forest`           | `Theme.Forest`     |
| `Style.DeepSea`          | `Theme.DeepSea`    |
| `Style.Desert`           | `Theme.Desert`     |
| `ModernStyle.Dark`       | `Theme.Dark`       |
| `ModernStyle.Light`      | `Theme.Light`      |
| `ModernStyle.Forest`     | `Theme.Forest`     |
| `ModernStyle.DeepSea`    | `Theme.DeepSea`    |
| `ModernStyle.Desert`     | `Theme.Desert`     |
| `ModernStyle.Futuristic` | `Theme.Futuristic` |
| `BaseStyle`              | `BaseTheme`        |
| `new Style("...")`       | `new Theme("...")` |

## Migration Steps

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

### Step 3: Handle legacy filename prefixes (`classic.` / `modern.`)

If your project used CSS filenames prefixed with `classic.` or `modern.` (for example `classic.corporate.css`), v3.0 normalizes those to the new unified theme system (modern semantics). Take these steps to avoid surprises:

- Audit your `SwaggerThemes` embedded resources for files that include `classic.` or `modern.` prefixes.
- Decide whether each prefixed file should continue behaving as a regular (feature-enabled) theme, or should be retained as a standalone-like variant.
- If you want to preserve standalone semantics explicitly, rename files to use the `standalone.` prefix (for example `standalone.corporate.css`) and update any references.
- If you want the file to become a regular theme (feature-enabled in v3), either remove the prefix and ensure it is referenced as a feature-enabled theme, or keep the name but verify behavior after migration.

Migration tip: run a quick search for `classic.` and `modern.` in your repository to find candidates to review. Renaming to `standalone.` removes ambiguity.

### Step 4: Test Your Application

1. Build your project
2. Run your application
3. Navigate to your Swagger UI page
4. Verify the theme appears correctly
5. Test advanced features (if enabled)

**That's it!** ✅

## Automated Find & Replace

Use your IDE's find-and-replace feature for quick migration:

| Find                | Replace      | Regex |
| ------------------- | ------------ | ----- |
| `Style\.`           | `Theme.`     | No    |
| `ModernStyle\.`     | `Theme.`     | No    |
| `: Style`           | `: Theme`    | No    |
| `: ModernStyle`     | `: Theme`    | No    |
| `BaseStyle`         | `BaseTheme`  | No    |
| `new Style\(`       | `new Theme(` | Yes   |
| `new ModernStyle\(` | `new Theme(` | Yes   |

**Scope:** Entire solution

## What Changed and Why

### 1. Unified Theme System

**What happened:**

- Removed distinction between "classic" and "modern" themes ("classic." and "modern." prefixes' behavior)
- All themes are now based on the enhanced modern implementation
- Removed legacy classic CSS files

**Why:**

- ✅ Simpler API - one `Theme` class instead of multiple
- ✅ Better UX - everyone gets enhanced features
- ✅ Smaller package - fewer embedded files
- ✅ Easier maintenance - less code duplication

**Impact on you:**

- All themes now support advanced features (when enabled)
- No visual changes - themes look the same, but all modernized
- Better performance with optimized CSS

**Migration note:** Projects that used CSS filenames with `classic.` or `modern.` prefixes (for example `classic.corporate.css`) will be normalized to the modern implementation in v3.0. Files that were unprefixed in v2.x and were effectively used as standalone variants will be treated as regular in v3.0 — we recommend you verify those files and, if desired, rename them to include the `standalone.` prefix (for example `standalone.corporate.css`) to make their intent explicit.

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

## 🚀 New Features in v3.0

After migrating, you can take advantage of optimized features and new capabilities:

### 1. Standalone Themes

Create completely independent themes without dependencies:

```csharp
// New in v3.0
app.UseSwaggerUI(assembly, "standalone.custom.css");
```

📖 **[Learn more about Standalone Themes →](Method-Standalone-Themes)**

**Migration behavior:** In v2.x some CSS files without `classic.` or `modern.` prefixes were effectively treated like standalone themes. During migration to v3.0 those unprefixed files will retain standalone-like semantics. To avoid ambiguity, either:

- Rename them to include the `standalone.` prefix (for example `standalone.corporate.css`) and update any references, or
- Explicitly verify your embedded resources and update references to the files you intend to be regular (feature-enabled) themes.

Manual verification is recommended so you can decide whether a theme should be a regular (feature-enabled) theme or an explicit standalone variant.

#### 1.1. Coexist Regular and Standalone Themes

Same-name themes can now coexist with improved filename matching:

```
SwaggerThemes/
├── corporate.css              ← Regular version
└── standalone.corporate.css   ← Standalone version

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

📖 **[Learn more about Standalone VS Regular Variants →](Method-Standalone-Themes#standalone-vs-regular-theme-variants)**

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

📖 **[Learn more about minification →](Custom-Themes#quick-comparison)**

### 3. All Features on All Themes

Advanced features are no longer restricted to "modern" themes:

```csharp
// Now works with ANY theme
app.UseSwaggerUI(Theme.Forest, options =>
{
    options.EnableAllAdvancedOptions();
});
```

📖 **[Learn more about features compatibility →](Features#feature-compatibility)**

### 4. Dynamic Theme Switcher

Runtime theme switching with automatic theme discovery:

**New in v3.0:**

```csharp
// Enable theme switcher
app.UseSwaggerUI(Theme.Dark, options =>
{
    options.EnableThemeSwitcher();
});

// Automatically discovers themes
// Users can switch themes without page reload
```

**Features:**

- ✅ Automatic theme discovery from `SwaggerThemes` folder or custom theme classes
- ✅ Persists user preference
- ✅ No page reload required to change the theme
- ✅ Works with predefined and custom themes
- ✅ Customizable which themes to show or to exclude from the available list

**Benefits:**

- Let users choose their preferred theme
- Better accessibility (light/dark mode preferences)

**Comparison:**

| Feature         | v2.x                                | v3.0                                  |
| --------------- | ----------------------------------- | ------------------------------------- |
| Theme Switching | Server-side only (requires restart) | ✅ Runtime switching with persistence |

📖 **[Learn more about Dynamic Theme Switcher →](Feature-Dynamic-Theme-Switcher)**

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

📖 **[Learn more about nested folder structure →](Custom-Themes#nested-folder-structure)**

## Migration Checklist

Use this checklist to ensure complete migration:

- [ ] Update all `Style.*` to `Theme.*`
- [ ] Update all `ModernStyle.*` to `Theme.*`
- [ ] Update custom theme base classes
- [ ] Update method parameters (`BaseStyle` → `BaseTheme`)
- [ ] Remove "classic." and "modern." prefixes from CSS filenames (optional)
- [ ] Review CSS filenames: add `standalone.` prefix to files that should remain standalone, and verify any unprefixed files that may have been treated as standalone in v2.x
- [ ] Build and test application
- [ ] Verify themes render correctly
- [ ] Test advanced features (if used)
- [ ] Update team documentation
- [ ] Update code comments

## Common Migration Issues

### Issue: Namespace not found

**Error:**

```
The type or namespace name 'Style' (or ModernStyle) could not be found
```

**Solution:**
Make sure you have updated the old names to the new "Theme" naming and the correct using statement:

```csharp
using AspNetCore.Swagger.Themes;
```

### Issue: Themes not loading

**Problem:** Theme doesn't appear after migration

**Solution:**

1. Clear browser cache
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
    options.EnablePinnableTopbar();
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
