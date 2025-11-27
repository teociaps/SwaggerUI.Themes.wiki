Create your own unique Swagger UI themes with full control over styling and behavior. Choose from multiple approaches based on your needs.

> [!TIP] > **Recommended:** [Theme Classes](Method-Theme-Classes) offer the best experience with type-safety, auto-discovery, and full feature support.

## Customization Methods

SwaggerUI.Themes offers four ways to customize your Swagger UI (from most to least powerful):

| Method                                            | Complexity | Features                   | Use Case                     |
| :------------------------------------------------ | :--------- | :------------------------- | :--------------------------- |
| [**Theme Classes**](Method-Theme-Classes) ⭐      | Moderate   | Full power, type-safe      | Production custom themes     |
| [**Embedded Files**](Method-Embedded-Files)       | Moderate   | CSS variables, inheritance | Custom branded themes        |
| [**Standalone Themes**](Method-Standalone-Themes) | Advanced   | Complete independence      | Unique, from-scratch designs |
| [**Inline CSS**](Method-Inline-CSS)               | Simple     | Basic styling              | Quick tweaks, prototyping    |

## Quick Comparison

| Feature                  | Theme Class           | Embedded File           | Standalone              | Inline      |
| :----------------------- | :-------------------- | :---------------------- | :---------------------- | :---------- |
| **Folder Flexibility**   | ✅ Anywhere           | ❌ `SwaggerThemes` only | ❌ `SwaggerThemes` only | N/A         |
| **No Assembly Required** | ✅ Yes                | ❌ No                   | ❌ No                   | ✅ Yes      |
| **CSS Variables**        | ✅ Yes                | ✅ Yes                  | ⚠️ Custom only          | ❌ No       |
| **Advanced Options**     | ✅ Yes                | ✅ Yes                  | ❌ No                   | ❌ No       |
| **Theme Switcher**       | ✅ Auto-discovery     | ⚠️ Manual only          | ❌ No                   | ❌ No       |
| **Inherits Base**        | ✅ Yes                | ✅ Yes                  | ❌ No                   | ❌ No       |
| **Type Safety**          | ✅ Yes                | ❌ No                   | ❌ No                   | ❌ No       |
| **Minification**         | ✅ `useMinified` flag | ✅ Manual               | ✅ Manual               | ❌ No       |
| **Full Control**         | ⚠️ Partial            | ⚠️ Partial              | ✅ Complete             | ⚠️ Limited  |
| **Best For**             | Production            | Custom brands           | Unique designs          | Quick tests |

> [!NOTE] > **Minification:** The library does not minify CSS files automatically. You need to create minified versions (`.min.css`) yourself and embed them as resources. Theme Classes provide a `useMinified` flag to easily switch between versions.

## Organizing Your Themes

### Nested Folder Structure

Organize your custom themes in nested folders for better structure and maintainability.

This applies to:

- ✅ [Embedded Files](Method-Embedded-Files)
- ✅ [Theme Classes](Method-Theme-Classes)
- ✅ [Standalone Themes](Method-Standalone-Themes)
- ❌ Inline CSS (no file organization)

**Flat structure:**

```
YourProject/
├── SwaggerThemes/
│   ├── corporate.css
│   ├── minimal.css
│   └── dark-mode.css
└── Program.cs
```

**Nested structure:**

```
YourProject/
├── SwaggerThemes/
│   ├── Brands/
│   │   ├── corporate.css
│   │   └── startup.css
│   ├── Environments/
│   │   ├── development.css
│   │   └── production.css
│   └── Seasonal/
│       ├── winter.css
│       └── summer.css
└── Program.cs
```

**Common organization patterns:**

By Department:

```
SwaggerThemes/
├── Marketing/
│   ├── brand-primary.css
│   └── brand-alternate.css
├── Engineering/
│   └── technical.css
└── Support/
    └── customer-friendly.css
```

By Environment:

```
SwaggerThemes/
├── Development/
│   └── debug.css
├── Staging/
│   └── testing.css
└── Production/
    └── branded.css
```

By Brand:

