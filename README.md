# Virtual Mailbox API (PostScan Mail) – Postman Collection

This repository provides the official Postman collection for the PostScan Mail Virtual Mailbox API and Mail Scanning API, allowing developers to receive, scan, manage, and automate physical mail digitally.

Get started in minutes and integrate real-world mail into your applications to build workflows around document handling, mail automation, and AI-powered mail insights.

## 🚀 What You Can Build

- Automate incoming mail processing for your business
- Sync scanned mail and documents to your CRM or database
- Build digital mailbox and virtual address workflows
- Trigger workflows when new mail arrives or an operation completes
- Request supported mail item actions programmatically
- Enable or disable account-level mail automations
- Use AI-powered mail summaries when available

## 🔐 Access Requirement

To use these APIs, you must have:

- An active PostScan Mail account
- Access to the Developer API

If you do not yet have access, requests will fail even if the endpoints are reachable.

📧 Contact: [api@postscanmail.com](mailto:api@postscanmail.com) for onboarding and API support.

## 📦 What’s Included

- Official Postman collection JSON for the current public Developer API
- Request examples for supported endpoints
- Example success and error responses
- Webhook registration and event configuration requests
- Webhook notification payload and delivery documentation
- Environment variables for API onboarding

## 🌐 Base URL

```text
https://api.postscanmail.com/api/account-docs/v2/
```

## 🔑 Authentication

All requests require the following header:

| Header | Value |
| --- | --- |
| `x-api-key` | Your API key |

```text
x-api-key: YOUR_API_KEY
```

## ⚡ Quick Start

1. Download the latest Postman collection from this repository.
2. Open Postman and click **Import**.
3. Select the collection JSON file.
4. Configure the following variables:
   - `base_url = https://api.postscanmail.com/api/account-docs/v2/`
   - `api_key = YOUR_API_KEY`
5. Run requests from the available API areas.

Never commit or share a real API key publicly.

## 📬 Available API Areas

### Mail Items

Retrieve mail items received in the account.

```http
GET /items
```

The response can include:

- Mail item identifiers and sender details
- Address information
- Cover image and scanned PDF links
- Mail item metadata
- `ai_summary` when an AI-generated summary is available
- `ai_summary_version` for the returned AI summary

When an AI summary is not available:

- `ai_summary` returns an empty array
- `ai_summary_version` returns `null`

### Automation Status

Retrieve the current system user-defined automation rules.

```http
GET /user-defined-rules/system-user-defined-rules
```

Supported automation statuses include:

- Auto Scan
- Auto Shred
- Auto Discard
- Auto AI Summary

### Automation Toggle

Enable or disable a supported system user-defined automation rule.

```http
PUT /user-defined-rules/update-system-user-defined-rule
```

Supported `automation_name` values include:

- `auto_scan`
- `auto_shred`
- `auto_discard`
- `auto_ai_summary`

Use `is_active: 1` to enable a rule and `is_active: 0` to disable it.

### 🔔 Webhooks

Webhooks send event notifications to your server when mail is assigned or a supported mail operation completes. Register a webhook and configure its event notifications using the requests in the **Webhooks** folder of the Postman collection. Webhook registration and event configuration are Developer API requests; the notification examples in the **Notifications** folder are documentation only and are not requests to call.

The collection includes requests to register, update, and delete a webhook, and to enable or disable notifications for individual events. Only event settings included in an update request change; omitted event settings remain unchanged. All events are enabled when a webhook is created. Changing its target URL enables all events again.

Available notification events:

| Event | When it is sent |
| --- | --- |
| `mail_item.received` | A mail item is successfully assigned to one of your mailbox addresses |
| `mail_item.scan_completed` | An Open & Scan operation completes successfully |
| `mail_item.rescan_completed` | A Rescan operation completes successfully |
| `mail_item.discard_completed` | A Discard operation completes successfully |
| `mail_item.shred_completed` | A Shred operation completes successfully |
| `mail_item.consolidation_completed` | A Consolidation operation completes successfully |
| `mail_item.forward_completed` | A Forward operation completes and the shipment reaches Forward Complete |
| `mail_item.pickup_completed` | A Pickup operation completes successfully |

Notifications are sent only for enabled events, and only after the related assignment or operation completes successfully. They are not progress notifications. A failed webhook delivery does not undo the mail assignment or completed operation.

