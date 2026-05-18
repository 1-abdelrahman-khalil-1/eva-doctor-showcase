# EVA Doctor

Doctor-facing mobile application in the EVA healthcare ecosystem.

## 1. Hero Section

EVA Doctor supports the clinical side of the EVA ecosystem, with workflows centered on schedule handling, patient review, and doctor-side updates:

- consultation queue and schedule handling
- patient interaction and profile review
- doctor profile/settings management
- reviews and notification handling

## 2. Ecosystem Context

EVA Doctor is the clinician-facing counterpart to EVA Client and EVA Hospital. It focuses on day-to-day doctor workflows instead of patient self-service.

## 3. Engineering Highlights

- Feature modules are grouped by clinical workflow, so consultations, chats, reviews, and settings stay isolated.
- Riverpod separates fetch flows from action flows, which keeps screen state simple and makes refresh points explicit.
- AutoRoute handles the navigation graph through generated route classes instead of manual route wiring.
- Shared API helpers centralize request setup, error handling, and auth headers for all doctor-facing screens.
- Arabic/English localization is wired through the same persistence and RTL-aware patterns used across the EVA ecosystem.

## 4. Screenshots / Demo Placeholder

- Product walkthrough: ADD_VIDEO_OR_GIF_LINK
- App screenshots: ADD_SCREENSHOT_LINKS

## 5. Tech Stack

- Flutter (Dart 3)
- flutter_riverpod
- auto_route + build_runner
- dio
- slang / slang_flutter
- shared_preferences

## 6. Architecture Overview

1. Bootstrap initializes app preferences and locale state before the first route resolves.
2. Navigation lives in a dedicated AutoRoute layer with generated outputs checked into the build flow.
3. Features keep repository, provider, and screen code separate so clinical logic stays local to each domain.
4. Shared core utilities handle dialogs, navigation helpers, and async UI states in one place.
5. API and error handling follow the same reusable path across consultation, review, and profile flows.

## 7. Simplified Folder Structure

```text
lib/
  app/
    core/
    features/
      auth/
      chats_screen/
      consultations/
      consultation_settings/
      home/
      intro/
      main_screen/
      notifications/
      patient_profile/
      reviews/
      settings/
      static_pages/
  generated/
  router/
  eva_app.dart
  main.dart
```

## 8. System Architecture Diagram (ASCII)

```text
Presentation Layer
      |
      v
Riverpod Providers
      |
      v
Feature Repositories
      |
      v
Core API Helpers
      |
      v
EVA Backend
```

## 9. My Responsibilities / Scope

- Delivered doctor-facing workflow screens and the surrounding state flow.
- Structured Riverpod providers around read screens, mutations, and refreshes.
- Kept API integration consistent through shared repositories and response handling.
- Maintained the navigation graph and generated route layer.
- Reused shared components and utilities to avoid one-off UI behavior.

## 10. Repository Notes

- This repository is maintained as a portfolio showcase.
- The README stays focused on implementation shape and clinical workflow coverage.
