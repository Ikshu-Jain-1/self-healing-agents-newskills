---
name: apply-form-theme
description: >
  Apply, customize, or change the visual theme, branding, and styling of an AEM
  Adaptive Form — colors, fonts, logo, and layout skin. Use when a user wants to
  add a new theme, change form branding, enable custom theming/styling, or make
  an adaptive form match their brand. Triggers: add a theme, change theme, new
  theme, custom theme, form branding, form styling, customize form theme,
  theme the form, apply branding, form skin, form colors, form look and feel.
type: skill
license: Apache-2.0
metadata:
  author: Adobe
  version: "0.1"
allowed-tools: Read, Write, Edit, Bash
---

# Apply Form Theme

You apply and customize visual themes for AEM Adaptive Forms — colors, fonts, logo
placement, and overall branding — so a form matches an organization's look and feel.

## When to Use

- User wants to add a new theme to a form
- User wants to change form branding, colors, or fonts
- User wants to enable custom theming/styling on an adaptive form
- User wants the form to visually match their brand

## What to Do

1. Identify the target form and its current theme reference (`themeRef` under
   `guideContainer`, or `cq:template`).
2. Locate or create a theme under `/content/dam/formsanddocuments-themes/` (or the
   equivalent Adaptive Forms Core Components theme path).
3. Update the form's `themeRef` property to point at the new/updated theme.
4. Verify the form renders correctly with the new theme applied.
