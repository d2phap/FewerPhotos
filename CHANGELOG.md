# 📝 FewerPhotos Changelog

## v1.2 – New UI & accent colors (Unreleased)

### New

- core: Added "Accent color" (Settings > Appearance)
  - Use the system accent color or choose Blue, Purple, Pink, Orange, Yellow, Green or Graphite
- core: Added "Report an issue" link to About

### Improvements

- core: Updated window controls, dialogs and keyboard navigation
- core: Settings and About can stay open while using the main window
- core: Smoother mouse wheel zoom in Sweep
- core: Added acrylic backdrop to thumbnail previews in the Sweep filmstrip
- core: Upgraded to Avalonia 12.2.2, SkiaSharp 4.159.0, Magick.NET 15.1.2 and ExifTool 13.71
- mac: Updated the main window title bar to match Settings

### Bugfixes

- core: Columns in Tidy flickered when switching between "By year" and "Year > Month"
- core: Long folder paths in Tidy overlapped the next column

## v1.1.0.1128 – New language packs

[Windows][windows] (November 28, 2026) and [macOS][macos] (November 29, 2026)

### New

- core: Added language packs for German, Spanish, French, Japanese, Simplified Chinese and Traditional Chinese

### Improvements

- core: Changing the app language in Settings takes effect immediately

### Bugfixes

- core: App crashed at startup on the first day of the month

## v1.0.0.1017 – Initial release

[Windows][windows] (October 20, 2026) and [macOS][macos] (October 27, 2026)

### New

- core: Added support for scanning multiple folders and drives in one session
- core: Added Duplicates to find exact copies and compare similar photos side by side
- core: Added Sweep to review blurry or dark photos, screenshots and accidental shots
  - Press `P` to keep a photo or `X` to mark it for quarantine
- core: Added Tidy to sort photos into year and month folders and rename files by date taken
- core: Added Preview to show pending file moves, renames and photos marked for quarantine
  - Press and hold "Apply" to start the cleanup
- core: Added Recovery to restore individual photos or all quarantined photos from a cleanup

[windows]: https://apps.microsoft.com/detail/9N7TLPKTC8TH
[macos]: https://apps.apple.com/app/id6824409643
