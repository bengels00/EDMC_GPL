# Changelog

## Unreleased

- Fixed compatibility with current EDMarketConnector locale API by switching GPL number formatting to `Locale.string_from_number()`.
- Fixed plugin translation binding so `_()` uses `l10n.translations.translate` instead of the unbound class method.
- Removed legacy Python 2 `iso-8859-1` encoding from translated UI labels and faction strings.
- Hardened faction lookup against missing EDSM matches so journal updates no longer fail with `IndexError` when a faction is absent from the API response.
- Hardened EDSM faction requests so empty, invalid, or forbidden responses no longer crash the plugin; the code now logs a warning and keeps running.
- Verified the plugin loads and processes a synthetic `FSDJump` journal event successfully under the current EDMC environment.
