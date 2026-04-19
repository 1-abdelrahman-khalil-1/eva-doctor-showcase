# Eva Doctor

## System Context

This project is part of the EVA system. All EVA applications are connected together as one ecosystem.

Related Projects:

- [Eva Client](PUT_LINK_HERE)
- [Eva Hospital](PUT_LINK_HERE)
- [Eva Store](PUT_LINK_HERE)

## Overview

Eva Doctor is the companion application to Eva Client, designed specifically for healthcare professionals. This app empowers doctors to manage their schedules, conduct consultations, interact with patients, and handle their professional profiles efficiently.

## Demo

(Add your demo video here)
[Watch Demo](PUT_YOUR_VIDEO_LINK_HERE)

## Features

- **Doctor Authentication:** Secure login and registration for doctors.
- **Consultation Management:** View, schedule, and manage video or text-based consultations.
- **Patient Interaction:** Communicate with patients through a built-in chat feature.
- **Patient Profiles:** Access patient profiles and medical histories to provide better care.
- **Schedule Management:** Set availability and manage appointment slots using a calendar.
- **Review Management:** View and respond to patient reviews and feedback.
- **Profile and Settings:** Manage professional profiles, consultation fees, and other settings.
- **Notifications:** Receive real-time alerts for new appointments, messages, and cancellations.
- Supports both English and Arabic.

## Tech Stack

- **Framework:** Flutter
- **State Management:** Flutter Riverpod
- **Routing:** Auto Route
- **API Client:** Dio
- **UI:** Table Calendar, Image Picker

## Architecture

The project follows a feature-driven architecture, consistent with its client-side counterpart. Each feature is organized into a separate module, promoting a clean and maintainable codebase. The `core` directory houses shared widgets, services, and constants, while the `features` directory contains the specific functionalities for the doctor's app. Riverpod is used for state management, ensuring a scalable and reactive application.

## Folder Structure

```
lib/
├── app/
│   ├── core/
│   └── features/
│       ├── auth/
│       ├── chats_screen/
│       ├── consultations/
│       ├── consultation_settings/
│       ├── home/
│       ├── intro/
│       ├── main_screen/
│       ├── notifications/
│       ├── patient_profile/
│       ├── reviews/
│       ├── settings/
│       └── static_pages/
├── generated/
├── router/
├── eva_app.dart
└── main.dart
```

## How It Works

Doctors can sign up and log in to the app to start managing their practice. The home screen provides a dashboard with an overview of upcoming appointments and recent activities. Doctors can set their availability in the calendar, and patients can book slots accordingly. The app facilitates communication through a chat feature and allows doctors to view patient profiles before a consultation.

## Dependencies

- `flutter_riverpod`: For state management.
- `auto_route`: For navigation and routing.
- `dio`: For making HTTP requests to the API.
- `table_calendar`: For managing schedules and appointments.
- `image_picker`: For profile picture and document uploads.

## Notes

- This application is a well-designed tool for doctors, providing all the necessary features to manage their digital practice.
- The consistent architecture with the client app likely simplifies development and maintenance.
- The feature set is comprehensive, covering all major aspects of a doctor's workflow in a digital healthcare platform.
