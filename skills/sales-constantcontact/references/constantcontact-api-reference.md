<!-- Source: https://developer.constantcontact.com/api_guide/v3_technical_overview.html -->
<!-- Source: https://v3.developer.constantcontact.com/ -->

# Constant Contact V3 API Reference

## Authentication

OAuth 2.0 only — no API keys. Supports Authorization Code, PKCE, Device, and Implicit flows.

**OAuth flow (server-side):**
1. Register app at developer.constantcontact.com → get `client_id` and `client_secret`
2. Redirect user to: `https://authz.constantcontact.com/oauth2/default/v1/authorize?client_id={id}&redirect_uri={uri}&response_type=code&scope=contact_data+campaign_data+offline_access&state={random}`
3. Exchange authorization code for tokens: `POST https://authz.constantcontact.com/oauth2/default/v1/token`
4. Use access token in requests; refresh before expiry

**Token exchange cURL:**
```bash
curl -X POST "https://authz.constantcontact.com/oauth2/default/v1/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "CLIENT_ID:CLIENT_SECRET" \
  -d "grant_type=authorization_code&code=AUTH_CODE&redirect_uri=YOUR_REDIRECT_URI"
```

**Token refresh:**
```bash
curl -X POST "https://authz.constantcontact.com/oauth2/default/v1/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "CLIENT_ID:CLIENT_SECRET" \
  -d "grant_type=refresh_token&refresh_token=YOUR_REFRESH_TOKEN"
```

## Base URL

```
https://api.cc.email/v3
```

All requests require HTTPS with TLS v1.2+. JSON only for request/response payloads.

**Required headers:**
```
Authorization: Bearer {access_token}
Content-Type: application/json
Accept: application/json
```

## Rate Limits

- **Per-second:** 4 requests/second (~240/minute)
- **Daily quota:** 10,000 requests/day (higher limits via Technology Partners program)
- **Throttled response:** HTTP 429 with `error_key: "throttled"` and `error_message: "Too Many Requests"`
- **Quota exceeded:** HTTP 429 with `error_key: "quota_exceeded"` and `error_message: "Limit Exceeded"`

**Retry strategy:**
```python
import time
import requests

def api_call_with_retry(url, headers, max_retries=3):
    for attempt in range(max_retries):
        resp = requests.get(url, headers=headers)
        if resp.status_code == 429:
            wait = 2 ** attempt  # exponential backoff: 1s, 2s, 4s
            time.sleep(wait)
            continue
        return resp
    raise Exception("Rate limit exceeded after retries")
```

## Pagination

Cursor-based. Use `limit` param (max 500) and follow `_links.next.href` in response.

```json
{
  "contacts": [...],
  "contacts_count": 150,
  "_links": {
    "next": {
      "href": "/v3/contacts?cursor=CURSOR_TOKEN&limit=50"
    }
  }
}
```

**Pagination example:**
```python
def get_all_contacts(headers):
    url = "https://api.cc.email/v3/contacts?limit=500&status=active"
    all_contacts = []
    while url:
        resp = requests.get(url, headers=headers)
        data = resp.json()
        all_contacts.extend(data.get("contacts", []))
        next_link = data.get("_links", {}).get("next", {}).get("href")
        url = f"https://api.cc.email{next_link}" if next_link else None
    return all_contacts
```

## Error Handling

Standard HTTP codes with JSON error arrays:

```json
[
  {
    "error_key": "contacts.api.not_found",
    "error_message": "contact_id is in an invalid format."
  }
]
```

Common errors:
- 400: Bad request (invalid JSON, missing required field)
- 401: Unauthorized (expired/invalid access token)
- 403: Forbidden (insufficient scope)
- 404: Resource not found
- 409: Conflict (duplicate contact email)
- 429: Rate limited
- 500: Server error

## Endpoints

### Account Services

| Method | Path | Description |
|---|---|---|
| GET | `/v3/account/summary` | Get account summary details |
| PUT | `/v3/account/summary` | Update account summary |
| GET | `/v3/account/summary/physical_address` | Get physical address |
| PUT | `/v3/account/summary/physical_address` | Update physical address |
| POST | `/v3/account/emails` | Add account email address |
| GET | `/v3/account/emails` | Get account email addresses |
| GET | `/v3/account/user/privileges` | Get user privileges |

