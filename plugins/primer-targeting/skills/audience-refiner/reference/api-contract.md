# Audience API-key contract

Generated from the primer-platform Zod/OpenAPI source the server serves — the mechanical shape
of the 19 API-key operations the `audience-refiner` skill and its `bin/primer` CLI drive. Do not
edit by hand; after the source schemas change, regenerate:

```bash
UPDATE_API_CONTRACT_MD=1 TS_NODE_TRANSPILE_ONLY=1 npm run test -w @primer/primer-platform -- tests/skillsMarketplace/apiContract.test.ts
```

Usage and judgment — which CLI verb maps to which endpoint, when to poll, what to send, auth and
rate limits — live in `SKILL.md` and `reference/configuration.md`, not here.

## Endpoints

### `GET /audiences`

List the organization's audiences. Supports pagination (offset/limit), sorting (sort/order), and filtering by name, status, destinations, creator, type, error, and favorite.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `offset` | no | string | `"0"` | Used for paginating. How many entries should be skipped. |
| `query` | `limit` | no | string | `"50"` | Used for paginating. How many entries should be returned after the offset, at most 500. |
| `query` | `ids` | no | string |  | Comma-separated list of 1 to 1000 audience ids. Lists only those of the organization's audiences; the other filters still apply. |
| `query` | `sort` | no | enum(`name`, `size`, `status`, `updated_at`, `created_by`, `created_at`) |  | Property name of the sorting. |
| `query` | `order` | no | enum(`ASC`, `DESC`) |  | Order rule for the sorted property. |
| `query` | `name` | no | string |  | Full or partial name of the search audience |
| `query` | `status` | no | string |  | Specifies a filter for audiences based on their status. This field accepts an array of status values, allowing for the selection of audiences that match any of the provided statuses. The statuses should be separated by commas when used in a query parameter. |
| `query` | `destinations` | no | string |  | Specifies a filter for audiences based on their destinations. This field accepts an array of destinations values, allowing for the selection of audiences that match any of the provided destinations. The statuses should be separated by commas when used in a query parameter. |
| `query` | `createdBy` | no | string | `""` | Specifies a filter for audiences based on their created by. This field accepts an array of created by values, allowing for the selection of audiences that match any of the provided created by. The created by should be separated by commas when used in a query parameter. |
| `query` | `error` | no | enum(`true`, `false`) |  | Include only audiences with error |
| `query` | `favorite` | no | enum(`true`, `false`) |  | Include only user favorited audiences |
| `query` | `type` | no | string |  | Filter audiences by type. Accepts a comma-separated list of audience types; when omitted, every type except ICP definitions is returned. |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | List of audiences matching the filter, sorting and page | { `paginationDetails`, `audiences` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Audience |  |

### `POST /audiences`

Create or Duplicate an audience. With an API key, filters are checked before anything is saved: a field that doesn't exist, an operator the field doesn't take, more values than the field allows, a value or label that doesn't name exactly one of the values Primer holds for the field (industry, seniority, locations and the like), or that couldn't be checked just then, a CRM filter whose CRM isn't connected or whose field isn't synced, a boolean that isn't true or false, a list that hasn't finished importing, or an empty or repeated filter. A location is its exact label, such as `California, United States`, or an object of city, state and country, kept as sent. A job title matched with is / is not is saved as its standard job title, or as sent when it has none; values of other fields, typed-in ones such as keywords included, are kept as sent. Any of these returns 400 with `problems`: one entry per filter and reason (`filterId`, `field`, `kind`, and the `values` or `candidates` to fix), so the request can be sent again without them.

**Parameters**

None.

**Request Body**

Content-Type `application/json`: { `name`, `destinations`, `source_criteria`, `initial`, `chat_id`, `chat_answer`, `type`, `entity_type` }.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `chat_answer` | no | { `chat_id`, `message_id`, `list`, `instead`, `update` } |  | The chat list answer this audience is saved from, and `list`, which of its separate lists; one audience per list and type |
| `chat_answer.instead` | no | enum(`true`) |  | Save a new audience in place of the one this list updated; that one goes back to its earlier filters |
| `chat_answer.update` | no | enum(`true`) |  | Apply the answer's own list filters (the body's source_criteria are ignored) to the saved audience it asked about, and return it |
| `chat_id` | no | string |  | Chat ID to link with this audience when the chat was started before the audience existed |
| `destinations` | no | { `meta`, `google`, `linkedIn`, `reddit`, `dv360`, `microsoft`, `twitter`, `vibe`, `tiktok`, `salesforce`, `csv`, `slack`, `webhook` } | `{}` | Specifies the destinations for the audience, detailing where the audience data is utilized or exported. |
| `destinations.csv` | no | boolean |  | Indicates whether CSV export is selected as a destination for the audience. |
| `destinations.dv360` | no | boolean |  | Indicates whether DV360 is selected as a destination for the audience. |
| `destinations.google` | no | boolean |  | Indicates whether Google is selected as a destination for the audience. |
| `destinations.linkedIn` | no | boolean |  | Indicates whether LinkedIn is selected as a destination for the audience. |
| `destinations.meta` | no | boolean |  | Indicates whether Facebook is selected as a destination for the audience. |
| `destinations.microsoft` | no | boolean |  | Indicates whether Microsoft Ads is selected as a destination for the audience. |
| `destinations.reddit` | no | boolean |  | Indicates whether Reddit is selected as a destination for the audience. |
| `destinations.salesforce` | no | boolean |  | Indicates whether Salesforce is selected as a destination for the audience. |
| `destinations.slack` | no | boolean |  | Indicates whether hourly Slack alerts on the audience's high-intent visitors are selected. Slack is never built or synced. |
| `destinations.tiktok` | no | boolean |  | Indicates whether TikTok Ads is selected as a destination for the audience. TikTok Ads is in beta. |
| `destinations.twitter` | no | boolean |  | Indicates whether X Ads is selected as a destination for the audience. |
| `destinations.vibe` | no | boolean |  | Indicates whether Vibe is selected as a destination for the audience. Vibe is in beta. |
| `destinations.webhook` | no | boolean |  | Indicates whether the audience's events are posted to its webhook URL, hourly. A webhook is never built or synced. |
| `entity_type` | no | enum(`company`, `person`) | `"person"` | What the audience lists: `person` (default) or `company`. |
| `initial` | no | { `source_criteria`, `estimate` } \| null |  | The previous shape of the audience. |
| `initial.estimate` | no | { `people_count`, `companies_count`, `heuristics`, `match_rate`, `preview` } \| null |  | The previous estimate of the audience. |
| `initial.source_criteria` | no | { `target_entity_type`, `group` } \| null |  | The previous source criteria of the audience. |
| `name` | no | string |  | The name of the new audience. |
| `source_criteria` | no | { `target_entity_type`, `group` } \| null |  | The source criteria of the audience. |
| `source_criteria.group` | no | { `operator`, `filters`, `group_unique_id`, `similarTo` } \| null |  | Main group of the audience |
| `source_criteria.target_entity_type` | no | enum(`company`, `person`) | `"person"` | The entity the criteria resolve to. On an audience, the audience's `entity_type` applies. |
| `type` | no | enum(`regular`, `exclusion`, `event`) | `"regular"` | Type of audience to create. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | The audience already saved from this chat answer | { `estimateUpdated`, `updatedAudience` } |
| `201` | Audience created with data. | { `estimateUpdated`, `updatedAudience` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Audience |  |
| `404` | Audience not found | string |

### `GET /audiences/{audienceId}`

Get audience by its id

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `audienceId` | yes | string |  | Audience Id |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | Audience retrieved with data. | { `id`, `name`, `status`, `subStatus`, `isFavorite`, `isArchived`, `archivedAt`, `mode`, `type`, `entity_type`, `shape`, `destinations`, `companies`, `people`, `lastUpdatedAt`, `submittedAt`, `hasError`, `errors`, `syncSettings`, `isAudienceRunForLatestAudienceShape`, `latestAudienceRun`, `failedSyncsProviders`, `clawbacked`, `clawbackSource`, `isLive`, `lastAdPlatformSync`, `syncedDestinations`, `confirmedDestinations`, `confirmedShapeId`, `slackChannelId`, `slackAlertFrequency`, `webhookUrl`, `webhookAlertFrequency`, `syncsAudiences`, `hasDelayedRun`, `delayedRunSecondsRemaining`, `delayedRunTotalSeconds` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Audience not found | string |

### `PATCH /audiences/{audienceId}`

Update audience properties (name, destinations, archived flag, or saved flag). Returns the updated audience. Note: setting `archived: true` triggers an irreversible ad-audience clawback; API-key callers should send only `destinations`.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `audienceId` | yes | string |  | Audience Id |

**Request Body**

Content-Type `application/json`: The updatable fields of an audience: its name, archived flag, destinations, saved flag, and Slack and webhook alert settings.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `archived` | no | boolean |  | When true, archives the audience; when false, unarchives it. Archiving triggers an irreversible ad-audience clawback, so API-key callers should send only `destinations` and omit this field. |
| `destinations` | no | { `meta`, `google`, `linkedIn`, `reddit`, `dv360`, `microsoft`, `twitter`, `vibe`, `tiktok`, `salesforce`, `csv`, `slack`, `webhook` } |  | Specifies the destinations for the audience, detailing where the audience data is utilized or exported. |
| `destinations.csv` | no | boolean |  | Indicates whether CSV export is selected as a destination for the audience. |
| `destinations.dv360` | no | boolean |  | Indicates whether DV360 is selected as a destination for the audience. |
| `destinations.google` | no | boolean |  | Indicates whether Google is selected as a destination for the audience. |
| `destinations.linkedIn` | no | boolean |  | Indicates whether LinkedIn is selected as a destination for the audience. |
| `destinations.meta` | no | boolean |  | Indicates whether Facebook is selected as a destination for the audience. |
| `destinations.microsoft` | no | boolean |  | Indicates whether Microsoft Ads is selected as a destination for the audience. |
| `destinations.reddit` | no | boolean |  | Indicates whether Reddit is selected as a destination for the audience. |
| `destinations.salesforce` | no | boolean |  | Indicates whether Salesforce is selected as a destination for the audience. |
| `destinations.slack` | no | boolean |  | Indicates whether hourly Slack alerts on the audience's high-intent visitors are selected. Slack is never built or synced. |
| `destinations.tiktok` | no | boolean |  | Indicates whether TikTok Ads is selected as a destination for the audience. TikTok Ads is in beta. |
| `destinations.twitter` | no | boolean |  | Indicates whether X Ads is selected as a destination for the audience. |
| `destinations.vibe` | no | boolean |  | Indicates whether Vibe is selected as a destination for the audience. Vibe is in beta. |
| `destinations.webhook` | no | boolean |  | Indicates whether the audience's events are posted to its webhook URL, hourly. A webhook is never built or synced. |
| `name` | no | string |  | The new name for the audience. |
| `saved` | no | boolean |  | When true, moves a draft audience to saved: kept for preview and CSV export but never built or synced until it is run. A saved audience stays saved until it is run, so false changes nothing. Only a draft or saved audience accepts true. Saving an event audience with Slack or a webhook starts its alerts, as does adding one to a saved event audience: it takes one of the plan's audience slots (403 when none is left) and, on a free plan, starts the organization's trial. Saved with neither, it takes no slot. |
| `slack_alert_frequency` | no | enum(`first_time`, `every_time`) |  | How often the audience's Slack alerts repeat: `first_time` alerts once ever per person (or company), `every_time` once per day of activity, on the day's earliest activity. |
| `slack_channel_id` | no | string \| null |  | The Slack channel the audience's alerts post to. Primer's Slack app joins it on save. Required while Slack is a destination, so null is refused then. |
| `webhook_alert_frequency` | no | enum(`first_time`, `every_time`) |  | How often the audience's webhook events repeat, as `slack_alert_frequency` does for Slack: `first_time` or `every_time`. |
| `webhook_url` | no | string \| null |  | The https URL the audience's events are posted to. Required while Webhook is a destination, so null is refused then. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | The updated audience. | { `id`, `name`, `status`, `subStatus`, `isFavorite`, `isArchived`, `archivedAt`, `mode`, `type`, `entity_type`, `shape`, `destinations`, `companies`, `people`, `lastUpdatedAt`, `submittedAt`, `hasError`, `errors`, `syncSettings`, `isAudienceRunForLatestAudienceShape`, `latestAudienceRun`, `failedSyncsProviders`, `clawbacked`, `clawbackSource`, `isLive`, `lastAdPlatformSync`, `syncedDestinations`, `confirmedDestinations`, `confirmedShapeId`, `slackChannelId`, `slackAlertFrequency`, `webhookUrl`, `webhookAlertFrequency`, `syncsAudiences`, `hasDelayedRun`, `delayedRunSecondsRemaining`, `delayedRunTotalSeconds` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | The organization has reached its plan's limit on audiences (or on exclusion audiences, for an exclusion audience). |  |
| `404` | Audience not found | string |

### `POST /audiences/{audienceId}/shape`

Create a new shape (filter criteria revision) for an audience. Returns whether the estimate was updated and the updated audience. With an API key, filters are checked before anything is saved: a field that doesn't exist, an operator the field doesn't take, more values than the field allows, a value or label that doesn't name exactly one of the values Primer holds for the field (industry, seniority, locations and the like), or that couldn't be checked just then, a CRM filter whose CRM isn't connected or whose field isn't synced, a boolean that isn't true or false, a list that hasn't finished importing, or an empty or repeated filter. A location is its exact label, such as `California, United States`, or an object of city, state and country, kept as sent. A job title matched with is / is not is saved as its standard job title, or as sent when it has none; values of other fields, typed-in ones such as keywords included, are kept as sent. Any of these returns 400 with `problems`: one entry per filter and reason (`filterId`, `field`, `kind`, and the `values` or `candidates` to fix), so the request can be sent again without them.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `audienceId` | yes | string |  | Audience Id |

**Request Body**

Content-Type `application/json`: { `source_criteria`, `enrichments` }.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `enrichments` | no | any \| null |  | Optional enrichment selections for the shape. Currently unused by the server; may be omitted. |
| `source_criteria` | no | { `target_entity_type`, `group` } |  | The filter criteria that define the new shape. |
| `source_criteria.group` | no | { `operator`, `filters`, `group_unique_id`, `similarTo` } \| null |  | Main group of the audience |
| `source_criteria.target_entity_type` | no | enum(`company`, `person`) | `"person"` | The entity the criteria resolve to. On an audience, the audience's `entity_type` applies. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | The updated audience and whether its estimate changed. | { `estimateUpdated`, `updatedAudience` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Audience not found | string |
| `409` | The audience is archived, so its filters can't change. |  |

### `POST /audiences/{audienceId}/run`

Launch a run for the audience: builds it and syncs it to its selected ad-platform destinations. Accepted with an API key or a session JWT. Because a run is a significant outbound action (it pushes to ad platforms and, on a free plan, starts the org's trial — a time-limited clock), API-key callers must send `confirm: true` in the body; a run that reshapes a live audience does not happen automatically — call this again after reshaping to push the changes to the destination. A run is refused with 400 while a filter in the audience's current shape is empty, repeated or invalid; with an API key it also gets every check a save makes, returned as `problems` in the same form.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `audienceId` | yes | string |  | Audience Id |

**Request Body**

Content-Type `application/json`: { `confirm` }.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `confirm` | no | boolean |  | Explicit acknowledgement that launching this run builds the audience and syncs it to its selected ad-platform destinations, and on a free plan starts the org's trial (a time-limited clock). Required (`true`) for API-key callers; the web app confirms in its own UI and may omit it. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | Audience built | { `id`, `name`, `status`, `subStatus`, `isFavorite`, `isArchived`, `archivedAt`, `mode`, `type`, `entity_type`, `shape`, `destinations`, `companies`, `people`, `lastUpdatedAt`, `submittedAt`, `hasError`, `errors`, `syncSettings`, `isAudienceRunForLatestAudienceShape`, `latestAudienceRun`, `failedSyncsProviders`, `clawbacked`, `clawbackSource`, `isLive`, `lastAdPlatformSync`, `syncedDestinations`, `confirmedDestinations`, `confirmedShapeId`, `slackChannelId`, `slackAlertFrequency`, `webhookUrl`, `webhookAlertFrequency`, `syncsAudiences`, `hasDelayedRun`, `delayedRunSecondsRemaining`, `delayedRunTotalSeconds` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | The organization has reached its plan's limit on audiences (or on exclusion audiences, for an exclusion audience). |  |
| `404` | Audience not found | string |

### `POST /audiences/{audienceId}/run/cancel`

Cancel a pending run before it dispatches (the brief delayed-run window after launch). Accepted with an API key or a session JWT.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `audienceId` | yes | string |  | Audience Id |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `204` | Audience run cancelled successfully |  |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Audience not found | string |
| `409` | No pending run to cancel — it may have already started |  |

### `GET /connections`

List the org's ad-platform and CRM connections (accepted with an API key or a session JWT). Use it to see which destinations are connected before running an audience.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `enabled` | no | enum(`true`, `false`) | `"true"` |  |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | List of connections | array<{ `connectionId`, `createdAt`, `updatedAt`, `syncedAt`, `isSyncing`, `providerUserId`, `providerAccountId`, `enabled`, `state`, `providerOrganizationName`, `provider`, `error` }> |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |

### `GET /criterias/estimate`

Get the current estimate for an audience

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `audienceId` | no | string \| null |  | Audience Id |
| `query` | `isFinalCall` | no | boolean \| null |  | Is final polling call |
| `query` | `entityType` | no | enum(`company`, `person`) | `"person"` | Without an audience: what the empty criteria describe, `person` (default) or `company`. With an audience, the audience's own applies. |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | Current audience estimate | { `people_count`, `companies_count`, `preview`, `unified_preview_ready`, `pending_assets`, `estimate_error`, `match_rate`, `heuristics`, `started_at`, `finished_at` } |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Audience or estimate not found not found | string |

### `GET /audiences/{audienceId}/{shapeId}/estimate/heuristics`

Deprecated. This endpoint no longer returns estimate heuristics and responds with 204 No Content on success; use GET /criterias/estimate instead.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `audienceId` | yes | string |  | Audience Id |
| `path` | `shapeId` | yes | string |  | Shape Id |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `204` | No content successfully |  |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Audience not found | string |

### `GET /filters/field-values`

Get the list of possible field values

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `fieldId` | yes | enum(`person_location`, `company_location`, `domain`, `company_name`, `company_type`, `industry`, `keywords`, `technologies`, `departments`, `job_title`, `seniority`, `annual_revenue`, `founded_year`, `headcount`, `csv`, `naics_code`, `skills`, `majors`, `degrees`, `last_seen`, `first_seen`, `last_form_submission`, `num_visits`, `session_time`, `num_form_fills`, `form_name`, `latest_page_url`, `referrer_domain`, `device_type`, `browser`, `utm_source`, `utm_medium`, `utm_term`, `utm_content`, `utm_campaign`, `first_utm_source`, `first_utm_medium`, `first_utm_campaign`, `first_utm_term`, `first_utm_content`, `all_utm_source`, `all_utm_medium`, `all_utm_campaign`, `all_utm_term`, `all_utm_content`, `first_page_url`, `all_pages_visited`, `intent_level`, `in_icp`, `similar_to`, `traffic_type`, `audience_membership`, `person_name`, `account_relationship`, `deal_name`, `deal_amount`, `deal_stage`, `deal_type`, `deal_is_closed`, `deal_is_won`, `deal_created_date`, `deal_close_date`) |  | Requested field identifier. |
| `query` | `q` | no | string | `""` | Query string. |
| `query` | `limit` | no | integer | `250` | How many entries should be returned. |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | List of filter value suggestions | array<{ `value`, `label`, `category` }> |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Filter not found | string |

### `POST /filters/find-values`

Get the list of values present in database

**Parameters**

None.

**Request Body**

Content-Type `application/json`: { `fieldId`, `values` }.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `fieldId` | yes | enum(`person_location`, `company_location`, `domain`, `company_name`, `company_type`, `industry`, `keywords`, `technologies`, `departments`, `job_title`, `seniority`, `annual_revenue`, `founded_year`, `headcount`, `csv`, `naics_code`, `skills`, `majors`, `degrees`, `last_seen`, `first_seen`, `last_form_submission`, `num_visits`, `session_time`, `num_form_fills`, `form_name`, `latest_page_url`, `referrer_domain`, `device_type`, `browser`, `utm_source`, `utm_medium`, `utm_term`, `utm_content`, `utm_campaign`, `first_utm_source`, `first_utm_medium`, `first_utm_campaign`, `first_utm_term`, `first_utm_content`, `all_utm_source`, `all_utm_medium`, `all_utm_campaign`, `all_utm_term`, `all_utm_content`, `first_page_url`, `all_pages_visited`, `intent_level`, `in_icp`, `similar_to`, `traffic_type`, `audience_membership`, `person_name`, `account_relationship`, `deal_name`, `deal_amount`, `deal_stage`, `deal_type`, `deal_is_closed`, `deal_is_won`, `deal_created_date`, `deal_close_date`) |  | Requested field identifier. |
| `values` | yes | array<string> |  | The list of values to search for within the field's known values. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | List of values present in picklist | array<{ `value`, `label` }> |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `404` | Filter not found | string |

### `POST /imported-datasets`

Create imported dataset.

**Parameters**

None.

**Request Body**

Content-Type `application/json`: { `name`, `entityType`, `inputCount`, `validCount`, `invalidCount`, `fieldMappings` }.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `entityType` | yes | enum(`company`, `person`) |  | Dataset entity type |
| `fieldMappings` | yes | { `firstName`, `lastName`, `companyDomain`, `linkedinUrl`, `email` } |  | Maps the dataset's source columns to Primer identity fields (firstName, lastName, companyDomain, linkedinUrl, email). |
| `inputCount` | yes | number |  | Total number of rows in input file |
| `invalidCount` | yes | number |  | Number of invalid rows in input file |
| `name` | yes | string |  | The CSV's file name. The dataset is named after it, without a trailing `.csv`. |
| `validCount` | yes | number |  | Number of valid rows in input file |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `201` | Imported dataset created with data. | { `rawPresignedUrl`, `translatedPresignedUrl`, `datasetId`, `name`, `sourceFormat`, `status`, `entityType`, `inputCount`, `validCount`, `invalidCount`, `fieldMappings` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Imported dataset |  |

### `GET /imported-datasets`

Get imported datasets

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `offset` | no | string |  | Pagination offset |
| `query` | `limit` | no | string |  | Pagination limit |
| `query` | `status` | no | enum(`initiated`, `completed`, `failed`) \| null |  | Dataset status |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | Imported Datasets are retrieved. | array<{ `id`, `name`, `entityType`, `status`, `mappingTable`, `inputCount`, `validCount`, `invalidCount`, `fieldMappings`, `error`, `stats`, `isSyncing`, `syncedAt`, `createdAt`, `activeAudiences`, `origin` }> |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Imported datasets |  |
| `404` | Imported Datasets not found | string |

### `GET /imported-datasets/{datasetId}`

Get imported dataset by id

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `datasetId` | yes | string |  | Dataset id |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | Dataset is retrieved. | { `id`, `name`, `entityType`, `status`, `mappingTable`, `inputCount`, `validCount`, `invalidCount`, `fieldMappings`, `error`, `stats`, `isSyncing`, `syncedAt`, `createdAt`, `activeAudiences`, `origin` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Imported dataset |  |
| `404` | Imported Dataset not found | string |

### `POST /imported-datasets/{datasetId}/import`

Import dataset

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `datasetId` | yes | string |  | Dataset id |

**Request Body**

Content-Type `application/json`: { `chatId` }.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `chatId` | no | string |  | The caller's chat the import was started from; chat follows it and posts a summary there once it finishes. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `200` | Dataset import started. | { `id`, `name`, `entityType`, `status`, `mappingTable`, `inputCount`, `validCount`, `invalidCount`, `fieldMappings`, `error`, `stats`, `isSyncing`, `syncedAt`, `createdAt`, `activeAudiences`, `origin` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Imported dataset |  |
| `404` | Imported Dataset not found | string |

### `DELETE /imported-datasets/{datasetId}`

Delete a dataset from any source. Its rows leave every audience and count, it leaves every list, and a later S3 file or API push with its name starts a new dataset. While audiences use it the call is refused with 409 `dataset_in_use`, naming them in `audiences`; repeat it with `confirm=true` to archive the active ones and remove the dataset from every audience's criteria. A dataset still importing is refused with 409, unless its import has made no progress for a day. Deleting a deleted dataset again succeeds.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `path` | `datasetId` | yes | string |  | Dataset id |
| `query` | `confirm` | no | enum(`true`, `false`) | `"false"` | Go ahead although audiences use the dataset: the active ones are archived and the dataset is removed from every audience's criteria. |

**Request Body**

None.

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `204` | Dataset is deleted successfully |  |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
| `403` | Authenticated user doesn't have access to Imported Dataset |  |
| `404` | Imported Dataset not found | string |
| `409` | Audiences use the dataset (`dataset_in_use`, JSON), or it can't be deleted right now: still importing, an audience running, another delete in progress (plain text). | { `code`, `message`, `audiences` } |

### `POST /ingest/people`

Push people rows into a first-party imported dataset: they add to and update its records, or with `replace=true` become its whole set. API key (`ak_`) only.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `dataset` | no | string |  | Logical dataset name. Defaults to `from_api`; a trailing `.csv` is dropped; must sanitize to a non-empty filename segment that neither contains `-batch-` nor ends in `-batch`. |
| `query` | `id_field` | no | string |  | Record field to use as the stable id. Defaults to `id`; must sanitize to a non-empty header name without path separators or `-batch-`. |
| `query` | `replace` | no | enum(`true`, `false`) | `"false"` | `true` replaces the dataset: once imported, it holds this request's records and those of later pushes, and every record this request leaves out is dropped. Audiences using the dataset read the new set on their next build. The whole set must fit in one request, and an empty one is refused. Defaults to `false`: a push adds and updates records and keeps the others. |

**Request Body**

Content-Type `application/json`: A single record object, an array of records, or an envelope containing `records`.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `dataset` | no | string |  | Logical dataset name. Query parameter wins when both are present. |
| `id_field` | no | string |  | Stable id field. Query parameter wins when both are present. |
| `records` | yes | array<object> |  | Records to upsert into the dataset, or with `replace=true` the dataset's whole new set. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `202` | Records accepted; they are imported in the background | { `accepted` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |

### `POST /ingest/companies`

Push company rows into a first-party imported dataset: they add to and update its records, or with `replace=true` become its whole set. API key (`ak_`) only.

**Parameters**

| In | Name | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- | --- |
| `query` | `dataset` | no | string |  | Logical dataset name. Defaults to `from_api`; a trailing `.csv` is dropped; must sanitize to a non-empty filename segment that neither contains `-batch-` nor ends in `-batch`. |
| `query` | `id_field` | no | string |  | Record field to use as the stable id. Defaults to `id`; must sanitize to a non-empty header name without path separators or `-batch-`. |
| `query` | `replace` | no | enum(`true`, `false`) | `"false"` | `true` replaces the dataset: once imported, it holds this request's records and those of later pushes, and every record this request leaves out is dropped. Audiences using the dataset read the new set on their next build. The whole set must fit in one request, and an empty one is refused. Defaults to `false`: a push adds and updates records and keeps the others. |

**Request Body**

Content-Type `application/json`: A single record object, an array of records, or an envelope containing `records`.
| Field | Required | Schema | Default | Description |
| --- | --- | --- | --- | --- |
| `dataset` | no | string |  | Logical dataset name. Query parameter wins when both are present. |
| `id_field` | no | string |  | Stable id field. Query parameter wins when both are present. |
| `records` | yes | array<object> |  | Records to upsert into the dataset, or with `replace=true` the dataset's whole new set. |

**Responses**

| Status | Description | Body |
| --- | --- | --- |
| `202` | Records accepted; they are imported in the background | { `accepted` } |
| `400` | Invalid params or payload | array<{ `code`, `expected`, `received`, `path`, `message`, `options` }> |
| `401` | Request doesn't have needed authentication parameters. Please check `Available authorizations` section here (symbol with lock on endpoint row) |  |
