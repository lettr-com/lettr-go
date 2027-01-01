# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.0] - 2027-01-01

### Added

- **`Region` on the auth check response** - the data region of the team's account, `"eu"` or `"us"`. Empty when the API does not send it.

## [1.7.0] - 2026-11-05

### Added

- **`IsRateLimited(err)` and `IsQuotaExceeded(err)`** - predicates for the 429 family, matching `IsNotFound` and friends. Before this a caller had to type-assert `*lettr.Error` and switch on `ErrorCode` themselves. The two are split on purpose because they need opposite handling: `IsRateLimited` (`rate_limit_exceeded`, or a 429 with no code) is transient, so wait `Error.RetryAfter` seconds and retry. `IsQuotaExceeded` (monthly `quota_exceeded`, `daily_quota_exceeded` or `hourly_quota_exceeded`) will keep failing until the quota window resets, so a retry loop gets nowhere. A 429 with a code the SDK does not know matches neither, so it is never mistaken for something safe to retry.
- **`ErrorCodeRateLimitExceeded`, `ErrorCodeQuotaExceeded`, `ErrorCodeDailyQuotaExceeded`, `ErrorCodeHourlyQuotaExceeded`** - the 429 error codes as constants, so you can tell the quota windows apart.

## [1.6.0] - 2026-09-22

Scheduled emails are now Lettr's own objects rather than pass-through provider transmissions. SparkPost retired per-transmission GET and DELETE, so Lettr holds a scheduled email in its own store and hands it over only when it is due. That is what makes the rest of this entry possible: the schedule can be listed, read back the instant it is created, and cancelled - none of which the previous arrangement could do reliably. **This section contains breaking changes**, all of them in the scheduled-email types.

### Added

- **Legacy provider states as named constants** — `ScheduledStateSubmitted`,
  `ScheduledStateGenerating`, `ScheduledStateDelivered`, `ScheduledStateBounced`,
  all deprecated. `GetScheduled` reports them only on the legacy read path,
  which answers from delivery events in the provider's vocabulary rather than
  Lettr's. Go's string-typed state decoded them fine already; this just means
  you can name what you are comparing against. The equivalent gap threw or
  returned null in two of the other SDKs.

- **`client.Emails.ListScheduled()`** - the emails currently waiting to go out, filtered by `Status` and paginated with `PerPage`/`Page`. There was no way to ask this before: a caller had to remember every `request_id` it had ever scheduled, because nothing would tell it what was still pending. Pass nil params for the API's defaults (25 per page, page 1).
- **`ScheduledEmailState`** with `ScheduledStateScheduled`, `ScheduledStateSending`, `ScheduledStateSent`, `ScheduledStateCancelled` and `ScheduledStateFailed`, plus `IsCancellable()`.

  These five are Lettr's own lifecycle, authoritative from the moment of scheduling, and they replace the provider transmission states that used to leak through. `IsCancellable()` is only true for `scheduled`: past that the email is with the provider, which offers no per-message recall, so a cancel would come back a 409. It is a defined string type, so comparing `State` against a plain `"scheduled"` literal still compiles.
- **`ScheduledEmail.Accepted`, `.Rejected`, `.Tag` and `.FailureReason`.** `Accepted` is the honest answer to "is this still going out": it is the recipient count while scheduled and **drops to 0 once cancelled**, so a cancelled email can never read back as accepted. `FailureReason` is set only in `ScheduledStateFailed` and says why the hand-off was given up on.

### Changed

- **Breaking: `ScheduleEmailResponse.Data` is now the full `ScheduledEmail`,** not the three-field `{RequestID, Accepted, Rejected}` that `ScheduleEmailData` held. Scheduling now answers with the object it created, so there is no read-back call just to learn the state of something you scheduled a millisecond ago. `ScheduleEmailData` is removed - nothing returns that shape any more.
- **Breaking: `CancelScheduledResponse` gained `Data ScheduledEmail`.** It used to carry nothing but a message, which left the caller to trust it. The cancelled email now comes back with `State: ScheduledStateCancelled` and `Accepted: 0`.
- **Breaking: `ScheduledTransmission` is renamed `ScheduledEmail`** and kept as a deprecated alias, so existing references still compile. `TransmissionID` is now `*string` and `Subject` is `*string`, both because the API genuinely returns null for them; `State` is now `ScheduledEmailState`.

  **Two ids now, and they are not interchangeable.** `RequestID` (`sch_…`) is Lettr's own id and the only thing `GetScheduled` and `CancelScheduled` accept. `TransmissionID` is the provider's, **nil until the email is actually sent**, and it is the value that arrives on your **webhook events** - so it is what correlates a scheduled email with the webhooks it eventually produces. Correlating on `RequestID` will never match a webhook.
