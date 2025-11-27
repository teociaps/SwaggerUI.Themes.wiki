# Migration Guide: v1.x → v2.0

This guide helps you migrate from SwaggerUI.Themes v1.x to v2.0.

## Contents

- [Breaking Changes](#️-breaking-changes)
- [Migration Steps](#migration-steps)
  - [Step 1: Replace `NoJsModernStyle` with `ModernStyle`](#step-1-replace-nojsmodernstyle-with-modernstyle)
  - [Step 2: Enable JavaScript Features (if needed)](#step-2-enable-javascript-features-if-needed)
- [Default Behavior Change](#default-behavior-change)
- [Migration Checklist](#migration-checklist)
- [Complete Example](#complete-example)
- [Upgrading to v3.0?](#upgrading-to-v30)
- [Need Help?](#need-help)

## ⚠️ Breaking Changes

### Removal of `NoJsModernStyle`

**What Changed:**

The `NoJsModernStyle` class has been **deprecated and removed**. Its functionality has been merged into `ModernStyle`.

**Why:**

- Simplified API - one less class to remember
- More flexible - features are opt-in via advanced options
- Better defaults - JavaScript features disabled by default

## Migration Steps

### Step 1: Replace `NoJsModernStyle` with `ModernStyle`

```csharp
// ❌ Before (v1.x)
app.UseSwaggerUI(NoJsModernStyle.Dark);

// ✅ After (v2.0)
app.UseSwaggerUI(ModernStyle.Dark);
```

### Step 2: Enable JavaScript Features (if needed)

If you want JavaScript features, enable them explicitly:

```csharp
// ✅ v2.0 - Enable features as needed
app.UseSwaggerUI(ModernStyle.Dark, options =>
{
    options.EnablePinnableTopbar();
    options.ShowBackToTopButton();
    options.EnableStickyOperations();
    options.EnableExpandOrCollapseAllOperations();

    // Or enable all at once:
    // options.EnableAllAdvancedOptions();
});
```

## Default Behavior Change

| Class             | v1.x Behavior          | v2.0 Behavior                   |
| ----------------- | ---------------------- | ------------------------------- |
| `ModernStyle`     | ✅ JavaScript enabled  | ❌ JavaScript disabled (opt-in) |
| `NoJsModernStyle` | ❌ JavaScript disabled | ⛔ Removed - use `ModernStyle`  |

> [!NOTE]
> In v2.0, `ModernStyle` defaults to **no JavaScript** unless you explicitly enable features.

## Migration Checklist

- [ ] Find all uses of `NoJsModernStyle`
- [ ] Replace with `ModernStyle`
- [ ] If you need JavaScript features, enable them via options
- [ ] Test your application
- [ ] Verify themes render correctly

## Complete Example

### Before (v1.x)

```csharp
using AspNetCore.Swagger.Themes;

// Without JavaScript
app.UseSwaggerUI(NoJsModernStyle.Dark);

// With JavaScript
app.UseSwaggerUI(ModernStyle.Dark);
```

### After (v2.0)

```csharp
using AspNetCore.Swagger.Themes;

// Without JavaScript (same as v1.x NoJsModernStyle)
app.UseSwaggerUI(ModernStyle.Dark);

// With JavaScript (explicitly enabled)
app.UseSwaggerUI(ModernStyle.Dark, options =>
{
    options.EnableAllAdvancedOptions();
});
```

## Upgrading to v3.0?

If you're migrating from v1.x directly to v3.0, you'll also need to apply the v3.0 changes:

- **[v2.x → v3.0 Migration Guide](Migration-v3)**

## Need Help?

- Check the [Getting Started](Getting-Started) guide
- Open an [issue on GitHub](https://github.com/teociaps/SwaggerUI.Themes/issues)
- Review the [Advanced Options](Advanced-Options) documentation

---

**Migration complete!** Your application is now running v2.0. ✅
