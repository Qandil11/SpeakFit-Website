# SpeakFit Google Play Submission Notes

Use this file when completing the Play Console App content sections.

## Privacy policy

Publish `PRIVACY_POLICY.md` at a public, non-PDF URL and paste that URL into Play Console.

Recommended URL if the repository is public:

`https://github.com/Qandil11/SpeakFit/blob/main/PRIVACY_POLICY.md`

Better long-term option:

Host the same policy on a small website or GitHub Pages page.

## Foreground service declaration

Foreground service type:

`microphone`

Description:

SpeakFit uses a microphone foreground service after the user starts tracking to detect speaking activity, estimate speaking duration, estimate words spoken, and update local communication statistics. Audio is processed on-device. SpeakFit does not save raw audio, conversations, or permanent transcripts.

User impact if deferred:

Speaking activity will not be counted until tracking starts.

User impact if interrupted:

SpeakFit will stop or pause tracking and speaking statistics may miss activity during the interruption.

Demo video should show:

1. Open SpeakFit.
2. Tap Start tracking.
3. Show the background microphone disclosure.
4. Tap I agree.
5. Grant microphone permission if prompted.
6. Show the persistent foreground notification.
7. Tap Stop tracking.

## Data Safety

### Data collected off-device

No user data is collected off-device by SpeakFit.

The app does not declare `INTERNET` permission and does not include networking code for uploading app data.

### Data shared

Conservative answer:

Declare optional sharing of Audio > Voice or sound recordings for App functionality only, because optional mood/language insights may hand short audio segments to Android’s on-device speech recognition service on the same device.

Details:

- Purpose: App functionality.
- Required or optional: Optional.
- Processed ephemerally: Yes.
- Used for ads: No.
- Used for analytics: No.
- Shared with servers: No.

If Google Play Console does not treat Android’s on-device speech recognition service as a third party in the relevant form wording, then declare no off-device collection and no third-party sharing. Keep the privacy policy wording conservative either way.

### Security practices

Data encrypted in transit:

Not applicable for SpeakFit backend traffic because SpeakFit does not transmit user data to a backend.

Users can request deletion:

Yes. SpeakFit provides in-app deletion controls:

- Clear all data
- Delete all insight data
- Delete voice profile

Independent security review:

No, unless a review is completed before submission.

## Permissions declaration

Dangerous/runtime permissions:

- `RECORD_AUDIO`: required to detect speaking activity through on-device microphone processing.
- `POST_NOTIFICATIONS`: required on Android 13+ so tracking can show a visible foreground notification.

Foreground-service permissions:

- `FOREGROUND_SERVICE`: required for foreground tracking service.
- `FOREGROUND_SERVICE_MICROPHONE`: required for Android 14+ microphone foreground service.

## Store listing wording to avoid

Do not claim:

- “Counts only your voice”
- “Owner voice recognition”
- “Biometric voice profile”

Current accurate wording:

SpeakFit creates local voice profile metadata now. Real on-device speaker verification is planned for a future release.

## Store listing privacy wording

Suggested short privacy copy:

SpeakFit tracks your speaking activity like a health app tracks steps. Audio is processed on-device. SpeakFit does not save recordings, conversations, or permanent transcripts. Only local statistics and optional insight counts are stored.