- **Breaking: `GetEmailResponse.Data` is now `EmailDetail`,** a type of its own with exactly the fields `GET /emails/{id}` returns. It is field-for-field what `ScheduledTransmission` used to be, so code reading `client.Emails.Get(...)` results is unchanged unless it named the type explicitly - in which case swap `ScheduledTransmission` for `EmailDetail`.

  The two endpoints had been sharing one struct on the assumption that a scheduled email and a sent one were the same object. They are not any more, and merging them would have put `RequestID`, `Accepted` and `FailureReason` on a sent email where they are structurally always empty. Note also that `EmailDetail.State` is derived from the events that arrived (`delivered`, `bounced`, …) and is a different vocabulary from `ScheduledEmailState`.

### Fixed

- **`GetScheduled` fills in `RequestID` when the API answers in the pre-rework shape.** A provider transmission id stored before Lettr owned the schedule still resolves, but it is answered from delivery events, and that shape has no `request_id` key at all - so `RequestID` would silently decode as `""` for an email the caller had just asked for by id. It now falls back to the id you passed, so `RequestID` always holds the id that addresses the email in front of you.
- The scheduling window on `ScheduleEmailRequest.ScheduledAt` is documented as 5 minutes to **30 days**. It said 3 days, which has not been the limit since Lettr took ownership of the schedule, and a caller trusting the comment would have refused sends the API accepts.

## [1.5.0] - 2026-09-10

Brings this client level with lettr-php: template modules, the folders endpoint, preparation status, and idempotent sends. Everything is additive - code written against 1.4.1 keeps compiling and sends identical requests.

### Added

- **`client.Folders.List()`** - the folders templates are filed into, each with its `Purpose` and `TemplatesCount`. This is what `CreateTemplateRequest.FolderID` was missing: nothing else returned a folder id, so a caller either omitted it and accepted whichever folder the API picked, or hardcoded an integer read out of an app URL. Read-only, because deleting a folder moves or deletes the templates inside it.
- **`TemplatePurpose`** (`PurposeTransactional`, `PurposeCampaign`) on `CreateTemplateRequest`, on every template response, and as a `ListTemplatesParams` filter. `IsCampaign()` reads it, treating an empty value - from an API that predates the field - as transactional.
- **`TemplatePreparationStatus`** (`PreparationPending`, `PreparationReady`, `PreparationFailed`) on every template response, with `Settled()`.

  `Settled()` rather than `Ready()` on purpose: this answers "is what I sent what will go out", not "can I send this". After an *update* the previous render stays in place, so a pending template is still sendable - it is serving the old content. An empty status counts as settled, because on an API that predates the field every template with HTML was simply usable.
- **`ListTemplatesParams.FolderID`** - one `PerPage: 100` call reconciles a whole bulk import instead of a detail call per template, each dragging the full HTML payload against the same rate limit. A folder outside the resolved project is a 404, not an empty list, so a typo cannot be misread as "nothing is there yet".
- **`WithIdempotencyKey`** on `Emails.Send`, as a variadic option - existing two-argument calls are unaffected. Reuse the key when you retry and the API returns the original result instead of delivering a second email; `SendEmailData.Replayed` says when that happened.

  ```go
  resp, err := client.Emails.Send(ctx, params, lettr.WithIdempotencyKey("order-12345"))
  resp.Data.Replayed // true → replayed an earlier send, no second email went out
  ```

  You choose the key; the SDK never generates one. It only works if both attempts use the same value, and the SDK does not retry - one `Send` is one HTTP request - so the retry is yours. A malformed key returns an error **before any request goes out**; `IsValidIdempotencyKey` is exported for callers deriving keys from their own ids.
- **`IsIdempotencyInProgress`** and **`IsIdempotencyConflict`**, because one is safe to retry and the other is not. The first should be retried with the *same* key after `Error.RetryAfter` seconds; the second means that key was used with a different payload and will fail identically forever.
- **`Error.RetryAfter`** - the `Retry-After` header in seconds, when the API sent one.

### Notes

- Keys are scoped per team **and** API key, so the same string through a different API key is a different key. The provider retains one for 24 hours.

## [1.4.1] - 2026-08-15

### Fixed

