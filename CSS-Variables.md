Using the [Custom Styles](Custom-Styles) you can customize the Swagger UI in your ASP.NET Core application by overriding CSS variables.

Below the lists of the CSS variables available for the [Classic](#classic-css-variables) and [Modern](#modern-css-variables) styles, which you can customize for different UI elements.

To apply these variables, simply add them to the `:root` selector in your custom CSS file. You don't need to use all variables—just the ones you want to modify (see the example at the end of each list).

### Legenda

| Placeholder | Value | Examples |
| ----------- | ----- | -------- |
| `<color>`   | A color, which can be solid, semi-transparent or transparent. | `#fff`, `red`, `rgba(136, 170, 212, .50)`, `hsla(0, 0%, 100%, .14)`, `transparent` |
| `<image/svg>` | An image or icon to show. | `data:image/svg+xml;charset=utf-8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24"><path fill="%23aaa" fill-rule="evenodd" d="M10 6 8.59 7.41 13.17 12l-4.58 4.59L10 18l6-6z"/></svg>` |


## Classic CSS Variables

```scss
--body-background-color: <color>;
--swagger-main-color: <color>;
/* Loading */
--loading-container-border-color: <color>;
--loading-container-border-top-color: <color>;
/* Errors container */
--errors-wrapper-background-color: <color>;
--errors-wrapper-border-color: <color>;
--errors-wrapper-errors-color: <color>;
/* Top-bar */
--topbar-background-color: <color>;
--topbar-select-border-color: <color>;
--topbar-select-label-color: <color>;
--topbar-download-url-button-background-color: <color>;
--topbar-download-url-button-color: <color>;
/* Info-box */
--swagger-info-link: <color>;
--swagger-info-link-hover: <color>;
--api-version-background-color: <color>;
--api-version-stamp-background-color: <color>;
--api-version-color: <color>;
/* Authorize Section/Modal */
--scheme-container-background-color: <color>;
--scheme-container-box-shadow-color: <color>;
--auth-container-border-bottom-color: <color>;
--auth-container-background-color: <color>;
--auth-container-errors-color: <color>;
--btn-authorize-background-color: <color>;
--btn-authorize-border-color: <color>;
--btn-authorize-font-color: <color>;
--btn-authorize-svg-fill-color: <color>;
/* Operations */
--opblock-tag-background-color-hover: <color>;
--opblock-tag-pinned-background-color-hover: <color>;
--opblock-tag-border-bottom-color: <color>;
--opblock-border-color: <color>;
--opblock-shadow-color: <color>;
--opblock-tabheader-underline-color: <color>;
--opblock-summary-svg-icons-color: <color>;
--opblock-summary-border-bottom-color: <color>;
--opblock-section-header-background-color: <color>;
--opblock-section-header-shadow-color: <color>;
--opblock-summary-method-background-color: <color>;
--opblock-summary-method-color: <color>;
--opblock-summary-method-shadow-color: <color>;
/*POST*/
--opblock-post-background-color: <color>;
--opblock-post-method-color: <color>;
--opblock-post-border-color: <color>;
/*PUT*/
--opblock-put-background-color: <color>;
--opblock-put-method-color: <color>;
--opblock-put-border-color: <color>;
/*DELETE*/
--opblock-delete-background-color: <color>;
--opblock-delete-method-color: <color>;
--opblock-delete-border-color: <color>;
/*GET*/
--opblock-get-background-color: <color>;
--opblock-get-method-color: <color>;
--opblock-get-border-color: <color>;
/*PATCH*/
--opblock-patch-background-color: <color>;
--opblock-patch-method-color: <color>;
--opblock-patch-border-color: <color>;
/*HEAD*/
--opblock-head-background-color: <color>;
--opblock-head-method-color: <color>;
--opblock-head-border-color: <color>;
/*OPTIONS*/
--opblock-options-background-color: <color>;
--opblock-options-method-color: <color>;
--opblock-options-border-color: <color>;
/*Deprecated*/
--opblock-deprecated-background-color: <color>;
--opblock-deprecated-method-color: <color>;
--opblock-deprecated-border-color: <color>;
/* Tabs */
--swagger-tabs-divider-color: <color>;
/* Other of operations */
--response-undocumented-color: <color>;
--response-control-media-type-color: <color>;
--opblock-pre-microlight-background-color: <color>;
--opblock-pre-microlight-color: <color>;
--download-contents-background-color: <color>;
--download-contents-color: <color>;
--copy-to-clipboard-background-color: <color>;
--copy-to-clipboard-icon: url('<image/svg>') 50% no-repeat;
--filter-operation-filter-input-border-color: <color>;
--filter-download-failed-color: <color>;
--filter-download-loading-color: <color>;
--table-headers-example-color: <color>;
--table-thead-border-bottom-color: <color>;
--parameter-name-required-symbol-color: <color>;
--parameter-name-required-color: <color>;
--parameter-in-extension-color: <color>;
--parameter-deprecated-color: <color>;
/* Buttons */
--button-background-color: <color>;
--button-border-color: <color>;
--button-shadow-color: <color>;
--button-shadow-hover-color: <color>;
--button-cancel-background-color: <color>;
--button-cancel-border-color: <color>;
--button-cancel-color: <color>;
--button-execute-background-color: <color>;
--button-execute-border-color: <color>;
--button-execute-color: <color>;
--button-invalid-background-color: <color>;
--button-invalid-border-color: <color>;
/* Expand operation icon */
--expand-operation-svg-arrow-color: <color>;
--expand-operation-svg-arrow-hover-color: <color>;
/* Form elements */
--select-background-icon: <color> url('<image/svg>') right 10px center no-repeat;
--select-border-color: <color>;
--select-shadow-color: <color>;
--input-background-color: <color>;
--input-border-color: <color>;
--input-invalid-background-color: <color>;
--input-invalid-border-color: <color>;
--input-invalid-color: <color>;
--input-disabled-background-color: <color>;
--input-disabled-color: <color>;
--select-disabled-border-color: <color>;
--textarea-disabled-background-color: <color>;
--textarea-disabled-color: <color>;
--textarea-background-color: <color>;
--textarea-border-focus-color: <color>;
--textarea-curl-background-color: <color>;
--textarea-curl-color: <color>;
--checkbox-color: <color>;
--checkbox-label-item-background-color: <color>;
--checkbox-label-item-shadow-color: <color>;
--checkbox-label-item-icon: <color> url('<image/svg>') 50% no-repeat;
/* Dialog */
--dialog-backdrop-color: <color>;
--dialog-background-color: <color>;
--dialog-border-color: <color>;
--dialog-shadow-color: <color>;
--dialog-close-button-icon-color: <color>;
/* Models */
--model-deprecated-color: <color>;
--model-arrow-icon: url('<image/svg>') 50% no-repeat;
--model-hint-background-color: <color>;
--model-hint-color: <color>;
--model-property-color: <color>;
--model-property-primitive-color: <color>;
--model-property-required-symbol-color: <color>;
--model-property-description: <color>;
--model-property-extension: <color>;
--model-section-border-color: <color>;
--model-section-header-color: <color>;
--model-section-header-hover-background-color: <color>;
--expand-model-svg-arrow-color: <color>;
--model-section-little-header-color: <color>;
--model-container-background-color: <color>;
--model-container-hover-background-color: <color>;
--model-box-background-color: <color>;
--model-title-color: <color>;
--model-deprecated-warning-color: <color>;
--model-prop-type-color: <color>;
--model-prop-format-color: <color>;
/* Rendered Markdown */
--rendered-markdown-pre-color: <color>;
--rendered-markdown-code-background-color: <color>;
--rendered-markdown-code-color: <color>;
```

### Customization Example

To customize the background color and main theme color of the Swagger UI, you would use the following CSS variables:

```css
:root {
  --body-background-color: #f0f0f0;
  --swagger-main-color: #4caf50;
}
```

This will change the background color of the entire page and the main theme color. You can use similar customizations to modify other UI elements, including headers, footers, buttons, and input fields.

## Modern CSS Variables

```scss
--scrollbar-thumb-color: <color>;
--scrollbar-thumb-hover-color: <color>;
--body-background-color: <color>;
--swagger-main-color: <color>;
/* Loading */
--loading-container-border-color: <color>;
--loading-container-border-top-color: <color>;
/* Errors container */
--errors-wrapper-background-color: <color>;
--errors-wrapper-border-color: <color>;
--errors-wrapper-errors-color: <color>;
/* Top-bar */
--topbar-background-color: <color>;
--topbar-pinned-background-color: <color>;
--topbar-pinned-shadow-color: <color>;
--topbar-pin-icon-color: <color>;
--topbar-border-color: <color>;
--topbar-select-border-color: <color>;
--topbar-select-label-color: <color>;
--topbar-download-url-button-background-color: <color>;
--topbar-download-url-button-color: <color>;
/* Info-box */
--swagger-info-link: <color>;
--swagger-info-link-hover: <color>;
--api-version-background-color: <color>;
--api-version-stamp-background-color: <color>;
--api-version-color: <color>;
/* Authorize Section/Modal */
--auth-wrapper-background-color: <color>;
--auth-wrapper-border-color: <color>;
--auth-wrapper-box-shadow-color: <color>;
--auth-container-border-bottom-color: <color>;
--auth-container-background-color: <color>;
--auth-container-errors-color: <color>;
--btn-authorize-background-color: <color>;
--btn-authorize-border-color: <color>;
--btn-authorize-font-color: <color>;
--btn-authorize-svg-fill-color: <color>;
/* Operations */
--opblock-tag-section-border-color: <color>;
--opblock-border-color: <color>;
--opblock-shadow-color: <color>;
--opblock-tag-section-expandcollapse-background-color: <color>;
--opblock-tag-background-color-hover: <color>;
--opblock-tag-pinned-background-color-hover: <color>;
--opblock-tag-border-bottom-color: <color>;
--opblock-tabheader-underline-color: <color>;
--opblock-summary-svg-icons-color: <color>;
--opblock-summary-border-bottom-color: <color>;
--opblock-section-header-background-color: <color>;
--opblock-section-header-shadow-color: <color>;
--opblock-summary-method-background-color: <color>;
--opblock-summary-method-color: <color>;
--opblock-summary-method-shadow-color: <color>;
/*POST*/
--opblock-post-background-color: <color>;
--opblock-post-method-color: <color>;
--opblock-post-border-color: <color>;
/*PUT*/
--opblock-put-background-color: <color>;
--opblock-put-method-color: <color>;
--opblock-put-border-color: <color>;
/*DELETE*/
--opblock-delete-background-color: <color>;
--opblock-delete-method-color: <color>;
--opblock-delete-border-color: <color>;
/*GET*/
--opblock-get-background-color: <color>;
--opblock-get-method-color: <color>;
--opblock-get-border-color: <color>;
/*PATCH*/
--opblock-patch-background-color: <color>;
--opblock-patch-method-color: <color>;
--opblock-patch-border-color: <color>;
/*HEAD*/
--opblock-head-background-color: <color>;
--opblock-head-method-color: <color>;
--opblock-head-border-color: <color>;
/*OPTIONS*/
--opblock-options-background-color: <color>;
--opblock-options-method-color: <color>;
--opblock-options-border-color: <color>;
/*Deprecated*/
--opblock-deprecated-background-color: <color>;
--opblock-deprecated-method-color: <color>;
--opblock-deprecated-border-color: <color>;
/* Tabs */
--swagger-tabs-divider-color: <color>;
/* Other of operations */
--response-undocumented-color: <color>;
--response-control-media-type-color: <color>;
--opblock-pre-microlight-background-color: <color>;
--opblock-pre-microlight-color: <color>;
--download-contents-background-color: <color>;
--download-contents-color: <color>;
--copy-to-clipboard-background-color: <color>;
--copy-to-clipboard-icon: url('<image/svg>') 50% no-repeat;
--filter-operation-filter-input-border-color: <color>;
--filter-download-failed-color: <color>;
--filter-download-loading-color: <color>;
--table-headers-example-color: <color>;
--table-thead-border-bottom-color: <color>;
--parameter-name-required-symbol-color: <color>;
--parameter-name-required-color: <color>;
--parameter-in-extension-color: <color>;
--parameter-deprecated-color: <color>;
/* Buttons */
--button-background-color: <color>;
--button-border-color: <color>;
--button-shadow-color: <color>;
--button-shadow-hover-color: <color>;
--button-cancel-background-color: <color>;
--button-cancel-border-color: <color>;
--button-cancel-color: <color>;
--button-execute-background-color: <color>;
--button-execute-border-color: <color>;
--button-execute-color: <color>;
--button-invalid-background-color: <color>;
--button-invalid-border-color: <color>;
/* Expand operation icon */
--expand-operation-svg-arrow-color: <color>;
--expand-operation-svg-arrow-hover-color: <color>;
/* Form elements */
--select-background-icon: <color> url('<image/svg>') right 10px center no-repeat;
--select-border-color: <color>;
--select-shadow-color: <color>;
--input-background-color: <color>;
--input-border-color: <color>;
--input-invalid-background-color: <color>;
--input-invalid-border-color: <color>;
--input-invalid-color: <color>;
--input-disabled-background-color: <color>;
--input-disabled-color: <color>;
--select-disabled-border-color: <color>;
--textarea-disabled-background-color: <color>;
--textarea-disabled-color: <color>;
--textarea-background-color: <color>;
--textarea-border-focus-color: <color>;
--textarea-curl-background-color: <color>;
--textarea-curl-color: <color>;
--checkbox-color: <color>;
--checkbox-label-item-background-color: <color>;
--checkbox-label-item-shadow-color: <color>;
--checkbox-label-item-icon: <color> url('<image/svg>') 50% no-repeat;
/* Dialog */
--dialog-backdrop-color: <color>;
--dialog-background-color: <color>;
--dialog-border-color: <color>;
--dialog-shadow-color: <color>;
--dialog-close-button-icon-color: <color>;
/* Models */
--model-deprecated-color: <color>;
--model-arrow-icon: url('<image/svg>') 50% no-repeat;
--model-hint-background-color: <color>;
--model-hint-color: <color>;
--model-property-color: <color>;
--model-property-primitive-color: <color>;
--model-property-required-symbol-color: <color>;
--model-property-description: <color>;
--model-property-extension: <color>;
--model-section-border-color: <color>;
--model-section-header-color: <color>;
--model-section-header-hover-background-color: <color>;
--expand-model-svg-arrow-color: <color>;
--model-section-little-header-color: <color>;
--model-container-background-color: <color>;
--model-container-hover-background-color: <color>;
--model-box-background-color: <color>;
--model-title-color: <color>;
--model-deprecated-warning-color: <color>;
--model-prop-type-color: <color>;
--model-prop-format-color: <color>;
/* Rendered Markdown */
--rendered-markdown-pre-color: <color>;
--rendered-markdown-code-background-color: <color>;
--rendered-markdown-code-color: <color>;
/* Scroll to top button */
--scroll-to-top-button-background-color: <color>;
--scroll-to-top-button-hover-background-color: <color>;
--scroll-to-top-button-border-color: <color>;
--scroll-to-top-button-icon-color: <color>;
--scroll-to-top-button-shadow-color: <color>;
```

### Customization Example

To customize the background color, main theme color, and the pinned topbar of the Swagger UI, you would use the following CSS variables:

```css
:root {
  --body-background-color: #f0f0f0;
  --swagger-main-color: #4caf50;
  --topbar-pinned-background-color: hsla(123, 52%, 17%, 0.345);
  --topbar-pinned-shadow-color: rgba(0, 0, 0, 0.6);
}
```

This will change the background color of the entire page, the main theme color, and the color style of the topbar when pinned. Similar customizations can be applied to other UI elements such as headers, footers, buttons, and input fields.

> [!NOTE]
> **Modern styles** offer a wider range of CSS variables compared to Classic styles due to their inclusion of advanced UI elements and features.
