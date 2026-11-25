# IDX Firmware 6.4.0: Documentation Handoff

This lists every user-facing change in this release, for whoever updates the documentation.
Internal changes are listed at the end only so you know you can skip them.

One thing changed: **a new mode, API**. Your own scripts and automations can now set the
needle directly. No breaking changes.

---

## Part 1: API mode

### What it is

In API mode IDX fetches nothing itself. The needle shows the last number sent to it, from 0
to 100, and stays there until the next one arrives. Decimals are fine (42.5).

Who it's for: people with Home Assistant, Node-RED, cron jobs or their own code who want
the dial to show something IDX has no built-in mode for.

### Setting it up

1. Open **Mode** and choose **API**.
2. The page shows an **API Token** with **Show** and **Copy** buttons. Copy it.
3. Use the token in the requests below. The page shows ready-made examples using the
   address the IDX is open at. Replace `<token>` in them with the copied token.

### Sending a value

```
curl -H "Authorization: Bearer <token>" -d value=42.5 http://<ip>/api/value
```

Note the `value=`: a bare `-d 42.5` is refused, with an error saying what to send instead. JSON works too: `{"value": 42.5}`. The value may also be a quoted number
(`{"value": "42.5"}`), which is what Home Assistant templates produce.

Home Assistant example (as shown on the mode page):

```yaml
rest_command:
  idx_needle:
    url: "http://<ip>/api/value"
    method: POST
    headers:
      Authorization: "Bearer <token>"
    content_type: "application/json"
    payload: '{"value": {{ value }}}'
```

### Reading the value

`GET http://<ip>/api/value` with the same header returns `{"value": 42.5, "mode": "api"}`.
**This works in every mode**, not just API, so an automation can read what any mode is
showing. `value` is `null` just after a restart or a mode change, before the first reading.

### Behaviour worth documenting

- **After a restart the needle doesn't move until a new value arrives.** IDX doesn't
  remember the last value across a power cycle. Automations should resend periodically, or
  on Home Assistant start.
- **Changing other settings (time zone, pointer) keeps the current value.**
- **Values outside 0-100 are refused with an error, not clamped.** If the needle isn't
  moving, check the reply, which says why.
- **Sending a value while IDX is in another mode is refused** (error 409), because that
  mode would overwrite it within seconds.
- Error replies: 400 (not a number, or out of range), 401 (wrong or missing token), 409 (not
  in API mode).

### The token

- Every IDX generates its own random token. The owner never makes one up.
- It can only read and set the needle. It can't change settings, the WiFi, the password or
  the firmware. That's why it's safe to put in Home Assistant, and why it's separate from
  the device password.
- **New Token** on the mode page replaces it. Anything still using the old token stops
  working straight away (401). Only the device password can make a new token.
- A factory reset also produces a new token.
- The device password also works in place of the token, but recommend the token.

### Security note (one line is enough)

Traffic is plain HTTP on the home network, as with the rest of the IDX web interface.

---

## Part 2: Internal (skip)

- New `NoData` update status so API mode waits quietly before its first value.
- Unit tests for value parsing; integration tests for `/api/value` and `/api/token`.
