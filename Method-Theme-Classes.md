# Custom Theme Classes

Create theme classes for a type-safe, object-oriented approach with full IDE support.

## Overview

Theme classes are the **recommended way** to create custom themes. They provide the most powerful and flexible approach with compile-time safety, IntelliSense support, auto-discovery for theme switcher, and easy reusability across your application.

> [!TIP]
> **This is the recommended approach** for production applications. Theme Classes offer all features of Embedded Files plus type-safety, flexible folder location, and automatic theme switcher discovery.

## Creating a Custom Theme

```csharp
public class CustomTheme : Theme
{
    protected CustomTheme(string fileName) : base(fileName)
    {
    }

    public static CustomTheme Corporate => new("corporate.css");
    public static CustomTheme Minimal => new("minimal.css");
}
```

## File Structure

Unlike [Embedded Files](Method-Embedded-Files) which require the `SwaggerThemes` folder, Theme Classes can be placed **anywhere** in your project. The only requirement is that the CSS file must be in the same folder as your theme class.

**Example - Custom location:**

```
YourProject/
├── Themes/               ← Any folder name works!
│   ├── CustomTheme.cs
│   ├── corporate.css
│   ├── corporate.min.css
│   ├── minimal.css
│   └── minimal.min.css
└── Program.cs
```

> [!TIP]
> **Key advantage over Embedded Files:** You don't need to specify the assembly when using Theme Classes - the library automatically resolves it from the class. You also have complete freedom over folder naming and location.

## Organizing Themes in Subfolders

Organize your themes in nested subfolders for better structure and maintainability.

