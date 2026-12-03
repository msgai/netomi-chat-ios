---
title: UI theming
summary: Code-level overrides of the chat's colors, header, footer, bubbles and light/dark themes.
owner: Netomi Mobile SDK Team
status: active
type: library
lastReviewed: 2026-05-20
---

# UI Theming

[← Back to documentation index](../README.md)

> **What this guide covers:** how to override the chat's visual styling in code: colors, the header, footer, message bubbles, other UI elements, and dark mode.
>
> **Read this when:** the Netomi Dashboard styling is not enough and you need code-level control.
>
> 🔹 **Prefer the Dashboard first.** Most visual styling can be configured via the Netomi Dashboard without any code. Use the APIs below only when you need to override styling locally in the app.

## 🌗 Light & Dark Theme

The Dashboard can configure two independent themes:

```json
{
  "lightTheme": { /* same shape as today */ },
  "darkTheme": { /* same shape — every option below is available for dark mode too */ },
  "themeMode": "light"
}
```

`themeMode` decides which theme is active by default:

| Value | Behavior |
| --- | --- |
| `light` | Always use `lightTheme`. |
| `dark` | Always use `darkTheme`. |
| `auto` | Follow the device's system appearance (Light/Dark). |

**Backward compatibility:** if `themeMode` is omitted (existing integrations that only configure `lightTheme`), the SDK defaults to `light` — behavior is unchanged.

### Overriding the theme mode at runtime

Use `overrideThemeMode(_:)` to force a theme mode from your app, regardless of what the Dashboard configured. Unlike the configuration APIs below, this applies **immediately** — it does not require calling before `launch()` and does not require reinitializing the SDK. In `.auto`, the SDK keeps tracking system appearance changes live.

```swift
// Force dark mode, e.g. to match your app's own theme toggle
NetomiChat.shared.overrideThemeMode(.dark)

// Follow the system appearance again
NetomiChat.shared.overrideThemeMode(.auto)

// Clear the override and fall back to the Dashboard-configured themeMode
NetomiChat.shared.overrideThemeMode(nil)

// Read the mode currently in effect (override if set, otherwise the configured value)
let mode = NetomiChat.shared.currentThemeMode
```

### Clearing UI configuration overrides

Use `clearUIConfigurationOverrides()` to remove every runtime UI configuration override you've applied via the `update*Configuration(config:)` APIs (and their `theme(.light)`/`theme(.dark)` scoped equivalents — see [Scoping code-level overrides to light or dark](#scoping-code-level-overrides-to-light-or-dark) below), for both the default and dark-only buckets. After clearing, the chat falls back to the Dashboard-configured (remote) UI configuration until you apply new overrides. Like `overrideThemeMode(_:)`, this applies **immediately** — it does not require calling before `launch()` and does not require reinitializing the SDK. It does not affect the theme mode override set via `overrideThemeMode(_:)`, and it's safe to call even if no override is currently set.

```swift
// Undo all header/footer/bot/user/bubble/... overrides applied above and restore
// the Dashboard-configured UI configuration, for both light and dark mode
NetomiChat.shared.clearUIConfigurationOverrides()
```

### `.auto` requires your app to support both appearances

`.light` and `.dark` always work, no matter how your app is configured — they force a concrete style on the chat regardless of anything else.

`.auto` is different: it does not poll the device directly. It inherits whatever appearance your app process is currently allowed to display. If your app's **Info.plist** locks the whole app to one style:

```xml
<key>UIUserInterfaceStyle</key>
<string>Light</string>  <!-- or Dark -->
```

iOS prevents that app — every window in it, including the chat's — from ever seeing the other style. The device's actual Dark Mode setting never reaches your app, so `.auto` will always resolve to whichever style is locked.

| Your app's Info.plist | `theme(.light)` / `overrideThemeMode(.light)` | `theme(.dark)` / `overrideThemeMode(.dark)` | `.auto` |
| --- | --- | --- | --- |
| `UIUserInterfaceStyle: Light` | ✅ works | ✅ works | always resolves to light |
| `UIUserInterfaceStyle: Dark` | ✅ works | ✅ works | always resolves to dark |
| No key (or `Automatic`) | ✅ works | ✅ works | ✅ tracks the device live |

