# Update manifest — schema v1

`update.json` describes the release it is attached to. The app fetches the
copy attached to the latest release and decides whether to offer an update.

## Example

```json
{
  "schemaVersion": 1,
  "versionCode": 10100,
  "versionName": "1.1.0",
  "minSdk": 24,
  "minSupportedVersionCode": 10000,
  "apk": {
    "url": "https://github.com/smithded/meireirun-releases/releases/download/v1.1.0/MeireiRun-1.1.0.apk",
    "size": 0,
    "sha256": "<64 hex chars>"
  },
  "signingCertSha256": "<64 hex chars>",
  "publishedAt": "2027-01-15T09:00:00Z",
  "changelog": [
    "Autocomplete for Python, pandas and OpenCV",
    "Fix: input() could lose the first keystroke"
  ]
}
```

## Fields

| Field                     | Type     | Meaning                                                                 |
|---------------------------|----------|-------------------------------------------------------------------------|
| `schemaVersion`           | integer  | Manifest format version. Apps ignore manifests with a higher major.     |
| `versionCode`             | integer  | Android `versionCode`: `major*10000 + minor*100 + patch`.               |
| `versionName`             | string   | Human-readable version, `MAJOR.MINOR.PATCH`.                            |
| `minSdk`                  | integer  | Lowest Android API level supported by this APK.                          |
| `minSupportedVersionCode` | integer  | Installs below this must update before continuing (blocking prompt).    |
| `apk.url`                 | string   | Direct download URL of the APK.                                         |
| `apk.size`                | integer  | APK size in bytes.                                                      |
| `apk.sha256`              | string   | Lowercase hex SHA-256 of the APK.                                       |
| `signingCertSha256`       | string   | SHA-256 of the signing certificate; must match the installed app's.     |
| `publishedAt`             | string   | ISO-8601 UTC timestamp.                                                 |
| `changelog`               | string[] | User-facing release notes, one entry per line.                          |

## Rules the app applies

1. Offer the update only if `versionCode` is greater than the installed one
   and the device API level is at least `minSdk`.
2. Refuse to install if the SHA-256 or the signing certificate does not match.
3. Never downgrade.