#### Verify webhook signatures

Webhook deliveries include these headers:

- `X-PostScanMail-Event`: event name
- `X-PostScanMail-Event-Id`: unique delivery event ID, also present as `event_id` in the payload
- `X-PostScanMail-Timestamp`: Unix timestamp in seconds for the delivery attempt
- `X-PostScanMail-Signature`: HMAC-SHA256 signature, prefixed with `sha256=`

To verify a delivery:

1. Read the raw request body before parsing JSON.
2. Build the signed content as the timestamp header value, a dot (`.`), and the raw body.
3. Compute HMAC-SHA256 using the webhook `secret_key`, then hex-encode the result.
4. Compare `sha256=` plus the computed value with `X-PostScanMail-Signature` using a constant-time comparison.
5. Reject the request if the timestamp is more than five minutes from your current time.
6. Use `event_id` to detect and ignore duplicate deliveries.

Return any 2xx response within 10 seconds. Redirects are not followed. Non-2xx responses, timeouts, and connection errors are retried up to three attempts total: after about one minute and then five minutes. If all attempts fail, the event is not recorded as delivered.

Notification payloads include the event name, event ID, event creation time, and event-specific data. Depending on the event, data may include the mail ID, address ID, mail type, operation, status, completion time, and signed cover image or PDF URLs. A Forward notification may include multiple mail items in its `data` array.

### 📮 Mail Item Actions

Mail Item Actions allow authorized accounts to request and cancel supported physical mail operations. These endpoints are scoped to a PostScan Mail address using:

```text
/addresses/{address_id}/items/actions/...
```

| Action | Request | Cancel |
| --- | --- | --- |
| Open Items | `POST /addresses/{address_id}/items/actions/open` | `POST /addresses/{address_id}/items/actions/open/cancel` |
| Discard Items | `POST /addresses/{address_id}/items/actions/discard` | `POST /addresses/{address_id}/items/actions/discard/cancel` |
| Rescan Items | `POST /addresses/{address_id}/items/actions/rescan` | `POST /addresses/{address_id}/items/actions/rescan/cancel` |
| Shred Items | `POST /addresses/{address_id}/items/actions/shred` | `POST /addresses/{address_id}/items/actions/shred/cancel` |

### 🤖 AI Summary Support

The Developer API supports AI-generated mail summaries where available.

`GET /items` can return:

```json
{
  "ai_summary": [
    "Sender: ...",
    "Subject: ...",
    "Text Summary:",
    "...",
    "Key Insights:",
    "...",
    "Required Customer Actions:",
    "..."
  ],
  "ai_summary_version": "Version 2"
}
```

If no AI summary is available:

```json
{
  "ai_summary": [],
  "ai_summary_version": null
}
```

Auto AI Summary can also be viewed and managed through the system user-defined rules endpoints using `auto_ai_summary`.

## ⚠️ Error Handling

API responses may include a structured error body:

```json
{
  "code": 433,
  "message": "You don't have access to the API specified."
}
```

Integrations should evaluate both the HTTP status and the response body `code` and `message`.

Mail Item Actions may return action-specific validation errors based on:

- Address ownership or availability
- Mail item ownership
- Mail item type or current status
- Account or subscription status
- Required verification
- Whether the requested operation is allowed for the item

Refer to the API documentation in the collection for the full error list and handling guidance.

## 🔄 Versioning

GitHub Releases are used to track updates to the public Developer API resources.

- `v1.0.0` — Initial public API collection
- `v1.1.0` — Added Mail Item Actions
- `v1.2.0` — Added AI Summary support and updated related automation documentation
- `v1.3.0` — Added webhook registration, event configuration, and mail notification documentation

Always use the latest release for the most current Postman collection and API documentation.

## ⚠️ Security Notes

- Do not commit real API keys.
- Do not publish customer IDs, mail IDs, addresses, or other customer data.
- Use placeholders in examples and shared requests.
- API access is restricted to registered and authorized PostScan Mail accounts.
- Do not share API keys through public GitHub issues or other public channels.
- Protect webhook `secret_key` values and use HTTPS for webhook target URLs.

## 💬 Support

For Developer API onboarding, access questions, or integration support:

📧 [api@postscanmail.com](mailto:api@postscanmail.com)
