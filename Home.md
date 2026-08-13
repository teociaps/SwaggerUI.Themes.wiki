<p>
  <img align="left" width="64" height="64" src="https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/build/icon.png" alt="ico">
</p>

# &nbsp;Swagger UI Themes for ASP.NET Core

**SwaggerUI.Themes** elevates your API documentation with stunning themes and advanced customization.

<img width="800" src="https://raw.githubusercontent.com/teociaps/SwaggerUI.Themes/refs/heads/main/assets/swaggerui-themes-demo.gif" alt="SwaggerUI.Themes Demo">

_Note: GIF framerate is limited. Actual transitions are buttery smooth!_

Compatible with _Swashbuckle_ and _NSwag_, this library integrates effortlessly to transform usability and style—no hassle, just great results!

> [!WARNING]
> **Version 3.x Breaking Changes**
>
> Upgrading from v2.x? Please review the **[Migration Guide](Migration-v3)** for important API changes.

> [!NOTE]
> This documentation reflects **SwaggerUI.Themes v3.x**. For older versions, see the [Migration Guides](Migration-Guide).

## Quick Start

```csharp
using AspNetCore.Swagger.Themes;

// Apply a theme - that's it!
app.UseSwaggerUI(Theme.Dark);    // Swashbuckle

app.UseSwaggerUi(Theme.Dark);    // NSwag
```

**[View full getting started guide →](Getting-Started)**

## Why SwaggerUI.Themes?

🎨 **Ready-Made Themes** - Professional themes ready to use out of the box  
🎯 **Zero Configuration** - Works out of the box with sensible defaults  
🔥 **Runtime Theme Switching** - Let users choose themes dynamically  
🔧 **Fully Customizable** - CSS variables, custom themes, and standalone themes  
⚡ **Performance-Optimized** - Minified cached resources by default

**[Explore all features →](Features)**

## Documentation

**Getting Started:**

- [Installation & Setup](Getting-Started) - Quick start guide

**Theming:**

- [Predefined Themes](Predefined-Themes) - Browse built-in themes
- [Custom Themes](Custom-Themes) - Create your own
- [CSS Variables](CSS-Variables) - Fine-tune appearance

**Advanced:**

- [Advanced Options](Advanced-Options) - UI enhancements and features
- [Features Overview](Features) - Complete capabilities reference
- [Migration Guides](Migration-Guide) - Upgrade from older versions

**Extensions:**

- [API Counter](Feature-API-Counter) - Append operation counts to tag descriptions, via the separate `AspNetCore.SwaggerUI.Extensions` / `NSwag.AspNetCore.Extensions` packages

## Community & Support

- 💬 **Questions?** Open an [issue on GitHub](https://github.com/teociaps/SwaggerUI.Themes/issues)
- 🐞 **Found a bug?** Please [report it](https://github.com/teociaps/SwaggerUI.Themes/issues/new?template=bug-report.yml)
- 💡 **Feature ideas?** Share it [here](https://github.com/teociaps/SwaggerUI.Themes/issues/new?template=feature-request.yml)