- Corrected the segment condition documentation on `SegmentConditionGroup`: conditions **within a group** are joined by `OR`, and **groups** are joined by `AND` — i.e. `(A OR B) AND (C OR D)`. The previous comment stated the inverse. No behaviour change — the API has always evaluated segments this way, and no code paths were touched. Worth a read if you built a segment against the old description, since it may target a wider or narrower audience than you intended.

## [1.4.0] - 2026-08-14

Covers the reworked bulk contact import (TPL-2105) and the duplicate-create fix. Everything here is additive — code written against 1.3.0 keeps compiling and sends the exact same payloads.

### Added

- **Per-contact bulk create.** `BulkCreateAudienceContactsRequest` gains a `Contacts []BulkAudienceContactRow` field: one row per contact, each with its own `Properties`, `ListIDs` and `Topics`. It is the alternative to the original flat `Emails` slice — exactly one of the two must be filled in.

  ```go
  resp, err := client.Audience.Contacts.BulkCreate(ctx, &lettr.BulkCreateAudienceContactsRequest{
      Contacts: []lettr.BulkAudienceContactRow{
          {Email: "cara@example.com", Properties: map[string]string{"plan": "pro"}},
          {Email: "dan@example.com", Topics: []lettr.AudienceTopicSubscription{
              lettr.UnsubscribeTopic("01h-promos"),
          }},
      },
      ListIDs: []string{"01h-everyone"},
  })
  ```
- New request types `BulkAudienceContactRow` and `AudienceTopicSubscription`, with the `SubscribeTopic(id)` / `UnsubscribeTopic(id)` constructors and the `TopicOptIn` / `TopicOptOut` constants.

  These say what a request should *do* with a topic, and are deliberately separate from a topic's `DefaultSubscription`, which describes how the topic behaves for a contact that says nothing. An opt-out on a topic whose default is opt-out suppresses the auto-subscription in the same request instead of needing a second call.
- **Batch-wide `ListIDs` and `Topics`,** plus `UpdateExisting`, on `BulkCreateAudienceContactsRequest`. Batch-wide lists and topics are unioned into every row; a row-level property key or opt-out wins over the batch-wide value. `UpdateExisting: true` merges properties (submitted keys overwrite, absent keys are preserved) and allows dropping a subscription. It is `omitempty`, so a legacy request stays byte-identical on the wire.
- **Bulk create now reports what happened per row.** `BulkCreateAudienceContactsData` gains `Updated`, `ErrorCount`, `Errors` (`[]BulkAudienceContactError` — `Index`, `Email`, `ErrorCode`, `Error`) and `Contacts` (`[]BulkAudienceContactRef` — `ID`, `Email`, `Created`), plus the methods `HasErrors()`, `ContactIDs()` and `IDFor(email)`. `Created` and `AlreadyExisted` keep their exact meaning, and the new fields decode to zero values against an API deployment that predates the change.

  A bulk create can **partially succeed**: rows that fail validation are skipped and returned in `Errors` while the rest of the batch commits, and the call still returns HTTP 201. A nil error does not mean every row landed — check `Data.HasErrors()`.

  Note that `AlreadyExisted` and `Updated` overlap by design. They answer different questions ("was the address already in the audience?" vs "did this request change the contact?"), so they do not sum to the row count: a contact that already existed and got attached to a list is counted in both.
- `BulkContactError*` constants for the per-row skip reasons (`missing_email`, `invalid_email`, `invalid_property_value`, `unknown_property_key`, `unknown_list`, `unknown_topic`, `invalid_topic_subscription`). `BulkAudienceContactError.ErrorCode` is a plain `string`, so a code added server-side is still readable.
- **Bulk topic subscribe/unsubscribe** — two methods on `client.Audience.Contacts`, mirroring the existing `BulkAttachToLists` / `BulkDetachFromLists` pair:
  - `BulkSubscribeToTopics(ctx, *BulkContactsTopicsRequest)` — `POST /audience/contacts/topics/bulk`, returns `Subscribed`, `AlreadySubscribed`, `TotalPairs`.
  - `BulkUnsubscribeFromTopics(ctx, *BulkContactsTopicsRequest)` — `DELETE /audience/contacts/topics/bulk` with a request body, returns `Unsubscribed`, `TotalPairs`. Pairs that do not exist are ignored.

  Both process every `ContactIDs` × `TopicIDs` combination (up to 1000 × 50). Pass `Data.ContactIDs()` from a bulk create — no ID lookup needed.