### Contacts

| Method | Path | Description |
|---|---|---|
| GET | `/v3/contacts` | Get contacts collection (filterable) |
| POST | `/v3/contacts` | Create a contact |
| GET | `/v3/contacts/{contact_id}` | Get a specific contact |
| PUT | `/v3/contacts/{contact_id}` | Update a contact |
| DELETE | `/v3/contacts/{contact_id}` | Delete a contact |
| GET | `/v3/contacts/sms_engagement_history/{contact_id}` | Get SMS engagement history |

**Create contact request:**
```json
{
  "email_address": {
    "address": "user@example.com",
    "permission_to_send": "implicit"
  },
  "first_name": "Jane",
  "last_name": "Smith",
  "list_memberships": ["LIST_UUID"],
  "create_source": "Account"
}
```
<!-- Constructed from docs — verify against live API -->

**Create contact response (201):**
```json
{
  "contact_id": "CONTACT_UUID",
  "email_address": {
    "address": "user@example.com",
    "permission_to_send": "implicit",
    "created_at": "2024-01-15T10:30:00.000Z"
  },
  "first_name": "Jane",
  "last_name": "Smith",
  "list_memberships": ["LIST_UUID"],
  "create_source": "Account",
  "created_at": "2024-01-15T10:30:00.000Z",
  "updated_at": "2024-01-15T10:30:00.000Z"
}
```
<!-- Constructed from docs — verify against live API -->

### Contact Lists

| Method | Path | Description |
|---|---|---|
| GET | `/v3/contact_lists` | Get all lists |
| POST | `/v3/contact_lists` | Create a list |
| GET | `/v3/contact_lists/{list_id}` | Get a specific list |
| PUT | `/v3/contact_lists/{list_id}` | Update a list |
| DELETE | `/v3/contact_lists/{list_id}` | Delete a list |

### Tags

| Method | Path | Description |
|---|---|---|
| GET | `/v3/contact_tags` | Get all tags |
| POST | `/v3/contact_tags` | Create a tag |
| GET | `/v3/contact_tags/{tag_id}` | Get a specific tag |
| PUT | `/v3/contact_tags/{tag_id}` | Rename a tag |
| DELETE | `/v3/contact_tags/{tag_id}` | Delete a tag |

### Custom Fields

| Method | Path | Description |
|---|---|---|
| GET | `/v3/contact_custom_fields` | Get all custom fields |
| POST | `/v3/contact_custom_fields` | Create a custom field |
| GET | `/v3/contact_custom_fields/{custom_field_id}` | Get a specific custom field |
| PUT | `/v3/contact_custom_fields/{custom_field_id}` | Update a custom field |
| DELETE | `/v3/contact_custom_fields/{custom_field_id}` | Delete a custom field |

### Segments

| Method | Path | Description |
|---|---|---|
| GET | `/v3/segments` | Get all segments |
| POST | `/v3/segments` | Create a segment |
| GET | `/v3/segments/{segment_id}` | Get a specific segment |
| PUT | `/v3/segments/{segment_id}` | Update a segment |
| DELETE | `/v3/segments/{segment_id}` | Delete a segment |

### Email Campaigns

| Method | Path | Description |
|---|---|---|
| GET | `/v3/emails` | Get all campaigns |
| POST | `/v3/emails` | Create a campaign |
| GET | `/v3/emails/{campaign_id}` | Get a campaign |
| DELETE | `/v3/emails/{campaign_id}` | Delete a campaign |
| GET | `/v3/emails/activities/{campaign_activity_id}` | Get campaign activity |
| PUT | `/v3/emails/activities/{campaign_activity_id}` | Update campaign activity |
| POST | `/v3/emails/activities/{campaign_activity_id}/tests` | Send test email |
| POST | `/v3/emails/activities/{campaign_activity_id}/schedules` | Schedule campaign |
| GET | `/v3/emails/activities/{campaign_activity_id}/schedules` | Get schedule |
| DELETE | `/v3/emails/activities/{campaign_activity_id}/schedules` | Unschedule campaign |
| POST | `/v3/emails/activities/{campaign_activity_id}/non_opener_resends` | Resend to non-openers |
| POST | `/v3/emails/activities/{campaign_activity_id}/abtest` | Create A/B test |

