# Face Verify: On-Device Face Recognition with Liveness for Android

**Category:** Mobile Development · **Year:** 2026

**GitHub:** https://github.com/sumonhub/face-verify

![Face Verify recognising an enrolled person](screenshots/match.png)

Face Verify is an Android library and test app that tells you who is in front of the camera, and checks they are really there. You enroll several people by name, then a face check asks for a random challenge (blink, turn left or turn right), rejects printed photos and screen replays, and identifies the person among everyone enrolled. Everything runs on the phone: models are bundled, faces are stored encrypted, and the app's own code has no networking.

**Tech:** Kotlin, Jetpack Compose, CameraX, ML Kit, LiteRT, MVI, Koin, Android

---

## Problem

- Most face-unlock demos only compare two faces, so a photo of the person on another screen can fool them.
- Real cameras give bad input: dim rooms, tilted heads, closed eyes, blur and strong back-light all lower the score, and a plain recogniser just guesses.
- Sending faces to a server for matching creates a privacy and compliance problem that many apps can't accept.

## Solution

- **1:N identification.** Several people can be enrolled. The best match must reach the model's threshold and beat the runner-up by a margin, otherwise the result is "ambiguous" instead of a guess.
- **Active liveness plus anti-spoofing.** A random blink or head-turn challenge is followed by two MiniFASNet models that reject printed photos and screen replays, even when the challenge was performed.
- **Quality gates and face-metered camera.** Frames are rejected for a small, off-centre or tilted face, closed eyes, and dark, bright, blurry or unevenly lit crops, and the user is told why. Exposure is metered on the face and lifted by up to +2 EV from the face's own brightness.
- **Private by design.** Only names and embeddings are stored, encrypted with AES-256-GCM and a non-exportable Android Keystore key. No face images are kept.
- **Reusable and testable.** The face feature sits in one `core/` package with a small public API (`FaceVerifier`, an enrollment flow, model settings). The engine is pure Kotlin, so alignment, matching, quality and liveness are covered by JVM unit tests with no emulator. An offline benchmark script compares embedding models on the same crops.

---

## My Role

Creator and sole developer. I designed the pipeline end to end: landmark alignment to the ArcFace template, the enrollment and verification sessions, the liveness and quality logic, the encrypted template store, the Compose UI in English and Bengali, and the test app and offline benchmark used to calibrate thresholds. I also tracked down a real bug, where ML Kit's mirrored eye labels collapsed every face crop on front cameras, and fixed it with a regression test and a pipeline version that flags old enrollments.

---

## More Projects

[View all projects](https://sumonlogs.com/project)