> [!TIP]
> See [Custom Themes - Organizing Your Themes](Custom-Themes#organizing-your-themes) for complete folder structure patterns, build configuration, and best practices.

## Usage

```csharp
// Simple usage
app.UseSwaggerUI(CustomTheme.Corporate, options => { });

// With advanced options
app.UseSwaggerUI(CustomTheme.Minimal, options =>
{
    options.EnableAllAdvancedOptions();
});
```

## Benefits

✅ **No assembly required** - Unlike Embedded Files, no need to pass `Assembly.GetExecutingAssembly()`  
✅ **Flexible location** - Place themes anywhere, not limited to `SwaggerThemes` folder  
✅ **Type-safe** - Compile-time checking prevents typos  
✅ **IntelliSense support** - Auto-completion in IDE  
✅ **Reusable** - Define once, use anywhere in your application  
✅ **All features available** - Advanced options, CSS variables, theme switcher  
✅ **Organized** - Clean, structured project layout  
✅ **Refactoring-friendly** - Rename safely with IDE tools

## Controlling Minification

Theme Classes provide a `useMinified` parameter to easily switch between development and minified CSS files.

> [!NOTE]
> The library does **not** automatically minify your CSS files. You need to create both `.css` and `.min.css` versions yourself and embed them as resources.

Use the `useMinified` parameter to control which CSS file is loaded:

```csharp
public class CustomTheme : Theme
{
    // Always use minified for a better performance
    public CustomTheme() : base("my-theme.css", useMinified: true)
    {
    }

    // For development (no minification)
    public static CustomTheme Dev => new CustomTheme("my-theme.css", useMinified: false);
}
```

### How Minification Works

```csharp
// These load my-theme.min.css:
new CustomTheme("my-theme.css", useMinified: true)
new CustomTheme("my-theme.min.css", useMinified: true)

// These load my-theme.css:
new CustomTheme("my-theme.css", useMinified: false)
new CustomTheme("my-theme.min.css", useMinified: false)
```

> [!NOTE]
> The constructor automatically handles `.min.css` - just pass your base filename!

### Environment-Based Minification

```csharp
public class SmartTheme : Theme
{
    public SmartTheme()
        : base("my-theme.css", useMinified: !Debugger.IsAttached)
    {
        // Uses .css when debugging, .min.css in production
    }
}
```

### Configuration-Based Minification

```csharp
public class ProductionTheme : Theme
{
    public ProductionTheme(IConfiguration config)
        : base("my-theme.css", useMinified: config.GetValue<bool>("UseMinifiedAssets"))
    {
    }
}
```

> [!IMPORTANT]
> **Remember to generate and embed both `.css` and `.min.css` files** when using minification. Only one version will be loaded based on the `useMinified` flag.

## Example Theme Definitions

### Simple Theme Collection

```csharp
public class CompanyThemes : Theme
{
    protected CompanyThemes(string fileName) : base(fileName)
    {
    }

    public static CompanyThemes Light => new("light.css");
    public static CompanyThemes Dark => new("dark.css");
    public static CompanyThemes HighContrast => new("high-contrast.css");
}
```

### Advanced Theme with Variants

```csharp
public class BrandTheme : Theme
{
    private BrandTheme(string fileName, bool useMinified = true)
        : base(fileName, useMinified)
    {
    }

    // Production variants (minified)
    public static BrandTheme Primary => new("brand-primary.css");
    public static BrandTheme Secondary => new("brand-secondary.css");

    // Development variants (non-minified)
    public static BrandTheme PrimaryDev => new("brand-primary.css", useMinified: false);
    public static BrandTheme SecondaryDev => new("brand-secondary.css", useMinified: false);
}
```

### Multi-Environment Theme

```csharp
public class EnvironmentTheme : Theme
{
    private EnvironmentTheme(string fileName, bool useMinified)
        : base(fileName, useMinified)
    {
    }

    public static EnvironmentTheme ForEnvironment(string environment)
    {
        var isDev = environment.Equals("Development", StringComparison.OrdinalIgnoreCase);
        return new EnvironmentTheme($"{environment.ToLower()}.css", useMinified: !isDev);
    }
}

// Usage:
app.UseSwaggerUI(EnvironmentTheme.ForEnvironment(env.EnvironmentName), options => { });
```

## Theme Classes and Dynamic Switcher

Theme classes are automatically discovered by the [Dynamic Theme Switcher](Feature-Dynamic-Theme-Switcher):

**How It Works:**

```csharp
public class CompanyThemes : Theme
{
    protected CompanyThemes(string fileName) : base(fileName) { }

    public static CompanyThemes Corporate => new("corporate.css"); // ✅ Discovered
    public static CompanyThemes Tech => new("tech.css");           // ✅ Discovered
    public static CompanyThemes Minimal => new("minimal.css");     // ✅ Discovered
}

// All static properties are auto-discovered
app.UseSwaggerUI(CompanyThemes.Corporate, options =>
{
    options.EnableThemeSwitcher(); // Shows Corporate, Tech, Minimal
});
```

**Display Names:**
Property names are used as display names:

- `Corporate` → "Corporate"
- `Tech` → "Tech"
- `DarkMode` → "Dark Mode"

**Custom Configuration:**

```csharp
app.UseSwaggerUI(CompanyThemes.Corporate, options =>
{
    options.EnableThemeSwitcher(new ThemeSwitcherOptions()
        .WithThemes(
            CompanyThemes.Corporate,
            CompanyThemes.Tech
        )
        .ExcludeThemes(CompanyThemes.Minimal));
});
```

Learn more about [theme switcher configuration](Feature-Dynamic-Theme-Switcher#configuration-options).

## Build Configuration

Ensure CSS files are embedded in your `.csproj`. The path depends on where you placed your theme class and styles:

```xml
<ItemGroup>
  <!-- If using custom folder (e.g., Themes/Styles/) -->
  <EmbeddedResource Include="Themes\\Styles\\*.css" />

  <!-- If using SwaggerThemes folder -->
  <EmbeddedResource Include="Themes\\SwaggerThemes\\*.css" />

  <!-- For nested folders (recursively include all CSS files) -->
  <EmbeddedResource Include="Themes\\**\\*.css" />
</ItemGroup>
```

> [!TIP]
> See [Custom Themes - Organizing Your Themes](Custom-Themes#organizing-your-themes) for nested folder structure patterns and standalone variant setup.

## Minifying CSS

Use a CSS minifier to generate `.min.css` files:

### Using csso (CLI)

```bash
npm install -g csso-cli
csso corporate.css -o corporate.min.css
```

### Using PostCSS

```bash
npm install -g postcss postcss-cli cssnano
postcss corporate.css -o corporate.min.css --use cssnano
```

### Using Online Tools

- [CSS Minifier](https://cssminifier.com/)
- [CSS Compressor](https://csscompressor.com/)

## Best Practices

### 1. Use Static Properties

```csharp
// Good
public static CustomTheme Corporate => new("corporate.css");

// Avoid
var theme = new CustomTheme("corporate.css");
```

### 2. Organize by Purpose

```csharp
public class AppThemes : Theme
{
    protected AppThemes(string fileName) : base(fileName) { }

    // Customer-facing themes
    public static AppThemes Customer => new("customer.css");

    // Admin panel themes
    public static AppThemes Admin => new("admin.css");

    // Developer documentation themes
    public static AppThemes Docs => new("docs.css");
}
```

### 3. Version Your Themes

```csharp
public class BrandTheme : Theme
{
    protected BrandTheme(string fileName) : base(fileName) { }

    public static BrandTheme V1 => new("brand-v1.css");
    public static BrandTheme V2 => new("brand-v2.css");
    public static BrandTheme Latest => V2;
}
```

### 4. Document Your Themes

```csharp
/// <summary>
/// Official company branding themes for Swagger UI.
/// These themes must match the design system defined in our brand guidelines.
/// </summary>
public class OfficialThemes : Theme
{
    protected OfficialThemes(string fileName) : base(fileName) { }

    /// <summary>
    /// Primary brand theme - use for customer-facing APIs
    /// </summary>
    public static OfficialThemes Primary => new("primary.css");

    /// <summary>
    /// Internal theme - use for internal/admin APIs
    /// </summary>
    public static OfficialThemes Internal => new("internal.css");
}
```

## Next Steps

- [View CSS Variables](CSS-Variables) - Customize your theme styles
- [Enable Advanced Options](Advanced-Options) - Add interactive features
- [Enable Theme Switcher](Feature-Dynamic-Theme-Switcher) - Let users choose themes at runtime
- [Use Embedded Files](Method-Embedded-Files) - Alternative approach with nested folder support
- [Create Standalone Themes](Method-Standalone-Themes) - Full control

---

← [Back to Custom Themes Overview](Custom-Themes)