### Email Reporting

| Method | Path | Description |
|---|---|---|
| GET | `/v3/reports/email_reports/{campaign_activity_id}` | Campaign performance summary |
| GET | `/v3/reports/email_reports/{id}/tracking/sends` | Get sends |
| GET | `/v3/reports/email_reports/{id}/tracking/opens` | Get opens |
| GET | `/v3/reports/email_reports/{id}/tracking/clicks` | Get clicks |
| GET | `/v3/reports/email_reports/{id}/tracking/bounces` | Get bounces |
| GET | `/v3/reports/email_reports/{id}/tracking/forwards` | Get forwards |
| GET | `/v3/reports/email_reports/{id}/tracking/optouts` | Get opt-outs |
| GET | `/v3/reports/email_reports/{id}/tracking/links` | Get link clicks |

### Contact Reporting

| Method | Path | Description |
|---|---|---|
| GET | `/v3/reports/contact_reports/{contact_id}/activity_summary` | Contact activity summary |
| GET | `/v3/reports/contact_reports/{contact_id}/activity_details` | Contact activity details |

### Events

| Method | Path | Description |
|---|---|---|
| GET | `/v3/eventspot/events` | Get all events |
| POST | `/v3/eventspot/events` | Create an event |
| GET | `/v3/eventspot/events/{event_id}` | Get a specific event |
| PUT | `/v3/eventspot/events/{event_id}` | Update an event |
| PATCH | `/v3/eventspot/events/{event_id}` | Partially update an event |
| DELETE | `/v3/eventspot/events/{event_id}` | Delete an event |

### Social

| Method | Path | Description |
|---|---|---|
| POST | `/v3/partner/accounts/{encoded_account_id}/social/posts` | Create social post |
| GET | `/v3/partner/accounts/{encoded_account_id}/social/profiles` | Get social profiles |
| GET | `/v3/partner/accounts/{encoded_account_id}/social/connections` | Get social connections |

### Bulk Activities

| Method | Path | Description |
|---|---|---|
| POST | `/v3/activities/contacts_file_import` | Import contacts from file |
| POST | `/v3/activities/contacts_json_import` | Import contacts from JSON |
| POST | `/v3/activities/contact_exports` | Export contacts |
| POST | `/v3/activities/contact_delete` | Bulk delete contacts |
| POST | `/v3/activities/list_membership_add` | Add contacts to lists |
| POST | `/v3/activities/list_membership_remove` | Remove contacts from lists |
| POST | `/v3/activities/contacts_taggings_add` | Add tags to contacts |
| POST | `/v3/activities/contacts_taggings_remove` | Remove tags from contacts |
| GET | `/v3/activities/{activity_id}` | Get activity status |
| GET | `/v3/activities` | Get all recent activities |

### Landing Page Reporting

| Method | Path | Description |
|---|---|---|
| GET | `/v3/reports/landing_pages/campaign_details/{campaign_activity_id}` | Landing page performance |

### SMS Reporting

| Method | Path | Description |
|---|---|---|
| GET | `/v3/reports/sms_campaign_summaries` | SMS campaign summaries |

## Webhooks

Webhooks are available **only through the Technology Partners program** — not for regular API users.

For regular users, use Zapier triggers as a webhook alternative:
- New Contact trigger → webhook POST to your endpoint
- Contact Unsubscribed trigger → notification
- New List trigger → notification

## Gaps

- Interactive API reference at `developer.constantcontact.com/api_reference/index.html` is JS-rendered — full endpoint details could not be scraped
- Webhook payload schemas not publicly documented (Technology Partners only)
- Event sub-resources (registrants, fees, check-ins) endpoint paths not fully documented in fetchable pages
- SMS campaign creation endpoints not documented in accessible pages (Premium plan, UI-only creation suspected)
