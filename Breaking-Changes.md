This section highlights key breaking changes introduced in major version updates of the library. Be sure to review these carefully when upgrading to ensure smooth transitions and avoid unexpected behavior.


## Version 1.0.0 → 2.0.0

### Removal of `NoJsModernStyle`

- **What Changed**:

  - The `NoJsModernStyle` class has been deprecated and is **no longer available**. Its functionality has been incorporated into the `ModernStyle` class.

- **New Behavior**:

  - `ModernStyle` now defaults to _excluding_ JavaScript features.

  - To enable JavaScript-based enhancements, you must explicitly configure them using [Advanced Options](Advanced-Options#modern-themes-only-features).

- **Migration Guide**:

  - Replace occurrences of `NoJsModernStyle` with `ModernStyle`.

  - Use [Advanced Options](Advanced-Options#enable-all-advanced-options-simultaneously) to enable JavaScript-based features if needed.

<hr>

## Version 0.x.x → 1.0.0

### Namespace Update

- **What Changed**:

  - The namespace for pre-defined styles has been updated to align with the broader library structure.

    | **Old Namespace**             | **New Namespace**           |
    | ----------------------------- | --------------------------- |
    | `AspNetCore.SwaggerUI.Themes` | `AspNetCore.Swagger.Themes` |

- **Migration Guide**:

  - Update all references to use the new namespace to maintain compatibility with version 1.0.0 and beyond.
