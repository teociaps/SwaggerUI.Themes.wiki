Welcome to the SwaggerUI.Themes migration guides. This page helps you upgrade between major versions.

## Choose Your Migration Path

Select the guide that matches your current version:

### 📦 Version 2.x → 3.0 (Latest)

**[Migration Guide for v3.0](Migration-v3)**

⚠️ **BREAKING CHANGES** - Version 3.0 introduces significant API changes.

**Key Changes:**

- `Style` → `Theme` API rename
- Unified theme system (no more classic vs modern)
- New standalone themes capability
- `useMinified` parameter added

---

### 📦 Version 1.x → 2.0

**[Migration Guide for v2.0](Migration-v2)**

**⚠️ BREAKING CHANGES:**

- `NoJsModernStyle` class removed

---

### 📦 Version 0.x → 1.0 (Initial)

**[Migration Guide for v1.0](Migration-v1)**

**⚠️ BREAKING CHANGES:**

- Namespace update

## Quick Version Check

Not sure which version you're using? Check your `.csproj` file:

```xml
<PackageReference Include="AspNetCore.SwaggerUI.Themes" Version="?.?.?" />
<!-- or -->
<PackageReference Include="NSwag.AspNetCore.Themes" Version="?.?.?" />
```

## Need Help?

- **Questions?** Open an [issue on GitHub](https://github.com/teociaps/SwaggerUI.Themes/issues)
- **Problems?** Check the [troubleshooting guide](Getting-Started#troubleshooting)
- **Examples?** Browse the [sample projects](https://github.com/teociaps/SwaggerUI.Themes/tree/main/samples)

## What's New?

After migrating, explore the latest features:

- [Predefined Themes](Predefined-Themes) - Beautiful built-in themes
- [Custom Themes](Custom-Themes) - Create your own themes
- [Advanced Options](Advanced-Options) - Enhanced UI features
- [CSS Variables](CSS-Variables) - Fine-tune appearance
