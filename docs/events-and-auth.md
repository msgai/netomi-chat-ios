---
title: Events and authentication
summary: JWT authentication, receiving SDK events, sending events to the SDK, and error-event masking.
owner: Netomi
status: active
type: library
lastReviewed: 2026-12-09
---

# Events & Authentication

[← Back to documentation index](../README.md)

> **What this guide covers:** identifying users, authenticating them with JWT, receiving events **from** the SDK, and sending events **to** the SDK.
>
> **Read this when:** your bot uses authenticated sessions, or your app needs to react to chat events or send events back to the SDK.

---

## 👤 Guest vs. Authenticated Users

The SDK supports two user models. Which one applies depends on how your **bot** is configured in the Netomi Dashboard.

| | Guest (anonymous) user | Authenticated user |
| --- | --- | --- |
| **When to use** | Default. Your bot does not require sign-in. | Your bot is configured for authenticated sessions. |
| **JWT** | Not required — pass `nil` (or omit it). | A valid JWT is required at launch and on reauthorization. |
| **Identity** | The SDK manages an anonymous session. | The JWT identifies the user to the Netomi backend. |
| **Typical call** | `NetomiChat.shared.launch()` | `NetomiChat.shared.launch(jwt: "your-jwt-token")` |

> ℹ️ There is no separate "login" API. A user is treated as **authenticated** when you launch the chat with a valid JWT for a bot configured to require one; otherwise the session is a **guest** session.

### Identifying the user (both models)

You can attach your own user attributes to either a guest or an authenticated session using custom parameters. This personalizes the experience and forwards metadata to the AI backend — it does **not** authenticate the user on its own.

```swift
NetomiChat.shared.setCustomParameter([
    "user_id": "12345",
    "membership_level": "gold"
])
```

> ⚠️ Custom parameters are metadata, not credentials. For authenticated bots, identity is still established by the JWT. Do not put secrets in custom parameters. See **[Advanced](advanced.md)** for the full custom-parameter API.

### Switching users / logging out

When the signed-in user changes or logs out, call `clearChatSession()` so the next launch starts clean. This ends any active conversation, dismisses the chat UI if it is visible, and clears the stored session state:

```swift
NetomiChat.shared.clearChatSession()
```

Then launch again with the new user's JWT (authenticated) or with no JWT (guest).

---

## 🔐 JWT Authentication (Optional)

Pass a JWT when launching the chat if your bot is configured for authenticated sessions:

```swift
NetomiChat.shared.launch(jwt: "your-jwt-token")
```

- A JWT is required **only** if your bot is configured for authenticated sessions.
- Passing a JWT when not required is safely ignored.

### When is a JWT required?

