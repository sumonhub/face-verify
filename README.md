<h1 align="center">Face Verify</h1>

<p align="center">
  <b>On-device face enrollment and identification for Android, with liveness and anti-spoofing.</b><br>
  Enroll several people, then ask the camera who is there. Photos and screen replays are refused.<br>
  Everything runs on the phone: no server, no account, and no networking code in the app.
</p>

<p align="center">
  <a href="https://github.com/sumonhub/face-verify/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/sumonhub/face-verify/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="Licence" src="https://img.shields.io/badge/licence-Apache--2.0-blue"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android%208.1%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.2-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white">
  <img alt="On-device ML" src="https://img.shields.io/badge/ML-on--device%20(LiteRT%20%2B%20ML%20Kit)-FF6F00">
</p>

<p align="center">
  <img src="docs/screenshots/home.png" width="19%" alt="Home screen">
  <img src="docs/screenshots/enroll.png" width="19%" alt="Enrollment">
  <img src="docs/screenshots/challenge.png" width="19%" alt="Liveness challenge: blink slowly">
  <img src="docs/screenshots/match.png" width="19%" alt="Face recognised">
  <img src="docs/screenshots/result.png" width="19%" alt="Result and calibration prompt">
</p>
<p align="center"><sub>Home · enrollment · liveness challenge · match · result. Screenshots from a real phone running the test app.</sub></p>

## Why this project

Face unlock is easy to demo and hard to get right. A recogniser that only compares two faces is fooled by
a photo of the person, mis-scores a badly lit or tilted face, and guesses when two people look alike.
Face Verify is a complete, reusable pipeline built to close those gaps. Its logic is covered by unit tests
that run without a device.

- **Identifies, not just matches.** 1:N search across everyone enrolled. If two people score too close to
  call, the result is "ambiguous" instead of a guess.
- **Hard to fool.** A random challenge (blink, turn left, turn right) plus two anti-spoofing models that
  reject printed photos and screen replays, even when the challenge was performed.
- **Honest about bad input.** Frames are rejected for a small, off-centre or tilted face, closed eyes,
  and dark, bright, blurry or unevenly lit crops, and the user is told why.
- **Private by design.** Only embeddings and names are stored, encrypted with a non-exportable Android
  Keystore key. No face images are kept, and the app's own code never sends anything over the network.
- **Reusable.** The face feature lives in one `core/` package with a small public API, separate from
  the test app.

## Features

- **Multi-person enrollment** by name, with a duplicate-face check.
- **Active liveness** shown beside the oval as an arrow to turn to or a blinking eye.
- **Passive anti-spoofing** with two MiniFASNet models (2.7× and 4.0× crops).
- **Camera tuned for faces.** Auto-exposure and white balance are metered on the face, and exposure
  compensation lifts a dim face by up to +2 EV, steered from the face's own brightness (it works even on
  front cameras that ignore metering points). The screen stays on at full brightness while capturing.
- **Calm guidance.** Hints appear only when a problem lasts, so a single dark frame doesn't flash a warning.
- **English and Bengali.**
- **A test app** to enroll people, verify, switch models, tune the threshold and watch live timings. After
  every check you say **Right** or **Wrong**, and it counts right person let in, stranger turned away,
  wrong person let in and right person turned away, then suggests a threshold.

## How a face check works

```mermaid
flowchart LR
    A[Camera frame] --> B[ML Kit: face,<br/>landmarks, angles]
    B --> C{Quality gates}
    C --> D[Liveness:<br/>blink / turn L / turn R]
    D --> E[Capture 3<br/>front frames]
    E --> F[Anti-spoof<br/>2 models]
    F --> G[Align to 112×112<br/>+ SFace embedding]
    G --> H[Cosine vs each<br/>person's templates]
    H --> I{Threshold<br/>+ margin}
```

