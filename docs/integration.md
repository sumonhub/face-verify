# Integration and calibration

How to drop the face feature into another Android app, and how to tune its thresholds.

## Reusing the feature in another app

| What | Where |
|---|---|
| Code | `app/src/main/java/com/sumonlogs/faceverify/core/` (whole folder) |
| Strings | `res/values/face_strings.xml`, `res/values-bn/face_strings.xml` |
| Resources | `res/values/face_colors.xml`, style `Theme.FaceVerify.FaceCheck` in `res/values/themes.xml` |
| Models | `assets/SFace.tflite`, `assets/spoof_model_scale_2_7.tflite`, `assets/spoof_model_scale_4_0.tflite` and their NOTICE files; optionally `assets/MobileFaceNet.tflite`. Keep `noCompress += 'tflite'` |
| Manifest | `CAMERA` permission, the two non-required camera `uses-feature`s, the ML Kit `DEPENDENCIES` meta-data and the `FaceCheckActivity` entry |
| Backup | exclude `datastore/face_templates.preferences_pb` (see `res/xml/*_rules.xml`) |
| Dependencies | CameraX 1.4.2 (core, camera2, lifecycle, view), `com.google.mlkit:face-detection:16.1.7`, `com.google.ai.edge.litert:litert:1.4.1` |
| Release | the R8 rules in `src/main/keepRules/rules.keep` (LiteRT must be kept) |

The `harness/` package belongs to the test app; leave it out when reusing the feature.

Then load `faceModule` in Koin.

## Public API

- `FaceVerifier.enrolledFaces`: everyone enrolled (id, name, enrolment time), as a Flow.
- `FaceVerifier.verify()`: opens the camera flow and always returns a `FaceMatchResult` with the recognised person, if any.
- `FaceVerifier.deleteEnrollment(id)`: removes one person.
- `NavGraphBuilder.faceEnrollmentGraph(...)` / `FaceEnrollmentFlow(...)`: name → capture → done; enrolls one new person per run.
- `FaceModelSettings`: which model is active and its threshold (for testing and calibration).
- `FaceDiagnostics`: numbers and timings for a debug panel (optional).

## Calibrating the threshold

Starting thresholds are guesses (both models start at a strict 0.75; SFace's own reference is 0.363), and the anti-spoof cut-off
(`spoofMinScore`, 0.5) is the model's own decision point. After every check the test app asks whether the
result was right. A right accept or a wrong refusal records the best person's score as a genuine one,
anything else as a stranger's; the calibration card shows how many strangers got in and how many
right people were refused at the current threshold, and suggests one. Test with several people,
different light, glasses on and off, and people who look alike.