If your app only ever supports a single appearance, that's not an issue by itself — just use the matching explicit `themeMode` (or `overrideThemeMode`) instead of `.auto`. `.auto` specifically requires the host app to **not** lock `UIUserInterfaceStyle`, since it has nothing else to inherit from.

### Scoping code-level overrides to light or dark

There are only **two** override buckets, no matter how you call these APIs: a **default** bucket and a **dark-only** bucket. Where each call writes to, and when each bucket is used, is fixed:

| Call | Writes to | Used when |
| --- | --- | --- |
| `NetomiChat.shared.updateBotConfiguration(config:)` (unscoped) | **default** bucket | light mode — and dark mode too, *unless* you've also set a dark-specific override (see below) |
| `NetomiChat.shared.theme(.light).updateBotConfiguration(config:)` | **default** bucket (identical to the unscoped call above) | same as above |
| `NetomiChat.shared.theme(.auto).updateBotConfiguration(config:)` | **default** bucket (identical to the unscoped call above) | same as above — `.auto` is a mode *selector*, not a separate bucket |
| `NetomiChat.shared.theme(.dark).updateBotConfiguration(config:)` | **dark-only** bucket | dark mode only — takes priority over the default bucket for whichever properties it sets |

In other words: `theme(.light)` and `theme(.auto)` are just spellings of the same unscoped call — they all land in the one default bucket. The **only** call that behaves differently is `theme(.dark)`.

If you never call `theme(.dark)`, dark mode silently reuses your default overrides — nothing changes for existing integrations. Call `theme(.dark)` only for the specific properties that should look different in dark mode; everything else still falls back to the default bucket.

```swift
// Default bucket — used in light mode, and as the dark-mode fallback
NetomiChat.shared.updateBotConfiguration(config: botConfig)

// Dark-only bucket — wins over the default bucket, but only while the chat is in dark mode
var darkBotConfig = NCWBotConfiguration()
darkBotConfig.backgroundColor = .black
darkBotConfig.textColor = .white
NetomiChat.shared.theme(.dark).updateBotConfiguration(config: darkBotConfig)
```

## When to apply theming

Call all UI customization APIs **before `launch()`** so the overrides are applied when the chat opens. Changes made after the chat is visible are not guaranteed to take effect on the current session.