1. **Enrollment** captures 8 front-facing frames at least 350 ms apart, so they cover natural movement,
   and stores their embeddings. A frame that disagrees with the group (a blink, a blur) is dropped, and
   enrollment fails only if fewer than 5 agree. Turning left and right is a liveness check only, and those
   frames are not stored. The same tracked face must stay in view throughout, and a face that is already
   enrolled is refused.
2. **Alignment.** Each crop is aligned with a weighted least-squares fit on 4 landmarks (eyes and mouth
   corners) to the ArcFace 112×112 template. The eyes count double: they are rigid, while the mouth corners
   move with every smile. The nose is left out because ML Kit reports the nose base and the template holds
   the nose tip. Frames must be within 8° of straight on, because the template is frontal.
3. **Anti-spoofing runs first.** A face scored as fake is never embedded.
4. **Verification** averages the embeddings of 3 front frames after the liveness challenge and compares them
   with the average of each person's templates.
5. **Decision.** The best person must reach the model's threshold *and* beat the runner-up by
   `FaceConfig.identifyMargin`; otherwise the result is `AmbiguousMatch`.

Every template carries a pipeline version. When the pipeline changes, people enrolled under the old one are
listed as "enroll again" instead of silently scoring lower. The slow work (anti-spoofing, embedding,
matching) runs on a worker thread, not the camera thread, after the models are warmed up in the background.

## Engineering highlights

- **A pure Kotlin engine.** Sessions, matching, alignment, quality gates and liveness take plain numbers and
  arrays, and camera frames sit behind a small `FaceFrame` interface, so the logic is covered by JVM unit
  tests with no emulator.
- **A real bug, found by measuring.** ML Kit's left and right eye labels are mirrored on front cameras. The
  alignment trusted them, so the fit collapsed and every crop was the whole frame squeezed into a corner,
  which made every earlier score meaningless. It now aligns on image position, a regression test
  (`MirroredLandmarksTest`) pins it, and a pipeline version flags old enrollments instead of trusting them.
- **Exposure steered from the face, not the frame.** The app reads the face's own brightness and nudges
  exposure compensation, instead of relying on camera metering points that many front cameras ignore.
- **An offline benchmark.** `tools/face_eval.py` compares models and template strategies on the same
  crops with ROC, EER, TAR at a chosen FAR and open-set identification, picking the threshold on one half of
  the people and judging it on the other half. See [`docs/face-evaluation.md`](docs/face-evaluation.md).
- **Calibration built into the app**, so a threshold comes from real right and wrong answers, not a guess.

## Models