- `IsConflict(err)` and `IsContactAlreadyExists(err)` helpers, alongside the existing `IsNotFound` / `IsValidationError` / `IsUnauthorized`, plus the `ErrorCodeResourceAlreadyExists` constant.

### Changed

- Creating a contact whose email already exists now comes back as a 409 with `error_code: "resource_already_exists"`, detectable via `IsContactAlreadyExists(err)`. The API previously let this escape as HTTP 500 with the misleading `send_error` code, which names email delivery — not involved unless double opt-in is supplied. **If your retry policy retries 5xx, duplicate creates are no longer retried** — which was pointless anyway. Any error mapping or docs of yours that name `send_error` for this endpoint should be corrected.

  The returned error is still a plain `*Error`, so existing type assertions and error handling are unaffected.
- `BulkCreateAudienceContactsRequest.Emails` is now `omitempty`, so it is left out of the payload when the `Contacts` shape is used. A request that sets `Emails` serializes exactly as before.

## [1.3.0] - 2026-05-28

Adds bindings for the `/campaigns/*` resource.

### Added

- `client.Campaigns` service for the `/campaigns/*` endpoints, with methods: `List`, `Get`, `ListEvents`, `Send`, `Schedule`, and `Unschedule`. The campaigns API is read- and lifecycle-action-only (no create/update/delete); `Send`/`Schedule`/`Unschedule` require a non-sandbox key.
- Typed string constants for campaign enums: `CampaignStatus*` (`draft`, `scheduled`, `preparing`, `in_review`, `sending`, `sent`, `failed`) and `CampaignEventType*` (`injection`, `delivery`, `bounce`, `spam_complaint`, `open`, `click`, `list_unsubscribe`).
- `ListEvents` uses cursor-based pagination: `ListCampaignEventsData.NextCursor` is non-nil while more pages remain and nil once exhausted.
- `Schedule` rejects a nil `*ScheduleCampaignRequest` with a clear client-side error instead of sending the body literal `null` to the server.

### Changed

- Bumped `Version` const to `1.3.0` (affects User-Agent header).

## [1.2.0] - 2026-05-26

Adds bindings for the `/audience/*` resource and tolerance for PHP-style empty-map serialization.

### Added

- `client.Audience` service for the `/audience/*` endpoints, with nested sub-services for `Lists`, `Contacts`, `Topics`, `Properties`, and `Segments`. Covers CRUD, bulk operations, and contact↔list/topic attachments.
- Typed string constants for audience enums: `ContactStatus*`, `TopicDefaultSubscription*`, `TopicVisibility*`, `PropertyType*`, and `SegmentOperator*`.
- `ContactProperties` named map type for `AudienceContact.Properties`, with a tolerant `UnmarshalJSON` that accepts the PHP/Laravel empty-associative-array form (`"properties": []`) as well as the canonical object form (`"properties": {...}`).
- Tolerant `UnmarshalJSON` on `Error`: a 422 response carrying `"errors": []` (or `null`) now decodes to an empty `Errors` map instead of failing with a confusing `cannot unmarshal array into Go struct field` decode error. The `Errors` field type is unchanged.
- `NullString` tri-state helper for nullable PATCH fields (`UpdateAudienceTopicRequest.Description`, `UpdateAudiencePropertyRequest.FallbackValue`, `UpdateAudienceSegmentRequest.ListID`). Field names and zero-value semantics mirror `database/sql.NullString`: nil pointer omits the field, `&NullString{}` (zero value) sends JSON null, and `NewNullString("x")` (or `&NullString{Valid: true, String: "x"}`) sends the string.

### Changed

- Bumped `Version` const to `1.2.0` (affects User-Agent header).

## [1.1.0] - Unreleased

Sync with the updated webhook contract.

### Added

- `URL` field on `UpdateWebhookRequest` matching the new `PUT /webhooks/{id}` schema.
- Exported event-type constants (`EventMessageDelivery`, `EventEngagementClick`, `EventUnsubscribeList`, …) covering the namespaced webhook event names.

### Changed

- Webhook event strings are now namespaced (`message.delivery`, `engagement.click`, …) on both request and response sides. The `[]string` field types are unchanged; callers must update string values they pass.
- Bumped `Version` const to `1.1.0` (affects User-Agent header).

### Deprecated

- `UpdateWebhookRequest.Target` — use `URL` instead. The field continues to serialize as `target` for now and will be removed in a future major release.

## [1.0.0] - 2026-04-20