```
SwaggerThemes/
├── CompanyA/
│   ├── light.css
│   └── dark.css
└── CompanyB/
    ├── light.css
    └── dark.css
```

**Build Configuration:**

Update your `.csproj` to include nested CSS files:

```xml
<ItemGroup>
  <!-- For flat structure -->
  <EmbeddedResource Include="SwaggerThemes\custom.css" />

  <!-- For nested folders -->
  <EmbeddedResource Include="SwaggerThemes\Custom\my-brand.css" />
</ItemGroup>
```

> [!NOTE]
> File names should be unique across all nested folders.

## Regular vs Standalone Variants

Create both regular and standalone versions of the same theme.

**Why both versions?**

- **Regular themes** - Inherit base styling, work with advanced features and theme switcher
- **Standalone themes** - Complete independence, maximum portability, no JavaScript features

**Naming Convention:**

- Regular: `corporate.css`
- Standalone: `standalone.corporate.css`

**Example structure:**

```
SwaggerThemes/
├── corporate.css              # Regular version (with base inheritance)
├── standalone.corporate.css   # Standalone version (complete CSS)
├── minimal.css
├── standalone.minimal.css
└── dark-mode.css
```

**When to use each:**

Use **Regular themes** when:

- ✅ You want advanced options (sticky operations, pinnable topbar, etc.)
- ✅ You want theme switcher support
- ✅ You want to leverage CSS variables
- ✅ You want smaller file sizes (inherits base theme)

Use **Standalone variants** when:

- ✅ You need complete portability (copy CSS anywhere)
- ✅ You're targeting environments without the library's JavaScript
- ✅ You want absolute control over every style
- ⚠️ You don't need advanced features or theme switcher

**Coexistence:**

Both variants can coexist in the same project:

```csharp
// Use regular theme with full features
app.UseSwaggerUI(assembly, "corporate.css", options =>
{
    options.EnableAllAdvancedOptions();
    options.EnableThemeSwitcher(); // ✅ Works
});

// Use standalone theme (no advanced features)
app.UseSwaggerUI(assembly, "standalone.corporate.css", options =>
{
    // ❌ Advanced options won't work with standalone themes
});
```

Learn more in [Standalone Themes](Method-Standalone-Themes).

## Which Method Should I Use?

### ⭐ Use [Theme Classes](Method-Theme-Classes) when:

- ✅ Building custom branded themes
- ✅ You need CSS variables and advanced features
- ✅ You want organized, maintainable styles
- ✅ You want type-safe, IntelliSense-supported themes
- ✅ You want auto-discovery with theme switcher
- ✅ You don't want to specify the assembly manually
- ✅ You want to place themes anywhere in your project
- ✅ You need minification control with `useMinified` flag
- ✅ You want compile-time checking

### Use [Embedded Files](Method-Embedded-Files) when:

- ✅ Building custom branded themes
- ✅ You need CSS variables and advanced features
- ✅ You want organized, maintainable styles
- ✅ You prefer simpler setup without C# classes

### Use [Standalone Themes](Method-Standalone-Themes) when:

- ✅ You need complete control from scratch
- ✅ Creating radically different designs
- ✅ Replicating existing design systems
- ✅ Exporting themes to non-ASP.NET environments
- ⚠️ You don't need JavaScript features (advanced options, theme switcher)

### Use [Inline CSS](Method-Inline-CSS) when:

- ✅ Prototyping quick style changes
- ✅ Making simple color adjustments
- ✅ Testing ideas before committing

## Additional Resources

- [Features Overview](Features) - See all library capabilities
- [CSS Variables Reference](CSS-Variables) - See all customizable variables
- [Advanced Options](Advanced-Options) - Add interactive features
- [Predefined Themes](Predefined-Themes) - Browse built-in themes

## Need Help?

- Check the [sample projects](https://github.com/teociaps/SwaggerUI.Themes/tree/main/samples) for working examples
- Review [CSS Variables](CSS-Variables) for all customization options
- Open an [issue on GitHub](https://github.com/teociaps/SwaggerUI.Themes/issues) for support
