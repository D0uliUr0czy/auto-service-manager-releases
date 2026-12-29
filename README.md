# AUTO SERVICE MANAGER

**YOUR CAR YOUR RULES**

Official repository for downloading AUTO SERVICE MANAGER Android releases and receiving in-app updates.

## Latest published version

- **Version:** 1.1.0
- **Version code:** 4
- **Release:** [AUTO SERVICE MANAGER v1.1.0](https://github.com/D0uliUr0czy/auto-service-manager-releases/releases/tag/v1.1.0)
- **APK:** [Download AutoServiceManager.apk](https://github.com/D0uliUr0czy/auto-service-manager-releases/releases/latest/download/AutoServiceManager.apk)
- **Update information:** [version.json](https://github.com/D0uliUr0czy/auto-service-manager-releases/blob/main/version.json)

## Next version in preparation: 1.1.1

Version **1.1.1** is being prepared (version code **5**). It is not published yet. The update metadata and download link will be switched to 1.1.1 only after the matching signed APK has been built, verified and attached to its GitHub Release.

### Planned improvements

- Edit a vehicle's registration number while retaining its previous registration.
- Display the previous registration or identify the vehicle as **1ère main** when there is no previous registration.
- Automatically identify a temporary registration when it matches the final 6 or 8 characters of the VIN.
- Add confirmation dialogs before deleting supported records.
- Improve maintenance printing callback handling.
- Restore icons for the main shortcuts in the Plus menu.
- Update the developer contact information.
- General interface and reliability improvements.

## Main features

- Manage vehicles and their information.
- Record maintenance, repairs, expenses and replaced parts.
- Keep insurance and technical inspection records and reminders.
- Manage vehicle accessories.
- View maintenance history and dashboard information.
- Import and export vehicle data.
- Print maintenance records.
- Interface available in French, English and Arabic.
- Local data storage; core vehicle-management features are designed to work offline.

## Download and install

1. Open the [Releases page](https://github.com/D0uliUr0czy/auto-service-manager-releases/releases).
2. Select the latest published version.
3. Download the file named `AutoServiceManager.apk`.
4. Open the downloaded APK on your Android device and follow Android's installation prompts.

Android may ask you to allow installation from the source used to download the APK. Only install releases from this official repository.

## In-app updates

The application checks the update metadata in [version.json](https://github.com/D0uliUr0czy/auto-service-manager-releases/blob/main/version.json).

The metadata contains the current version name and code, APK download URL, SHA-256 checksum, release notes and whether the update is mandatory. The SHA-256 value must match the exact signed APK attached to the corresponding release.

**Important:** `version.json` must not advertise a new version before its matching APK is available. This prevents the in-app updater from offering an old or mismatched APK.

## Release history

- [v1.0.2](https://github.com/D0uliUr0czy/auto-service-manager-releases/releases/tag/v1.0.2)
- [v1.1.0](https://github.com/D0uliUr0czy/auto-service-manager-releases/releases/tag/v1.1.0)

## Important

- Do not rename the release APK: the expected asset filename is `AutoServiceManager.apk`.
- Keep the SHA-256 in `version.json` synchronized with the published APK.
- Previous releases remain available on the Releases page.

---

**AUTO SERVICE MANAGER — YOUR CAR YOUR RULES**  
Developed by Adel Hammoud.
