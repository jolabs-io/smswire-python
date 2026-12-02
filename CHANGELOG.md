# Changelog

## 0.3.0 (2026-12-02)

- **One-time codes**: the send result has `phone_online` (False: no phone could send it right now,
  so the SMS waits). `otp.send` takes `when_offline` (`"wait"` or `"reject"`) and `max_wait`
  (seconds), on both clients. `length` and `ttl` left out take the project's settings (6 digits and
  300 s unless changed).
- **Errors**: `422 country_not_allowed` (the project sends codes only to the countries it lists),
  `400 otp_too_long` (with an Android app hash the code's SMS must fit one part) and
  `503 no_phone_online` (`when_offline` reject). A one-time code's SMS that no phone took in time
  is cancelled with error `expired`; one a newer code replaced, with `superseded`.
- Project settings on the dashboard (resend the same code, code defaults and limits, default text,
  autofill, allowed countries) apply to every code; nothing to change in your code.

## 0.2.0 (2026-11-25)

- **Contact groups**: `sms.groups` with `create`, `list`, `get`, `update`, `delete`, `list_members`,
  `list_all_members`, `add_members` and `remove_member`, on both clients. A group can have join keywords: people text one to your phone to
  join, and you get a `group.joined`
  webhook event.
- **Campaigns**: `sms.campaigns` with `create`, `list`, `get`, `update`, `delete`, `preview`,
  `results`, `send`, `control` (pause or resume) and `cancel`.
- **Languages**: `language` on a send, a bulk send and a one-time code. A template with a text per
  language picks the recipient's language (from their contact) unless you name one.
- **Choosing the sender**: `phone` sends from one phone only; `from_` (sent as `from`) asks for a SIM by the
  name or number you gave it on the dashboard; `sim` alone now picks only the project's phones that have
  that slot.
- **Bulk sends to groups**: `group_ids` on a bulk send.

## 0.1.0 (2026-11-10)

- First version: messages, one-time codes, recurring schedules and webhook verification, sync and async clients.
  Tagged but never reached PyPI (the publish step failed); 0.2.0 is the first release there.
