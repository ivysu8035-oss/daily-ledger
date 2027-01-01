# Changelog

## 1.2.1 - 2027-01-01
- Fix escaped regular expressions used to parse spoken dates and amounts.
- Remove a duplicated voice-input panel and duplicate control IDs.
- Keep speech recognition as a draft-only workflow; users must review and save manually.
- Bump the Service Worker cache to v4 so installed clients fetch the corrected interface.
- Preserve existing IndexedDB records and settings.

## 1.2.0 - 2027-01-01
- Improve voice bookkeeping date parsing for relative and explicit dates.
- Support common Chinese-number amounts and custom category matching.
- Prevent date numerals from being mistaken for transaction amounts.
- Improve Service Worker cache versioning and offline navigation fallback.
- Preserve the existing IndexedDB database and record schema.

## 1.1.0
- Add income and expense category management.
- Add speech-recognition draft entry for transaction details.

## 1.0.0
- Initial offline-first PWA with local IndexedDB bookkeeping, savings goals, charts, filters and import/export.
