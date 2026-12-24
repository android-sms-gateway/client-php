# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### New Features

#### Webhook event constants

- **`message:*` events and `sms:data-received`** — `WebhookEvent` gains `MESSAGE_SENT` (`message:sent`), `MESSAGE_DELIVERED` (`message:delivered`), `MESSAGE_FAILED` (`message:failed`), `MESSAGE_CANCELLED` (`message:cancelled`), and `SMS_DATA_RECEIVED` (`sms:data-received`), each with a typed factory (`WebhookEvent::MESSAGE_SENT()`, etc.) accepted by `FromValue()`. The legacy `SMS_SENT`, `SMS_DELIVERED`, `SMS_FAILED`, and `SMS_CANCELLED` constants are marked `@deprecated` in favor of the `message:*` equivalents.

## [2.6.4] - 2026-11-26

### New Features

#### Devices

- **`DeviceState` enum** — `Device` now exposes an optional state (`State(): ?DeviceState`) parsed from the API response, with values `Active` and `Disabled` (`DeviceState::ACTIVE()` / `DeviceState::DISABLED()`, also via `DeviceState::FromValue()`).

## [2.6.3] - 2026-10-17

### New Features

#### Messages

- **`createdAt` on message state** — `MessageState::CreatedAt()` returns the API-provided creation timestamp when present (null otherwise).

## [2.6.2] - 2026-09-28

### New Features

#### Outgoing MMS

- **Outgoing MMS support** — pass an `MmsMessage` (instead of a text string) to `Message` or `MessageBuilder` to send an MMS with an optional subject, body, and attachments:
  ```php
  $mms = new MmsMessage('Subject', 'Body', [
      new MmsAttachment('image/png', base64_encode($bytes), 'photo.png'),
  ]);
  $message = (new MessageBuilder($mms, ['+15550100']))->build();
  ```
  Attachments carry a MIME type, base64-encoded data, and an optional filename; null subject, text, and filename are omitted from the request body. MMS fields are encrypted when an `Encryptor` is set, and an MMS message is mutually exclusive with an SMS text body on the wire.

## [2.6.1] - 2026-09-23

### Bug Fixes

- **Message priority always serialized** — a message's `priority` is now always included in the JSON body (defaulting to `0` when unset), matching the wire format of the other official SDKs.

## [2.6.0] - 2026-08-19

### New Features

#### Inbox refresh and batch webhooks

- **`RefreshInbox` with `InboxRefreshRequest`** — refresh the inbox and choose how webhook events are delivered with `WebhookDelivery` (`Disabled`, `Individual`, or `Batch`). `RequestInboxExport` is deprecated in favor of it.
- **Batch webhook events** — `sms:batch:received`, `sms:batch:data-received`, `mms:batch:received`, and `mms:batch:downloaded` events with typed payload classes (`SmsBatchReceivedPayload`, `SmsBatchDataReceivedPayload`, `MmsBatchReceivedPayload`, `MmsBatchDownloadedPayload`).