- `launch(jwt:)`: Optional. Use when your bot requires authentication; otherwise pass `nil`.
- `launchWithQuery(_:jwt:)`: Optional. Same as `launch(jwt:)`.
- `launchAsync(jwt:)`: Optional. Async variant of `launch`.
- `launchWithQueryAsync(_:jwt:)`: Optional. Async variant with a prefilled query.
- `.reauthorizationSuccess`: Required if the session was started with JWT.
- `.reauthorizationFailure`: Optional. You can omit the JWT.
- `refreshToken(jwt:)`: Required. Replaces the JWT of a conversation started with a JWT. See [Refresh a JWT](#refresh-a-jwt).
- Other events: Optional. The JWT is ignored if it is not applicable.

### Refresh a JWT

Because an expiring JWT does not trigger a reauthorization request, your app is responsible for keeping the token current. Use `refreshToken(jwt:)` to replace the JWT of an active conversation before it expires. The SDK validates the new JWT with Netomi, stores it and reports the result through the returned `Result`. The conversation continues without interruption, and nothing is shown to the customer or sent to the bot.

#### Refresh a JWT or answer a reauthorization request?

| Situation | Who starts it | What to call |
| --- | --- | --- |
| Your app has a new JWT, usually because the current one is about to expire | Your app | `refreshToken(jwt:)` |
| A topic workflow needs authentication and the SDK emits `.reauthorizationRequest` | The SDK | `sendEventToSdk` with `.reauthorizationSuccess` or `.reauthorizationFailure`. See [Send Events to SDK](#send-events-to-sdk). |
| A guest customer signs in during a conversation | Your app or the workflow | `sendEventToSdk` with `.reauthorizationSuccess`. `refreshToken` does not support guest sign-in. |

Don't use both for the same token: the two calls run independently and do not cancel each other, so whichever finishes last wins.

#### Scheduling refreshes

- Refresh well before the JWT expires, not at the exact expiry time, so there is time for the request and at least one retry. For a 15-minute JWT, about 2–3 minutes before expiry is a practical starting point; adjust for network latency and your backend's response time.
- If a scheduled refresh cannot run while the app is in the background, check the token's expiry when the app returns to the foreground and refresh then.
- Do not refresh before the chat has been launched, or after the customer has signed out.
- When the customer signs out, call `clearChatSession()` and stop the refresh timer.
- Avoid overlapping refreshes, and make sure a delayed response from your backend never replaces a newer token with an older one. The SDK keeps only the latest `refreshToken` call (see `SUPERSEDED` below).

#### Parameters

- `jwt`: The new JSON Web Token. Required; an empty or whitespace-only value fails at once, without a network call.
- Returns `Result<Void, NCWErrorData>`:
  - `.success`: the new JWT was accepted and stored.
  - `.failure(NCWErrorData)`: the refresh failed. See [Refresh errors](#refresh-errors).

`refreshToken(jwt:)` is `async` and can be awaited from any task. The call runs to completion even if the calling task is cancelled.

#### Behavior

- **Only for conversations started with a JWT.** A conversation launched without a JWT (a guest) fails with `CONVERSATION_NOT_AUTHENTICATED` and stays a guest.
- **On success**, the SDK stores the new JWT and uses it for the rest of the conversation. The current conversation and user details are kept as they are: a refresh swaps the credential only, it never re-points the open session.
- **Same conversation only.** A refresh is for the conversation that is already open. If the conversation changes while the refresh is in flight, the call fails with `CONVERSATION_CHANGED` and nothing is stored. To start over with the new JWT, call `clearChatSession()` and launch again.
- **On failure**, nothing changes: the previous JWT and the conversation are kept, so the chat keeps working until the old JWT expires.
- **Silent to the bot.** Unlike `sendEventToSdk`, `refreshToken` sends nothing to the bot, on success or failure, raises no `error` event and emits no `reauthorization_response` event, sends no reauthorization webhook, and does not reload, reset or otherwise change the chat UI. The returned result is the only result.
- **Latest call wins.** If you call `refreshToken` again before the previous call finishes, the previous call ends with `SUPERSEDED` and its result is discarded. This applies to `refreshToken` calls only: a reauthorization started by the workflow (`sendEventToSdk` with `.reauthorizationSuccess`) runs independently and is not cancelled by a refresh, so if both are in flight the one that finishes last is the token the SDK keeps.
- **The token is all that changes.** A refresh does not re-arm invalid-token reporting. If the SDK has already raised the `error` event with `eventSubType` `invalid_auth_token_error` for the open chat (see [JWT rejected mid-chat](#jwt-rejected-mid-chat)), that report stays spent: a later rejection of the refreshed token is not reported to your app again. Answering a `.reauthorizationRequest` with `sendEventToSdk` does re-arm it.
- **Signing out cancels an in-flight refresh.** If `clearChatSession()` runs while a refresh is in flight, that refresh ends with `SESSION_CLEARED` and its token is not stored, so a late response can never revive a cleared session.
- **No token in errors.** Error messages never contain the JWT you passed or any other credential; they are masked the same way as [error events](#sensitive-values-in-error-events).
- If the server later rejects the stored token during the conversation, the [JWT rejected mid-chat](#jwt-rejected-mid-chat) handling still applies.

#### Refresh errors

Check `exceptionCode` and `statusCode`, not the message text. `statusCode` is optional, so check for `nil`.

| `exceptionCode` | `type` | `statusCode` | When | What to do |
| --- | --- | --- | --- | --- |
| `MISSING_JWT` | `invalid_argument` | `-1` | `jwt` is empty or whitespace. No network call is made. | Pass a valid JWT. |
| `NO_ACTIVE_CONVERSATION` | `invalid_state` | `-1` | There is no conversation, or it timed out from inactivity. | Nothing to refresh. Pass the new JWT to the next `launch`. |
| `CONVERSATION_NOT_AUTHENTICATED` | `invalid_state` | `-1` | The conversation was started without a JWT. | To sign in a guest, use `sendEventToSdk` with `.reauthorizationSuccess`. |
| `SUPERSEDED` | `invalid_state` | `-1` | A newer `refreshToken` call replaced this one. | Nothing; wait for the newer call's result. |
| `SESSION_CLEARED` | `invalid_state` | `-1` | The session was cleared (for example by `clearChatSession()`) while the refresh was in flight. | Nothing; the token was not applied. Pass the new JWT to the next `launch`. |
| `CONVERSATION_CHANGED` | `invalid_state` | `-1` | The conversation changed while the token was being refreshed, so the new token was not applied. | Don't retry. To use this JWT, call `clearChatSession()` and launch again with it. |
| `INVALID_RESPONSE` | `invalid_response` | `-1` | The backend accepted the token but answered without a usable result. | Retry later. |
| `nil` | `refresh_token_failed` | HTTP status, such as `401` | The backend rejected the request. | For `401`, get a new JWT from your backend. For other statuses, retry later. |
| `nil` | `refresh_token_failed` | `-1009`, `-1001`, `-1005` or `-1` | No network (`-1009`), timeout (`-1001`), connection lost (`-1005`) or another connection error (`-1`). | Retry with the same JWT once the device is back online. |

```swift
Task {
    switch await NetomiChat.shared.refreshToken(jwt: newJWT) {
    case .success:
        print("Token refreshed")

    case .failure(let error):
        if error.statusCode == 401 {
            // Token rejected: fetch a new JWT from your backend.
        } else if error.exceptionCode == "CONVERSATION_CHANGED" {
            // The conversation changed: the token was not stored. Don't retry it.
        } else if error.exceptionCode == "SUPERSEDED" || error.exceptionCode == "SESSION_CLEARED" {
            // Replaced by a newer call, or the session was cleared: nothing to do.
        } else {
            // Not authenticated, no conversation or a network error; retry later if needed.
        }
        print("Token refresh failed: \(error.localizedDescription)")
    }
}
```
---

## 🔔 Event Handling

The SDK communicates with your app in **two directions**:

- **SDK → app:** the SDK notifies you about chat activity, including opened,
  closed, reauthorization requested, and errors.
- **App → SDK:** you send the SDK a response or a custom event, such as the
  result of a reauthorization.

### Receive Events from SDK

Assign a handler to be called whenever the SDK emits an event:

> ℹ️ **Delivery is asynchronous.** `getEventUpdatesFromSDK` is always invoked on the main
> thread, but the call is deferred — the SDK operation that triggers an event (e.g. the
> chat opening, a message being sent) can return to its own caller before your closure
> actually runs. Don't assume the closure has fired by the time a triggering call
> completes. Events are still delivered in the exact order they occurred, even when
> triggered from different background threads — you never need to sort or de-duplicate
> based on arrival order.

```swift
NetomiChat.shared.getEventUpdatesFromSDK = { [weak self] event in
    guard let self else { return }

    let eventTypeKey = NCWPublicEventKeys.eventType.rawValue
    guard let typeString = event[eventTypeKey] as? String,
            let eventType = NCWPublicEvent(rawValue: typeString) else {
        return
    }

    let eventDataKey = NCWPublicEventKeys.eventData.rawValue
    let eventData = event[eventDataKey] as? [String: Any] ?? [:]

    // For `.customEvent`, the actual event name is nested inside `eventData`,
    // under the same `eventType` key — not on the outer `event` dictionary.
    let eventName = eventData[NCWPublicEventKeys.eventType.rawValue] as? String

    switch eventType {

    case .chatSdkInitialised:
        print("SDK initialized", eventData)

    case .reauthorizationRequest:
        Task { @MainActor in
            print("Reauthorization requested:", eventData)

            // Example:
            // Show your app’s authentication UI
            // After success/failure, notify the SDK using sendEventToSdk(...)
        }

    case .reauthorizationResponse:
        // `flow_completed` is false when the request failed or the server rejected the new JWT.
        let completed = eventData[NCWPublicEventKeys.flowCompleted.rawValue] as? Bool ?? false
        print("Reauthorization response received, completed:", completed)

    case .chatOpened:
        print("Chat opened")

    case .chatClosed:
        print("Chat closed")

    case .error:
        print("SDK error event:", eventData)
        // Initialization failures carry event_sub_type "initialization_error",
        // launch failures carry "launch_error". Details are in event_payload.
        // Sensitive values in the details are masked ("***") before delivery.
        // See "Initialization error events" and "Launch error events" below.

    case .customEvent:
        // Bot-driven custom events (e.g. a CALLBACK_EVENT sent from your bot flow) arrive here.
        print("Custom event received: \(eventName ?? "unknown") — payload:", eventData)

    default:
        break
    }
}
```

### Initialization error events

When `initialize(...)` fails, the SDK emits an `.error` event even if you did not pass an `errorHandler`. The event has the same details the handler receives:

```swift
case .error:
    let subType = eventData[NCWPublicEventKeys.eventSubType.rawValue] as? String
    if subType == "initialization_error" {
        let details = eventData[NCWPublicEventKeys.eventPayload.rawValue] as? [String: Any]
        print("Initialization failed:", details?["exceptionCode"] ?? "-", details?["statusMessage"] ?? "-")
    }
```

| Key | Description |
| --- | --- |
| `event_sub_type` | `initialization_error` for these events (`launch_error` for [launch errors](#launch-error-events)). Other `.error` events do not carry this value. |
| `event_payload` | Dictionary with `type`, `statusCode`, `statusMessage`, `error` and `exceptionCode`. Fields without a value are omitted. |
| `error_details` | A single readable summary string, for example `Code: 403 \| Bot reference ID is invalid or not found.`. |

> ℹ️ A failed initialization can also produce a general `.error` event describing the failed request. Use `event_sub_type` to tell the two apart. The values are listed in [Usage](usage.md#optional-handle-initialization-errors).

---

### Launch error events

When `launch(...)` cannot show the chat, the SDK emits an `.error` event even if you did not pass an `errorHandler`. It has the same details the handler receives, in the same format as [initialization error events](#initialization-error-events), with `event_sub_type` set to `launch_error`.

```swift
case .error:
    let subType = eventData[NCWPublicEventKeys.eventSubType.rawValue] as? String
    if subType == "launch_error" {
        let details = eventData[NCWPublicEventKeys.eventPayload.rawValue] as? [String: Any]
        print("Launch failed:", details?["exceptionCode"] ?? "-", details?["statusMessage"] ?? "-")
    }
```

### Sensitive values in error events

Error text can echo parts of a request or response. Before an `.error` event is delivered to `getEventUpdatesFromSDK`, the SDK replaces sensitive values in `error_details` and in the text fields of `event_payload` with `***`. This covers tokens, API keys, passwords and passphrases, authorization header values (Bearer, Basic and Digest), session identifiers, one-time and verification codes, AWS access key ids, signed URLs and their signing parameters (S3 `X-Amz-*` signing parameters, CloudFront `Signature`, `Policy` and `Key-Pair-Id`, GCS `X-Goog-Signature` and `X-Goog-Credential`, and any value under `presigned_url`, `signed_url` or `x-cdn-url`), passwords inside URLs (`https://user:password@host`), key material, cookies (`cookie`, `set-cookie`), credentials and user identifiers (`credentials`, `x-user-id`, `x-csrf-token`, `customer_id`, `bot_ref_id`), personal and financial data (`email`, `phone`, `phone_number`, `mobile_number`, `dob`, `date_of_birth`, `iban`, `routing_number`, `account_number`, `bank_account`, `pan`, `card_number`, `credit_card`, `creditCardNumber`, `expiry_date`, `cvv`, `cvc`, `ssn`), US identifiers (`social_security_number`, `tax_id`, `tin`, `itin`, `ein`, `driver_license`, `drivers_license`, `license_number`, `passport`, `passport_number`), health and insurance numbers (`medical_record_number`, `mrn`, `medicare_number`, `medicaid_number`, `mbi`, `insurance_id`, `policy_number`), postal addresses (`street_address`, `home_address`, `billing_address`, `shipping_address`, `mailing_address`, `zip_code`, `postal_code`), phone numbers, and Social Security numbers written as `123-45-6789` even with no key before them. Keys are matched in any case and with `-`, `_` or camelCase spelling (`Customer-Id`, `customerId` and `CUSTOMER_ID` are the same key), and even with a prefix (`user_token`, `dbPassword`, `userEmail`). Keys of three letters or fewer, such as `key`, `pin` and `pan`, and `phone` match only as a whole word, so fields such as `keyboard`, `span` or `microphone` are not masked. An unquoted `key=value` value is masked through any `,`, `)` or `}` in it; for passwords, cookies and postal addresses it is masked to the end of the line, for signed-URL keys the whole URL is masked, and for card, account, phone, Social Security and tax numbers the whole number is masked even when it contains spaces. The `errorHandler` of `initialize(...)` and `launch(...)` receives the same masked values, so the handler and the event stay identical.

| Before masking | You receive |
| --- | --- |
| `rejected token=abc123` | `rejected token="***"` |
| `Authorization: Bearer eyJhbGci...` | `Authorization: "***"` |
| `rejected Bearer abc123` (any length) | `rejected Bearer ***` |
| `x-api-key: abc123` | `x-api-key: "***"` |
| `Invalid token: eyJhbGci...` | `Invalid token: ***` |
| `https://admin:s3cret@db.example.com/path` | `https://admin:***@db.example.com/path` |
| `AKIAIOSFODNN7EXAMPLE rejected` | `*** rejected` |
| `password: hunter2` | `password: ***` |
| `call +1 415-555-2671` or `call (415) 555-2671` | `call ***` |
| `card_number=4111 1111 1111 1111` | `card_number="***"` |
| `Cookie: session=abc123; theme=dark` | `Cookie: "***"` |
| `presignedUrl=https://b.s3.amazonaws.com/f?X-Amz-Signature=abc&X-Amz-Date=20261117T000000Z` | `presignedUrl="***"` |
| `https://cdn.example.com/f?Expires=1700000000&Signature=abc&Key-Pair-Id=APKA1` | `https://cdn.example.com/f?Expires=1700000000&Signature="***"&Key-Pair-Id="***"` |
| `SSN on file 123-45-6789`, `taxId: 12-3456789` | `SSN on file ***`, `taxId: "***"` |
| `email: jane@example.com`, `customerId: C-42` | `email: ***`, `customerId: "***"` |
| `Invalid email: must contain @` | `Invalid email: must contain @` (unchanged) |
| `Invalid token: expired` | `Invalid token: expired` (unchanged) |
| Payload field `"token": "abc123"` or `"token": {"inner": "abc"}` | Same field, value `***` |

A masked `key=value` or `key: value` pair is usually written with quotes around the mask (`token="***"`). If you parse error text, expect the quotes. The exception is the `word: value` form of the ordinary words listed below, which is written without quotes (`password: ***`).

The event shape, `event_sub_type`, `conversation_id`, `statusCode` and `exceptionCode` are not changed, and text without sensitive values arrives as it was. Ordinary words such as `token`, `key`, `secret`, `password`, `jwt`, `policy`, `bucket`, `otp`, `pin`, `signature`, `passphrase`, `credentials`, `email`, `phone`, `pan`, `dob` or `passport` always hide the value after them in `name=value` or quoted JSON (`"name": "value"`) form. In `name: value` form they hide it only when it looks like a credential or personal data: quoted, containing a digit, 20 or more characters long, or, after `email`, containing `@`. Descriptive text such as `Missing key: botId` or `Invalid email: must contain @` therefore stays readable. Phone numbers are masked only when they are phone-shaped (an international `+` number, or `415-555-2671`, `415.555.2671`, `415 555 2671`, `(415) 555-2671`, optionally with a `+<country>` or `1` prefix) and hold at least 7 digits. Timestamps and offsets (`2026-11-13T10:00:00+05:30`), IP addresses, UUIDs, version strings and plain digit runs such as order numbers stay readable, and so does a card number with no `card_number`-style key before it. The same rules apply to the SDK's console logs.

Key names match in any case and with `-`, `_` or camelCase spellings (`api_key`, `apiKey` and `X-API-Key` are the same key). Values the SDK cannot inspect, such as raw binary data inside an event payload, arrive as `***`. Event text and payloads are always delivered, masked rather than dropped.

---

#### JWT rejected mid-chat

When the server rejects the user's JWT (HTTP 401) during an active chat, the SDK sends an `error` event, then shows its session-expired alert and closes the chat. This applies to any request the chat sends, including messages, feedback, surveys, restart and closing an external-link webview. If the user is ending the chat themselves, the chat ends as usual and you still get the `error` event, but no alert is shown. If the End Chat request itself is rejected, the chat closes straight away without waiting for the bot's reply, so the end-chat survey is not shown. If the user's answer to the end-chat survey, or their skip, is rejected, the chat also closes straight away and `.surveySubmitted` / `.surveySkipped` is not sent: you get only the `error` event.

- Sent before the alert, once per chat even if several requests fail together.
- After a successful reauthorization, a later rejection sends the event again and shows the alert. If the alert is already showing, a late rejection from an earlier request is ignored.
- If the server rejects the JWT you sent with `.reauthorizationSuccess`, you get `.reauthorizationResponse` with `flow_completed` set to `false`, then this `error` event, then the alert. Don't treat that `.reauthorizationResponse` as a completed reauthorization.
- `event_sub_type`: `invalid_auth_token_error`. Use this stable value for error handling, logging and analytics.
- `error_details`: the server's message, or a fixed text starting with `JWT rejected (401)`. Don't match on it.
- `conversation_id`: included when a conversation exists.

```swift
case .error:
    let subType = eventData[NCWPublicEventKeys.eventSubType.rawValue] as? String
    let details = eventData[NCWPublicEventKeys.errorDetails.rawValue] as? String
    if subType == "invalid_auth_token_error" {
        // Log `details` and re-authenticate the user before the next launch.
    }
```

#### Attachment clicked

The SDK sends `attachment_clicked` when the user taps the attach button in the chat input and the attachment options sheet opens.

- Sent once per sheet that opens. Taps while the sheet is already open or closing do not send it again.
- Not sent when the sheet cannot open, for example when file sharing is disabled for the bot.
- Upload buttons inside forms open the same sheet but do not send this event.

```swift
case .attachmentClicked:
    // One event per opened attachment sheet; safe to count directly in a funnel.
    print("Attachment options opened")
```

---
### Send Events to SDK

Use `sendEventToSdk(type:eventName:jwt:data:)` when the SDK expects a response from the host app, such as JWT reauthorization. You can also use it to send a supported custom event.

> 🔁 **Reauthorization flow:** the SDK emits `.reauthorizationRequest`, your
> app re-authenticates the user, then your app responds with
> `.reauthorizationSuccess` (with a fresh JWT) or `.reauthorizationFailure`.

#### Reauthorization Success

```swift
do {
    try NetomiChat.shared.sendEventToSdk(
        type: .reauthorizationSuccess,
        jwt: "eyJhbGciOi...",   // Required for reauthorization success
        data: ["conversation_id": "12345"]
    )
} catch {
    print("Failed: \(error)")
}
```

#### Reauthorization Failure

```swift
do {
    try NetomiChat.shared.sendEventToSdk(
        type: .reauthorizationFailure,
        data: ["reason": "user_cancelled"]
    )
} catch {
    print("Failed: \(error)")
}
```

#### Custom Event

```swift
do {
    try NetomiChat.shared.sendEventToSdk(
        type: .custom,
        eventName: "html_state_update",
        data: [
            "status": "submitted",
            "custom_attributes": [
                "formId": "feedback_form"
            ]
        ]
    )
} catch {
    print("Failed: \(error)")
}
```

#### Parameters

- `type`: Event category sent to the SDK.
- `eventName`: Required only when `type` is `.custom`.
  - Must be non-empty.
  - Must not use reserved SDK event names such as `reauthorization_success`, `reauthorization_failure`, or `custom`.
- `jwt`: An **optional JSON Web Token**.
  - Required for `.reauthorizationSuccess`.
  - Ignored if not applicable.
- `data`: A JSON-serializable dictionary for additional payload. Defaults to `[:]`.
  - Values must be compatible with JSON serialization.

### 📚 Supported Event Types

| Event Type | Description |
| --- | --- |
| `.reauthorizationSuccess` | Reauthorization completed successfully. |
| `.reauthorizationFailure` | Reauthorization failed. |
| `.custom` | Vendor/app-specific event. Requires `eventName`. |

To refresh a JWT without sending an event, use [`refreshToken(jwt:)`](#refresh-a-jwt).

---

### ➡️ Related

- Launch the chat (with or without a JWT) → **[Usage](usage.md)**
- Pass extra metadata or custom headers → **[Advanced](advanced.md)**
- JWT handling, consent, and PII → **[Security and access](security.md)**
- Auth or event issues? → **[Runbook](runbook.md)**
