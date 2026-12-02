MoYa VPN

Project: MoYa VPN Android
Platform: Android
Repository: MoyaVPN
Development Branch: "moya-vpn-android"

---

1. Project Overview

MoYa VPN is an Android VPN application based on a modular architecture.

The project focuses on secure connectivity, reliable VPN operation, and a simple Persian and English user interface.

The application uses an Xray-based VPN engine and Android VPNService.

2. Repository Structure

The project uses a dedicated development branch:

"moya-vpn-android"

Android application source:

"app/moya-vpn/"

GitHub Actions workflow:

".github/workflows/moya-vpn-android.yml"

The "main" branch is reserved for the repository's main files and documentation.

3. Development Goals

- Android VPNService integration.
- Xray-based VPN engine.
- Modular engine architecture.
- Secure connection management.
- DNS and IP leak protection.
- Persian and English interface.
- Reliable connection and disconnection.
- Android compatibility.

Psiphon integration is currently excluded. Keep a placeholder for possible future integration.

4. AI Coding Agent Instructions (Omni)

Omni is authorized to inspect, develop, repair, and prepare this project for Android builds.

Step 1: Inspect

1. Read this README.
2. Inspect the complete repository.
3. Inspect the "moya-vpn-android" branch.
4. Review existing source files and configurations.
5. Identify missing components and build problems.
6. Preserve all completed development work.

Step 2: Development

1. Work within the existing Android project.
2. Preserve the current architecture.
3. Fix existing errors before adding unnecessary components.
4. Avoid duplicate files and dependencies.
5. Keep changes isolated from unrelated projects.

Do not restart development from scratch.

Step 3: Build Configuration

Prepare the project for automated Android builds.

Requirements:

- Java 17.
- Compatible Gradle version.
- Android SDK.
- Correct Android Gradle Plugin.
- Required dependencies.

Workflow location:

".github/workflows/moya-vpn-android.yml"

Step 4: GitHub Actions

The workflow must:

1. Support manual execution.
2. Support builds triggered by pushes to the development branch.
3. Configure Java and Android SDK.
4. Execute the appropriate Gradle build task.
5. Generate the Android APK.
6. Upload the APK as a downloadable artifact.
7. Preserve useful build logs.

Do not report a successful build unless an APK was actually generated.

5. VPN Functionality

Inspect and verify:

- VPNService implementation.
- Xray engine integration.
- TUN initialization.
- Connection and disconnection.
- DNS configuration.
- Routing configuration.
- Resource cleanup.
- Permission handling.

TUN, DNS, IPv6, and IP leak protection must be tested on a real Android device before being reported as verified.

6. Security Requirements

- Never expose API keys or private credentials.
- Never commit secrets to GitHub.
- Review external dependencies.
- Preserve Android permission requirements.
- Avoid DNS and IP leaks.
- Do not weaken existing security protections.
- Review third-party licenses.

7. Repository Protection

Before modifying files:

1. Check Git status.
2. Inspect the current branch.
3. Review existing changes.
4. Preserve completed work.

Never:

- Delete unrelated files.
- Overwrite source files without inspection.
- Force-push.
- Change the main branch without authorization.
- Commit or push without explicit approval.
- Mix this project with other MoYa projects.

8. Required Final Report

After each major development stage, report:

1. Files inspected.
2. Files created.
3. Files modified.
4. Dependencies added or changed.
5. Build errors and fixes.
6. Build result.
7. APK location and file size.
8. GitHub Actions status.
9. Device testing status.
10. Remaining tasks.

Clearly separate completed, uncompleted, tested, and untested features.

9. Development Policy

The primary objective is a stable, secure, maintainable Android VPN application.

Prefer repairing and integrating existing code over unnecessary rewrites.

Make incremental changes and verify each stage.

The final objective is a working Android APK generated through GitHub Actions and verified on a real device.

---

Current Status: Development and build verification pending.

End of Project Instructions