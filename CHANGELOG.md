# Changelog

## 0.2.1

- Fix the GSM-7 detection: the capitals with a grave accent (À È Ì Ò Ù), the
  ASCII grave accent and the tab are not in Android's GSM 03.38 table, so a
  message containing them is sent as UCS-2. They were counted as GSM, parts were
  cut at 152 characters, and Android failed every part (a French "À L'AIDE !"
  SOS never left). The table is now the one Android uses.
- Count the extension characters (`^ { } \ [ ~ ] | €`) as two septets when
  splitting and in `partCount()`, so a long message with them no longer
  overflows a part.

## 0.2.0

- Add `OksigeniaSms.rateLimit()` and `OksigeniaSmsRateLimit`: reads Android's
  per-app SMS rate limit (`sms_outgoing_check_max_count`; LineageOS exposes it
  as Trust → SMS message limit). Past it, Android holds messages behind an
  Allow / Deny dialog with no timeout, so an unattended sender should check it.
- Add `OksigeniaSms.partCount()`: how many parts `send()` uses for a message,
  which is what that limit charges per recipient.
- Name the rate-limit and short-code result codes (`limit_exceeded`,
  `short_code_not_allowed`, `short_code_never_allowed`) instead of `code_N`.
- Copyright notices now read Oksigenia SL.

## 0.1.1

- Trim the pubspec description to pub.dev's 60–180 character range.
- Add an `example/` and document the library and result constructor.
- No API or behaviour changes (pub.dev quality/score only).

## 0.1.0

- Initial release. Sends a long message as a single concatenated Android SMS
  using only the `SEND_SMS` permission — never `READ_PHONE_STATE` — via
  `sendMultipartTextMessage` with sent-status intents.
- GSM-7 / UCS-2 aware splitting; never breaks a surrogate pair.
- Per-part send confirmation surfaced as `sent` / `failed` / `unknown`.
- Works on Android 12–17 and GrapheneOS, with no Google Play Services.
