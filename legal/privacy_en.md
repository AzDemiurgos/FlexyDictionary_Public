# Privacy Policy for Flexy Dictionary

Effective date: 2026-12-02

Developer: Demiurgos Forge
Support contact: [SUPPORT_EMAIL_REQUIRED]

## Data stored on your device

Flexy Dictionary has no account system or developer-operated backend. The app stores in app-private Android storage the profile name you enter, dictionaries and language pairs, words and their translations, transcription, part of speech, examples, notes, tags, images, ratings, review history, timestamps and app preferences.

Android Auto Backup and Android device-transfer backup are disabled. The app does not automatically upload your local data to cloud storage.

## Online word suggestions

When you manually select Auto-fill, or when you enable Automatic translation suggestions and enter a word, the app sends the requested word and source/target language codes over HTTPS to the MyMemory translation service. It may also send the word to the Free Dictionary API to request English dictionary metadata. If an English usage example is returned and an example translation is available, that example is sent to MyMemory. These requests can be visible to the services through normal network information such as IP address and request logs. The services process data under their own terms and privacy practices.

Profile name, ratings, review history, notes, images, full dictionaries and backups are not sent by these lookup flows. Automatic mode is off by default and requires an explicit in-app confirmation before it is enabled. You may keep using manual entry and choose not to use Auto-fill.

## Voice playback and advertising

Pronunciation uses only an installed Android text-to-speech voice that reports it does not require a network connection. The app does not record audio.

The current application includes Google Mobile Ads code, but production ads and ad requests are disabled. They can only be initialized under explicit debug-only test controls. The Android manifest removes ad identifier and AdServices permissions and removes the automatic Mobile Ads startup provider. No analytics, telemetry, crash reporting or advertising identifier collection is implemented by the app.

## Backups, exports and imports

Backup is user-initiated through Android's system file picker. Full backups can include profile, settings, words, images, ratings and review history; dictionary exports include the selected dictionary and its associated records. The destination is chosen by you and may be another app or cloud-storage provider. After export, that destination's policies control the copy.

Import reads only the file you select and temporarily copies it into app-private cache. Validation occurs before replacement, and full restore requires confirmation.

## Deletion and retention

You can delete dictionaries, words and tags within the app. Deleting a dictionary or word removes its dependent local study records and, where applicable, private image files. To delete all app-private data, uninstall Flexy Dictionary or clear its app data in Android settings. Android may retain system-level uninstall or backup records according to the operating system; Flexy Dictionary itself disables Android app backup.

Downloaded exports are not deleted by uninstalling the app. Delete those files using the app or storage provider where you saved them. Third-party lookup services determine retention of requests they receive; consult their policies for details.

## Security

Network suggestions use HTTPS. Local content remains in Android app-private storage, but the app does not add an additional application-level encryption layer. Device security, backups you create and third-party destinations you choose affect protection of exported files.

## Open source and licensing

Open Source Licenses in the About screen lists package notices supplied by the included libraries. The bundled language catalog also includes the Unicode CLDR license notice.

## Contact

Privacy questions and support requests should be sent to [SUPPORT_EMAIL_REQUIRED]. Replace this placeholder before publication.