First stable release. The public API is now committed to Semantic Versioning — breaking changes will require a new major version. No code changes from [0.3.0].

### Changed

- Bumped `Version` const to `1.0.0` (affects User-Agent header).

## [0.3.0] - 2026-04-20

Re-synced the SDK with upstream OpenAPI spec changes ([`1e1c08a`](https://github.com/TOPOL-io/lettr/commit/1e1c08a509b7bfe8a893febac05950157ad964f8)).

### Changed

- **Breaking:** `ListEmailsResponse.Success` and `ListProjectsResponse.Success` fields removed; the API no longer returns a top-level `success` flag. Callers should check for a non-nil `error` instead.
- Bumped `Version` const to `0.3.0` (affects User-Agent header).

## [0.2.0] - 2026-04-18

Synchronized the SDK with the full Lettr OpenAPI specification.

### Added

- **Email events** endpoint: `Emails.ListEvents` (`GET /emails/events`) with filtering by event types, recipients, transmissions, bounce classes, and date range.
- **Scheduled emails**: `Emails.Schedule`, `Emails.GetScheduled`, `Emails.CancelScheduled`.
- **Domain verification**: `Domains.Verify` (`POST /domains/{domain}/verify`) with DKIM/SPF/DMARC/CNAME validation results.
- **Webhook CRUD**: `Webhooks.Create`, `Webhooks.Update`, `Webhooks.Delete`.
- **Template CRUD**: `Templates.Get`, `Templates.Update`, `Templates.Delete`, `Templates.GetMergeTags`, `Templates.GetHtml`.
- **Projects service**: new `client.Projects` with `List` method.
- New fields on `SendEmailRequest`: `Cc`, `Bcc`, `AmpHtml`, `ReplyTo`, `ReplyToName`, `Tag`, `Headers`.
- Extended `EmailEvent` with click/open event fields (`TargetLinkURL`, `TargetLinkName`, `UserAgent`, `UserAgentParsed`, `GeoIp`, `IpAddress`, `BounceClass`) and many additional CommonEventProperties fields.
- New supporting types: `UserAgentParsed`, `GeoIp`, `DomainCNAME`, `DomainVerificationView`, `DmarcValidationResult`, `SpfValidationResult`, `DomainDnsVerificationView`, `ScheduledTransmission`, `TemplateDetail`, `MergeTagChild`, `Project`.
- `DomainDetail` extended with `SpfStatus`, `DmarcStatus`, `DnsProvider`, `IsPrimaryDomain`.
- `MergeTag` extended with `Type` and `Children`.
- `CHANGELOG.md` and `RELEASING.md`.

### Changed

- **Breaking:** `Emails.Get` signature now accepts an optional `*GetEmailParams` for date-range filtering. Existing callers must pass `nil`.
- **Breaking:** `Webhook.EventTypes` changed from `[]string` to `*[]string` to distinguish "all events" (nil) from "no events" (empty slice), per spec.
- **Breaking:** `ListEmailsResponse.Data` now has an `Events` wrapper matching the spec (`Data.Events.Data`, `.TotalCount`, `.From`, `.To`, `.Pagination`). Previously decoded as empty because the struct shape did not match the API response.
- **Breaking:** `ListEmailEventsResponse.Data` now has the same `Events` wrapper for the same reason.
- **Breaking:** `GetEmailResponse.Data` is now `ScheduledTransmission` (fields `TransmissionID`, `State`, `Recipients`, `NumRecipients`, `Events[]`, etc.), matching the spec's shared transmission-detail shape. The old `GetEmailData` type has been removed.
- `ListEmailsResponse` now exposes the top-level `Success` field defined by the spec.
- **Breaking:** `EmailEvent.RcptMeta` type changed from `map[string]interface{}` to `interface{}`. The spec allows either an object (list-email items) or an array (event-stream payloads), or null; the old type failed to decode the array variant. Callers must type-assert to `map[string]interface{}` or `[]interface{}`.
- Bumped `Version` const to `0.2.0` (affects User-Agent header).

## [0.1.0] - Initial release

### Added

- Core `Client` with bearer-token authentication.
- `Emails` service: `Send`, `List`, `Get`.
- `Domains` service: `List`, `Get`, `Create`, `Delete`.
- `Webhooks` service: `List`, `Get`.
- `Templates` service: `List`, `Create`.
- `HealthCheck` and `ValidateAPIKey` on the client.
- Structured `Error` type with `IsNotFound`, `IsValidationError`, `IsUnauthorized` helpers.