| Model | Role | Licence |
|---|---|---|
| [SFace](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface) (OpenCV Zoo), default | Face embedding (128-d) | Apache-2.0 |
| MobileFaceNet (converted from [sirius-ai](https://github.com/sirius-ai/MobileFaceNet_TF)), optional | Face embedding (192-d) | Code Apache-2.0; **weights are research-only, get a legal review before commercial use** |
| [MiniFASNet](https://github.com/minivision-ai/Silent-Face-Anti-Spoofing) 2.7× and 4.0× | Anti-spoofing | Apache-2.0 |
| ML Kit Face Detection (bundled) | Detection, landmarks, head angles, eye-open probability | Google ML Kit terms |

Embeddings from different models can't be compared, so each enrollment records its model and only the
active model's people are matched. Sources, hashes and licence texts are in the NOTICE files in
`app/src/main/assets/`.

## Tech stack

| Area | Choice |
|---|---|
| Language / UI | Kotlin 2.2, Jetpack Compose, Material 3 |
| Camera | CameraX 1.4 |
| ML runtime | LiteRT 1.4 (TensorFlow Lite) on CPU, ML Kit face detection 16.1 |
| Architecture | MVI view models, Koin dependency injection, a pure Kotlin engine with no Android types |
| Storage | DataStore + AES-256-GCM with an Android Keystore key |
| Build | AGP 9.4, R8 in release, baseline profile, `minSdk 27` |
| CI | GitHub Actions: unit tests, lint, debug build |

## Architecture

```
app/src/main/java/com/sumonlogs/faceverify/
├── core/
│   ├── api/      public API: FaceVerifier, enrollment graph, settings, diagnostics
│   ├── engine/   pure logic: alignment, matching, quality, liveness, sessions (unit-tested)
│   │   └── android/   CameraX analyzer, ML Kit, LiteRT embedder and spoof detector, Keystore store
│   ├── ui/       Compose screens: enrollment, face check, camera preview, components, theme
│   ├── di/       Koin module (load faceModule to use the feature)
│   └── mvi/      small MVI base
├── harness/      test app: model switch, threshold, calibration, performance, debug panel
└── MainActivity.kt

docs/                 backend API spec, offline evaluation, integration guide
tools/                offline evaluation scripts
```

## Security and privacy

- Names and embeddings are encrypted at rest (AES-256-GCM, non-exportable Keystore key). No face images are
  stored. The selfie of a check is only returned to the caller and is never written to disk.
- The app's own code has no networking, analytics or crash reporting. Names, embeddings, face images,
  calibration answers and timings stay on the device.
- One caveat: Google ML Kit pulls in the Google Data Transport library, which adds the `INTERNET`
  permission to the merged manifest (it is there for ML Kit's own usage metrics). This app never hands it
  any face data. If you need a build that cannot reach the network at all, remove the permission with
  `tools:node="remove"` in your manifest and test that detection still works.
- Backup is disabled for the template store, because the Keystore key can't be restored.

## Performance and size

- Release builds use R8 and ship a baseline profile. Models are loaded and warmed up in the background when
  the enrollment or camera screen opens.
- A release APK with `arm64-v8a` and `armeabi-v7a` was about **65 MB** (models are about 41 MB of that)
  before Firebase was removed; it has not been re-measured since.
- The test app has a **Performance** card with per-stage average and p95 timings (detection, frame
  conversion, alignment, each anti-spoof model, embedding) and a thread benchmark. Use a release build to
  read it. Per-device numbers are not published yet.

## Getting started

Requires Android Studio with a recent Android SDK, JDK 17 or newer, and a phone or emulator with a camera
(Android 8.1 or newer).

```bash
./gradlew :app:assembleDebug        # debug build
./gradlew :app:testDebugUnitTest    # unit tests
./gradlew :app:lintDebug            # lint
./gradlew :app:assembleRelease      # R8 + baseline profile (unsigned; sign it to install)
```

The launcher activity is the test app: enroll a person, run a check, and read the debug panel.

## More documentation

- [`docs/integration.md`](docs/integration.md): reuse the feature in another app, the public API, and
  calibrating the threshold.
- [`docs/face-evaluation.md`](docs/face-evaluation.md): the offline benchmark and how to read its report.
- [`docs/backend-face-template-api.md`](docs/backend-face-template-api.md): API spec for storing templates
  on a backend.

## Roadmap

Working today: enrollment, 1:N identification, active liveness, two-model anti-spoofing, encrypted
storage, quality gating, a calibration test app, release optimisation and an offline benchmark.

Next, in order:
1. Pick evidence-based thresholds for each model and the anti-spoof cut-off with the offline benchmark and
   the in-app calibration. Only data from pipeline version 4 on counts, because earlier scores came from the
   collapsed crop described above.
2. Accuracy work, partly done (accurate mode, no nose, enrollment, lighting gates, template version):
   measure it, then decide on a stronger landmark source.
3. UX: overlap capture with the challenge, a countdown on the check screen, retry advice after a failure,
   accessibility.
4. Experiments: a cheaper anti-spoof cascade and a quantized embedding model, kept only if accuracy holds.

## Credits and licence

Released under the [Apache License 2.0](LICENSE). This project builds on SFace and the OpenCV Zoo, MiniFASNet
from minivision-ai/Silent-Face-Anti-Spoofing, MobileFaceNet from sirius-ai, and Google ML Kit, CameraX and
LiteRT. Each model's licence is listed in [Models](#models).

Made by **SumOn**. More projects and write-ups at **[sumonlogs.com](https://sumonlogs.com)**.
