# Dialer 2.0

Android dialer rebuild based on the supplied `SONIC-AI-DIALER-DEMO-main.zip`.

## Source delivery
The complete edited Android project is supplied as **Dialer-2.0-source.zip** in the ChatGPT conversation. It contains the existing app source plus this pass's SIM-routing changes, Customise Centre naming, version 2.0 metadata, and GitHub Actions build workflow.

## Important
This repository was empty when this work began. The GitHub integration available in this session can create and edit text files, but cannot push a local ZIP/directory as a complete Git tree. Therefore this README is committed here, while the full project is delivered as the ZIP rather than falsely claiming that the repository already contains a buildable Android project.

After the ZIP's project files are pushed into this repository, the included `.github/workflows/android.yml` builds a debug APK and uploads it as a workflow artifact.

## Verification
The local Gradle build could not start because the Gradle wrapper distribution host was unreachable from this environment. No APK build is claimed as successful.
