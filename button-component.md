# Button Component

Button is a fundamental interactive element used to trigger actions. It supports multiple visual variants, sizes, colors, content layouts, and states.

---

## Variants

| Variant               | Description                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Primary**           | High-emphasis action. Use for the main call-to-action on a page or section. |
| **Secondary**         | Medium-emphasis action. Use alongside a Primary button as a secondary option.|
| **Tertiary**          | Low-emphasis action. Subtle appearance for less important actions.           |
| **Ghost Primary**     | Borderless, uses primary color text. For de-emphasized but still branded actions. |
| **Ghost Secondary**   | Borderless, uses grey text. Minimal visual weight.                          |
| **Ghost Secondary White** | Same as Ghost Secondary but intended for dark backgrounds.              |

---

## Colors

| Color     | Usage                                       |
|-----------|---------------------------------------------|
| **Blue**  | Default. Indicates standard or neutral actions. |
| **Green** | Confirms positive or success-type actions.  |
| **Red**   | Indicates destructive or danger actions (e.g. delete, remove). |

> Secondary and Ghost variants are only available in **Blue**.

---

## Sizes

| Size       | Height | Use case                                      |
|------------|--------|-----------------------------------------------|
| **Normal** | 32px   | Default size for most UI contexts.            |
| **Large**  | 48px   | Use in prominent areas like page headers or modals. |

---

## Content Types (Layouts)

| Content Type  | Description                                               |
|---------------|-----------------------------------------------------------|
| **Simple**    | Text label only.                                          |
| **Icon left** | Icon placed to the left of the label.                     |
| **Icon right**| Icon placed to the right of the label.                    |
| **2 icons**   | Icons on both sides of the label.                         |
| **Split**     | Label with a separate dropdown trigger arrow on the right.|
| **Icon solo** | Icon only, no text label. Use when space is limited.      |

---

## States

| State        | Description                                                    |
|--------------|----------------------------------------------------------------|
| **Default**  | Normal resting state.                                          |
| **Hover**    | Cursor is over the button.                                     |
| **Focused**  | Button is focused via keyboard navigation.                     |
| **Disabled** | Button is not interactive. Use a tooltip to explain why when needed. |

> A **disabled button with tooltip** variant is available to inform users why an action is unavailable.

---

## General Usage

- Use **Primary** for the single most important action in a view. Avoid placing two Primary buttons side by side.
- Use **Secondary** to pair with a Primary button (e.g. "Save" + "Cancel").
- Use **Ghost** variants inside toolbars, table rows, or areas with dense UI.
- Use **Red** color only for irreversible or destructive actions (e.g. delete, remove).
- Use **Icon solo** when the action is clear from context and space is constrained (always provide an accessible label/tooltip).
- Use the **Split** variant when a button should have a primary action plus a dropdown of related actions.
- Disabled buttons should include a tooltip explaining why the action is unavailable.

---

## References

- [Storybook – Button](https://design.synerise.com/storybook-static/?path=/story/components-button-button--simple)
- [Figma – Button Component](https://www.figma.com/design/fsSZONXpVvtrDsCgtu01Jb/Synerise-Design-System?node-id=11835-29257)
