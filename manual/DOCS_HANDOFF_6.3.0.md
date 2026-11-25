# IDX Firmware 6.3.0 — Documentation Handoff

This lists every user-facing change in this release, for whoever updates the documentation.
Internal changes are listed at the end only so you know you can skip them.

One area changed: **signing in**. There is no longer a shared login. The owner chooses a
password during WiFi setup, and that password becomes the login.

This replaces the "Signing in" material from the 6.0.0 handoff. Treat Part 3 of
`DOCS_HANDOFF_6.0.0.md` as superseded.

---

## Breaking changes (lead with these)

1. **WiFi setup now asks the owner to choose a password for the IDX.** This step is required.
   Setup won't continue without it.
2. **`idx` / `idxsetup` no longer signs in to the web interface** on a set-up unit. The login
   is `idx` plus the password the owner chose.
3. **`idxsetup` is now only the setup network's password.** The setup network itself is
   unchanged.
4. **Units updated from 6.2.x** that never had their own password are sent straight to the
   password page the next time someone signs in. See Part 2.

---

## Why this changed

The UK's Product Security and Telecommunications Infrastructure (PSTI) Regulations 2023 apply
from 29 April 2024. Once a connectable product is set up, they ban passwords that are the same
on every unit. Each password must either be unique to that unit or chosen by the user. Before
this release, `idxsetup` kept working as the web login after setup on every unit, and the rules
don't allow that.

The setup network can keep `idxsetup`. It only exists before setup or after a factory reset,
and the rules only cover a product once it has left that factory state.

You don't need to explain the regulations in owner-facing documentation. A single sentence such
as "Every IDX is protected by a password you choose" is enough.

---

## Part 1 — The new setup step

### What the owner sees

The setup flow on a new or factory-reset unit:

1. Join `IDX-<serial>-setup` with the password `idxsetup`. (Unchanged.)
2. Pick their home WiFi network. (Unchanged.)
3. Enter that network's password and tap **Next**. (This button used to say "Connect".)
4. **New: "Choose a Password".** They enter a password for the IDX itself and tap **Connect**.
5. The success screen shows the device's address and the login details: user `idx` and **the
   password they just chose**. Previously this screen showed `idxsetup`.
6. **Finish Setup**. (Unchanged.)

For an open network (no WiFi password), step 3 is skipped and they go straight to step 4.
This was also true before.

### Password rules

| Rule | Value |
|---|---|
| Minimum length | 6 characters |
| Maximum length | 64 characters |
| Not allowed | `idxsetup` (the setup network's password) |
| Spaces | Allowed, including at the start or end, and kept exactly as typed |

The password is shown as plain text while it's typed, so the owner can check it. The page
asks them to write it down.

### Error messages the owner may see on that step

- "Use at least 6 characters." The password is too short.
- "That password can't be used. Choose your own, not the setup network's." They typed
  `idxsetup`.
- "Could not save the password. Try again." A storage fault on the device. This should be rare.

### If the WiFi connection fails

The password is saved before the device tries the WiFi. If the WiFi password was wrong and the
owner taps **Try Again**, they won't be asked for the device password again. The one they
already chose is kept.

### Re-entering setup later

The setup network can reopen on a unit that already has a password: after a WiFi reset from
Advanced, or when the router was down at boot. In those cases **the password step doesn't
appear**, and the existing password is kept. This is deliberate. Anyone near the device can
join the setup network with the printed password, so they mustn't be able to change the
owner's password from there.

After a **factory reset**, the password is erased along with everything else, so the step
appears again.

---

## Part 2 — Signing in

### Credentials

| | Value |
|---|---|
| Username | `idx` (always) |
| Password | The one chosen during WiFi setup |

The same login also covers firmware upload (`/update`).

### Changing it

Under **Advanced → Device Password**. Same rules as in setup. The browser will ask the owner
to sign in again afterwards. Firmware upload switches to the new password immediately, with no
restart needed.

### Forgotten password

The only fix is a **factory reset**: power the device off and on three times, keeping it
powered for under two seconds each time. This erases the password, the WiFi details and all
settings.

**Correction to older docs:** the 6.0.0 handoff said a forgotten password could be read from
the USB serial log. That was already untrue for a password the owner set, and it's now untrue
for everyone. The firmware never logs or displays the owner's password.

### Units updated from 6.2.x

A unit that was set up on older firmware and never given its own password has no owner
password after updating. Until it gets one:

- `idx` / `idxsetup` still signs in, but **every page redirects to Device Password**. The owner
  must choose a password before they can do anything else.
- Firmware upload is locked. It accepts no password until the owner has chosen one.

Units whose owner had already set a password under Advanced are unaffected and keep it.

**What to tell existing owners:** after updating, open the IDX in your browser straight away
and choose a password. Until you do, someone else on your network could choose one first and
lock you out. If that happens, a factory reset fixes it. Owners who would rather not take that
chance can factory-reset after updating and run setup again.

---

## Documentation surfaces

| Surface | Status |
|---|---|
| `README.md` | Updated in this release: WiFi setup steps and Signing in |
| Printed insert / packaging | **Needs action.** Add "you'll be asked to choose a password for your IDX — write it down". Remove any wording that presents `idxsetup` as the web login. Keep `idxsetup` as the setup network password. |
| Product page / store listing | Optional: "Protected by a password you choose. No shared default login." |
| Support / FAQ | Revised entries below |
| Message to existing owners | **Needs action.** See "Units updated from 6.2.x" above |

### Revised FAQ entries

- "It's asking for a password." — User `idx` and the password you chose during setup.
  (Replaces "`idx` / `idxsetup`".)
- "I've forgotten my password." — Factory reset: power off and on three times, keeping it
  powered for under two seconds each time. (Replaces "read the serial log".)
- "Setup won't let me continue." — Choose a device password of at least 6 characters, and not
  `idxsetup`.
- "I updated and now every page goes to Device Password." — Choose a password. Your unit
  didn't have one of its own yet.
- "Can I use `idxsetup` as my password?" — No. It's printed on every unit, so it would protect
  nothing.

---

## Related, but outside this release

The same regulations require two more things that aren't firmware. Listed here because they're
documentation work:

- **A published way to report security issues**: a contact point, plus when the reporter will
  hear back. It must be free, in English, and must not require personal details.
- **A published minimum period for security updates**, in plain English. On the product page
  it must be as prominent as the price.
- **A statement of compliance** included with every unit (a digital copy is acceptable).

None of these exist yet as far as this release goes.

---

## Not user-facing (ignore for documentation)

Listed only so you don't chase them:

- The setup page now passes the device password with the WiFi details. The device saves it
  before connecting.
- If no owner password exists, firmware upload is given a random password at boot, so it can't
  be used. The real password replaces it as soon as the owner chooses one.
- The boot log line for a unit with no owner password now says so, instead of recommending
  that the owner change it.
- Integration tests now require `DEVICE_PASSWORD`, and they check that a set-up unit rejects
  `idxsetup`. The test runner scripts stop with instructions if no password is available.