> Each configuration object below is **independent**. Apply only the ones you need. You do not have to set every property; unspecified properties keep their default values.
>
> ⚠️ **`theme(.light)` and `theme(.auto)` are not separate buckets — they're the same call as the unscoped method shown below.** `NetomiChat.shared.updateTermsConfiguration(config:)`, `NetomiChat.shared.theme(.light).updateTermsConfiguration(config:)`, and `NetomiChat.shared.theme(.auto).updateTermsConfiguration(config:)` all write to the one **default** bucket — calling more than one of them just overwrites the same values again. The **only** call that writes somewhere different is `theme(.dark)`. Each section below shows the unscoped form + `theme(.dark)` for brevity; swap in `theme(.light)`/`theme(.auto)` if you prefer to be explicit, but don't call both the unscoped form *and* `theme(.light)` expecting two different results. See [Scoping code-level overrides to light or dark](#scoping-code-level-overrides-to-light-or-dark) above.

---

## 🧩 Header

The app bar at the top of the chat.

**Default** — used in light mode, and as the dark-mode fallback for anything not set below:

```swift
var header = NCWHeaderConfiguration()
header.backgroundColor = .systemBlue           // Header background color
header.isGradientApplied = true                // Enable gradient effect
header.gradientDirection = 8                   // Optional: gradient direction (0-8, see table below)
header.isBackPressPopupEnabled = true          // Confirm on back
header.navigationIcon = UIImage(named: "logo") // Optional: custom logo icon
NetomiChat.shared.updateHeaderConfiguration(config: header)
```

**Gradient direction**

`gradientDirection` is an optional `Int` that picks which way the header gradient runs. It is used only when `isGradientApplied` is `true` and gradient colors are available; otherwise the header shows its solid `backgroundColor`.

| Value | Gradient runs from → to |
| --- | --- |
| `0` | Bottom-right → top-left |
| `1` | Bottom → top |
| `2` | Bottom-left → top-right |
| `3` | Right → left |
| `5` | Left → right |
| `6` | Top-right → bottom-left |
| `7` | Top → bottom |
| `8` | Top-left → bottom-right |

- **Not set, or any other value** (including `4`, which has no direction, and negative numbers): Left → right, the same as `5`.
- **Value `0` is valid** and is not treated as "not set".
- **Single gradient color:** the direction is ignored. The header blends from your color to a lighter shade of it.
- **Where the value comes from:** a value you set in code overrides the one configured in the Dashboard; if you set none, the Dashboard value is used.

**Dark mode override** — optional, wins over the default above only while the chat is in dark mode:

```swift
var darkHeader = NCWHeaderConfiguration()
darkHeader.backgroundColor = .black
NetomiChat.shared.theme(.dark).updateHeaderConfiguration(config: darkHeader)
```

---

## 🧩 Footer

The message input area at the bottom.

```swift
var footer = NCWFooterConfiguration()
footer.backgroundColor = .white            // Input footer background color
footer.inputBoxTextColor = .darkGray       // Message input text color
footer.isFooterHidden = false              // Show/hide the footer
footer.isNetomiBrandingEnabled = true      // Show "Powered by Netomi" branding
NetomiChat.shared.updateFooterConfiguration(config: footer)
```

**Dark mode override**:

```swift
var darkFooter = NCWFooterConfiguration()
darkFooter.backgroundColor = .black
darkFooter.inputBoxTextColor = .white
NetomiChat.shared.theme(.dark).updateFooterConfiguration(config: darkFooter)
```

---

## 🧩 Bot Message Bubbles

Styling for bot messages and their quick replies.

```swift
var botConfig = NCWBotConfiguration()
botConfig.backgroundColor = .lightGray             // Bot message background
botConfig.textColor = .black                       // Bot message text color
botConfig.quickReplyBackgroundColor = .systemGray4 // Quick reply pill color
botConfig.isFeedbackEnabled = true                 // Enable feedback
botConfig.feedbackIconColor = .darkGray            // Thumbs up/down feedback icon tint
NetomiChat.shared.updateBotConfiguration(config: botConfig)
```

**Dark mode override**:

```swift
var darkBotConfig = NCWBotConfiguration()
darkBotConfig.backgroundColor = .darkGray
darkBotConfig.textColor = .white
NetomiChat.shared.theme(.dark).updateBotConfiguration(config: darkBotConfig)
```

---

## 🧩 User Message Bubbles

Styling for messages sent by the user.

```swift
var userConfig = NCWUserConfiguration()
userConfig.backgroundColor = .darkGray         // User message bubble color
userConfig.textColor = .white                  // User message text color
userConfig.retryColor = .red                   // Failed-message retry color
userConfig.quickReplyBackgroundColor = .gray   // Quick reply pill style
NetomiChat.shared.updateUserConfiguration(config: userConfig)
```

**Dark mode override**:

```swift
var darkUserConfig = NCWUserConfiguration()
darkUserConfig.backgroundColor = .systemBlue
NetomiChat.shared.theme(.dark).updateUserConfiguration(config: darkUserConfig)
```

---

## 🧩 Bubble (General Style)

Shared bubble styling applied to all messages.

```swift
var bubbleConfig = NCWBubbleConfiguration()
bubbleConfig.borderRadius = 16        // Rounded corners for messages
bubbleConfig.timeStampColor = .gray   // Timestamp text color
NetomiChat.shared.updateBubbleConfiguration(config: bubbleConfig)
```

**Dark mode override** — `borderRadius` isn't set here, so it still falls back to the default above:

```swift
var darkBubbleConfig = NCWBubbleConfiguration()
darkBubbleConfig.timeStampColor = .lightGray
NetomiChat.shared.theme(.dark).updateBubbleConfiguration(config: darkBubbleConfig)
```

---

## 🧩 Chat Window Background

The background behind all chat bubbles.

```swift
var windowConfig = NCWChatWindowConfiguration()
windowConfig.chatWindowBackgroundColor = .white
NetomiChat.shared.updateChatWindowConfiguration(config: windowConfig)
```

**Dark mode override**:

```swift
var darkWindowConfig = NCWChatWindowConfiguration()
darkWindowConfig.chatWindowBackgroundColor = .black
NetomiChat.shared.theme(.dark).updateChatWindowConfiguration(config: darkWindowConfig)
```

---

## 🧩 Titles & Info Section

Styling for titles and informational/subtext sections.

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.backgroundColor = .white     // Info section background
otherConfig.titleColor = .black          // Title text color
otherConfig.descriptionColor = .darkGray // Description/subtext color
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

**Dark mode override**:

```swift
var darkOtherConfig = NCWOtherConfiguration()
darkOtherConfig.backgroundColor = .black
darkOtherConfig.titleColor = .white
darkOtherConfig.descriptionColor = .lightGray
NetomiChat.shared.theme(.dark).updateOtherConfiguration(config: darkOtherConfig)
```

`NCWOtherConfiguration` also covers the finer-grained elements below — buttons, dialogs, form fields,
survey, and status colors. These all go through the same `updateOtherConfiguration(config:)` call; you
only need to set the properties you want to override, everything else keeps its default.

### Buttons

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.confirmButtonBackgroundColor = .systemBlue       // Primary confirm/submit button
otherConfig.cancelButtonTextColor = .systemBlue              // End-chat cancel button text
otherConfig.cancelButtonBackgroundColor = .clear              // End-chat cancel button background
otherConfig.disabledButtonBackgroundColor = .systemGray4     // Confirm/submit button when disabled
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

### Dialogs & Bottom Sheets

Covers the Restart Chat sheet, Close Chat confirmation, and other bottom sheets, including the
attachment action sheet (Camera / Upload from Gallery / Attach from device). The action sheet uses
`backgroundColor`, `separatorColor` (lines between rows) and `overlayColor`; its row text and icons use
`otherConfig.titleColor`, like the other sheets. The action sheet does not draw a border, so
`borderColor` does not affect it (the other dialog sheets still use `borderColor`).

**When these keys are not set:** the attachment action sheet has no earlier themed behaviour to fall back
to, so it uses the built-in defaults: `backgroundColor` (`#FFFFFF` light / `#1C1C1E` dark),
`separatorColor` (`#E5E6E8` light / `#5A5A5C` dark), `overlayColor` (black, shown at 40% opacity) and the
default `otherConfig.titleColor`. It does not inherit `otherConfig.backgroundColor` or any other legacy
setting. Values supplied by the host app or the bot config are used when present.

**Visual change for existing integrations:** the attachment picker used to be the system action sheet,
with the system's styling and a Cancel row. It is now this custom sheet, shown as a popover anchored to
the attach button on regular-width layouts and as a bottom sheet otherwise. There is no Cancel row.
Dismiss it by tapping the backdrop, dragging it down, using the VoiceOver escape gesture, or pressing
Esc on a hardware keyboard. The look changes after upgrading, even with no theming code changes. Set
`dialogConfig` and `titleColor` to match your brand.

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.dialogConfig.backgroundColor = .white              // Sheet background
otherConfig.dialogConfig.borderColor = .systemGray5            // Border of other dialog sheets (not the attachment action sheet)
otherConfig.dialogConfig.separatorColor = .systemGray5         // Separator lines in sheet lists
otherConfig.dialogConfig.overlayColor = .black                 // Dimming overlay behind the sheet
otherConfig.dialogConfig.radioSelectedColor = .black           // Selected radio button
otherConfig.dialogConfig.radioUnselectedColor = .black         // Unselected radio button
otherConfig.dialogConfig.closeIconBackgroundColor = .systemGray6 // "X" close icon background
otherConfig.dialogConfig.closeIconTintColor = .darkGray        // "X" close icon tint
otherConfig.dialogConfig.arrowColor = .black                   // Disclosure/chevron arrow
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

`radioSelectedColor` / `radioUnselectedColor` also tint the radio buttons in the language picker. If you
don't set them, the language picker keeps its previous look (tinted with `otherConfig.backgroundColor`),
so existing integrations are unchanged. Each color is optional on its own: set only one and the other
keeps the previous tint.

### Settings Toggle

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.toggleConfig.tintColor = .systemGreen  // Toggle/switch on-state track color
otherConfig.toggleConfig.thumbColor = .white       // Toggle thumb color
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

### Scroll-to-Bottom Button

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.scrollButtonConfig.backgroundColor = .white
otherConfig.scrollButtonConfig.borderColor = .systemGray5
otherConfig.scrollButtonConfig.iconColor = .darkGray
otherConfig.scrollButtonConfig.shadowColor = .black
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

### Form Fields

Applies to text fields, text views, date pickers, checkboxes, and survey fields.

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.formFieldConfig.backgroundColor = .white
otherConfig.formFieldConfig.borderColor = .systemGray5
otherConfig.formFieldConfig.disabledColor = .systemGray      // Disabled field state
otherConfig.formFieldConfig.iconTintColor = .darkGray        // Calendar icon, dropdown arrow, secure field show/hide icon
otherConfig.formFieldConfig.placeholderTextColor = .systemGray // Placeholder text (text, date and dropdown fields)
otherConfig.formFieldConfig.errorColor = .systemRed          // Validation/error state
otherConfig.formFieldConfig.submissionSuccessIconTintColor = .systemGreen // Form submitted checkmark
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

If `iconTintColor` is not set, the date calendar icon, dropdown arrow and secure field show/hide icon keep following the field's text color, as before.

### Survey & Ratings

If `surveyConfig.submissionSuccessIconTintColor` isn't set, the survey checkmark uses
`formFieldConfig.submissionSuccessIconTintColor`; `surveyConfig.selectedIconColor` defaults to the
general `backgroundColor` accent.

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.surveyConfig.unselectedIconColor = .systemGray     // Unselected star/emoji/thumbs icon
otherConfig.surveyConfig.selectedIconColor = .systemBlue       // Selected icon (tint/border/background)
otherConfig.surveyConfig.selectedTextColor = .white            // Selected numeric rating text
otherConfig.surveyConfig.skipButtonBackgroundColor = .systemGray6
otherConfig.surveyConfig.submissionSuccessIconTintColor = .systemGreen // Survey submitted checkmark
otherConfig.suggestionChipConfig.selectedBackgroundColor = .systemBlue
otherConfig.suggestionChipConfig.unselectedBackgroundColor = .systemGray6
otherConfig.suggestionChipConfig.selectedBorderColor = .systemBlue
otherConfig.suggestionChipConfig.unselectedBorderColor = .systemGray4
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

### Files & Uploads

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.fileIconConfig.backgroundColor = .white
otherConfig.fileIconConfig.tintColor = .systemBlue
otherConfig.uploadIconConfig.backgroundColor = .white
otherConfig.uploadIconConfig.tintColor = .darkGray
otherConfig.uploadIconConfig.borderColor = .black.withAlphaComponent(0.18)
otherConfig.uploadIconConfig.shadowColor = .black.withAlphaComponent(0.05)
otherConfig.uploadIconConfig.stripedBorderColor = .darkGray    // Upload drop-zone striped border
otherConfig.uploadIconConfig.stripedBackgroundColor = .systemGray6    // Upload drop-zone fill (default: .clear, transparent as before)
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

### Media Preview

The connection status banner has its own section, [Connection Status Banner](#-connection-status-banner).

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.mediaPreviewBackgroundColor = .black
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

### Links & Shadows

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.fallbackLinkColor = .systemBlue  // Auto-detected links/phone numbers with no explicit color
otherConfig.pillShadowColor = .black.withAlphaComponent(0.6) // Date-pill shadow
otherConfig.surfaceBackgroundColor = .white  // Carousel title/description area, form containers
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

> 🔹 All of the colors above support standard 6-digit (`RRGGBB`) hex colors when configured via the
> Dashboard, as well as 8-digit (`RRGGBBAA`) hex for colors that need transparency (e.g. a subtle shadow
> or border). The alpha channel is the last two digits.

Each of the groups above can also be overridden separately for dark mode the same way as any other
`NCWOtherConfiguration` property — apply your dark-specific subset via
`NetomiChat.shared.theme(.dark).updateOtherConfiguration(config:)`.

---

## 🧩 Connection Status Banner

Styling for the banner shown while the chat is connecting, connected, or has lost its connection. Each
state has its own background and text color. The banner text itself comes from the localized
connection-status strings, which are unchanged.

```swift
var otherConfig = NCWOtherConfiguration()
otherConfig.connectionStatusConfig.warningColor = .systemYellow   // "Connecting" background
otherConfig.connectionStatusConfig.successColor = .systemGreen    // "Connected" background
otherConfig.connectionStatusConfig.errorColor = .systemRed        // "Connection lost" background
otherConfig.connectionStatusConfig.warningTextColor = .white
otherConfig.connectionStatusConfig.successTextColor = .white
otherConfig.connectionStatusConfig.errorTextColor = .white
NetomiChat.shared.updateOtherConfiguration(config: otherConfig)
```

You only need to set the colors you want to change; everything else keeps its default.

> 🔹 Colors configured through the Dashboard accept standard 6-digit (`RRGGBB`) hex as well as 8-digit
> (`RRGGBBAA`) hex for colors that need transparency. The alpha channel is the last two digits.

**Dark mode override**:

```swift
var darkOtherConfig = NCWOtherConfiguration()
darkOtherConfig.connectionStatusConfig.errorColor = UIColor(red: 1, green: 0.54, blue: 0.46, alpha: 1)
NetomiChat.shared.theme(.dark).updateOtherConfiguration(config: darkOtherConfig)
```

---

## 🧩 Alerts

Styling for alert banners shown in the chat.

```swift
var alertsConfig = NCWAlertsConfiguration()
alertsConfig.highAlert = .defaultHigh()
NetomiChat.shared.updateAlertsConfiguration(config: alertsConfig)
```

**Dark mode override**:

```swift
var darkAlertsConfig = NCWAlertsConfiguration()
darkAlertsConfig.highAlert = .defaultHigh() // customize colors for dark mode as needed
NetomiChat.shared.theme(.dark).updateAlertsConfiguration(config: darkAlertsConfig)
```

---

## 🧩 Terms & Conditions

Styling for the terms and conditions screen.

```swift
var termsConfig = NCWTermsConfiguration()
termsConfig.backgroundColor = .white
termsConfig.titleColor = .black
NetomiChat.shared.updateTermsConfiguration(config: termsConfig)
```

**Dark mode override**:

```swift
var darkTermsConfig = NCWTermsConfiguration()
darkTermsConfig.backgroundColor = .black
darkTermsConfig.titleColor = .white
NetomiChat.shared.theme(.dark).updateTermsConfiguration(config: darkTermsConfig)
```

---

## ✅ Apply, Then Launch

After setting the configurations you need, launch the chat so the styling is applied:

```swift
// Apply styling before launching so it takes effect when the chat opens.
NetomiChat.shared.launch()
```

---

### ➡️ Related

- Open the chat after styling → **[Integration guide](integration.md)**
- Customize the initial menu shown to users → **[Advanced](advanced.md)**
- Theming not taking effect? → **[Runbook](runbook.md)**
