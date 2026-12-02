MoYa Smart VPN

Project: MoYa Smart VPN
Version: 0.3.0
Platform: Android
Repository: MoYaVPN

---

1. Project Overview

MoYa Smart VPN is an Android VPN application designed with a modular architecture, secure connectivity, and a simple bilingual user interface.

The project aims to provide reliable VPN connectivity through an Xray-based engine and Android VPNService.

2. Source Archive

The source archive is located at:

"MoYaSmartVPN-0.3.0-source.zip"

This archive is the source package for version 0.3.0.

Before making changes:

- Inspect the archive.
- Verify its integrity.
- Inspect the project structure.
- Identify existing source files and dependencies.
- Check whether the repository already contains newer or modified project files.

Do not assume that the ZIP archive is newer than the existing repository.

3. Main Development Goals

- Android VPNService integration.
- Xray-based VPN engine.
- Modular engine architecture.
- Secure connection management.
- DNS and IP leak protection.
- Persian and English user interface.
- Reliable connection and disconnection handling.
- Android compatibility.

Psiphon integration is currently excluded. Keep only a placeholder for possible future integration.

4. Instructions for AI Coding Agents (Omni)

Omni is authorized to inspect, develop, repair, and prepare this project for Android builds.

Follow these instructions in order:

Step 1: Repository Inspection

1. Inspect the complete repository.
2. Read this README.
3. Locate and inspect the source archive.
4. Verify the archive integrity.
5. Compare the archive with existing repository files.
6. Identify missing files, duplicate files, and build configuration problems.
7. Report the initial project status.

Step 2: Project Integration

1. Extract the source archive into a temporary workspace.
2. Inspect all Android modules.
3. Identify the correct Gradle configuration.
4. Check dependencies and library versions.
5. Integrate the source without overwriting unrelated repository content.
6. Preserve existing working code whenever possible.

Do not blindly replace the repository with the ZIP contents.

Step 3: Build Preparation

Configure the project for automated Android builds.

Requirements:

- Java 17.
- Compatible Gradle version.
- Required Android SDK.
- Correct Android Gradle Plugin.
- Required Android dependencies.

Create or update:

".github/workflows/android-build.yml"

The workflow must:

1. Run on manual workflow dispatch.
2. Support builds triggered by pushes to the main branch.
3. Set up Java and Android SDK.
4. Configure Gradle.
5. Build the Android APK.
6. Preserve build logs.
7. Upload the generated APK as a GitHub Actions artifact.

Use the actual Gradle project structure. Do not assume the APK module or task name.

Step 4: Build and Error Resolution

1. Execute the Gradle build.
2. Inspect build errors.
3. Fix errors without unnecessary architectural changes.
4. Repeat the build after each required correction.
5. Record the final build result.

Do not report a successful build unless the APK file was actually generated.

Step 5: VPN Functionality

Inspect and verify:

- VPNService implementation.
- Xray engine integration.
- TUN initialization.
- Connection and disconnection.
- DNS configuration.
- Routing configuration.
- Resource cleanup.
- Permission handling.

Do not claim that VPN connectivity or TUN functionality works without real device testing.

5. Security Requirements

Security is a priority.

- Do not expose API keys, passwords, or private credentials.
- Do not commit secrets to GitHub.
- Do not enable withdrawal permissions for exchange-related features.
- Do not introduce unnecessary external dependencies.
- Review dependency licenses and security risks.
- Preserve Android permission requirements.
- Avoid DNS and IP leaks.
- Do not weaken existing security protections to make the build pass.

6. Repository Protection Rules

Before modifying files:

1. Check Git status.
2. Inspect existing commits.
3. Identify modified and untracked files.
4. Create a safe working state.

Never:

- Delete unrelated files.
- Overwrite existing source without inspection.
- Remove existing project modules without approval.
- Force-push to the main branch.
- Commit secrets or generated temporary files.
- Change the project architecture without a clear technical reason.

Keep changes focused and explain important modifications.

7. GitHub Actions

Workflow location:

".github/workflows/android-build.yml"

Expected build output:

"APK downloadable from GitHub Actions Artifacts"

The workflow must not report success if the APK does not exist.

Use clear artifact names, including the project name and version.

8. Required Final Report

After completing the work, provide a report containing:

1. Files inspected.
2. Files created.
3. Files modified.
4. Dependencies added or changed.
5. Build errors found and fixed.
6. Gradle build result.
7. APK output path and file size.
8. GitHub Actions workflow status.
9. TUN and VPN testing status.
10. Remaining problems and required actions.

Clearly separate:

- Completed
- Not completed
- Tested successfully
- Not tested

Never describe an untested feature as working.

9. Development Policy

The primary objective is to produce a stable, secure, maintainable Android VPN application.

Prefer repairing and integrating existing code over unnecessary rewrites.

Make incremental changes, validate them, and preserve working functionality.

Do not stop after creating the workflow file. The objective is to obtain a real APK through GitHub Actions.

---

Project Status: Development and build verification pending.

End of Project Instructions