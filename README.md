# OptimCare – Clinical follow-up mobile app

A Flutter + Firebase app (Android and web) that helps nurses follow hospitalised patients and lets supervisors manage the nursing team: patient files, clinical exams, care plans, handovers and PDF reports.

## Features

- **Two roles**: Nurse and Supervisor, with Firebase Authentication (email / password)
- **Password reset workflow**: a nurse sends a reset request, the supervisor sees pending requests and triggers a Firebase reset email
- **Patient file** (Firestore): personal and general information, needs, clinical exam, care plan, evaluation – each with an edit screen
- **Care handover** ("passation"): record the care given during a shift
- **Status colours**: each patient is shown in red / orange / green / grey depending on the evaluation (worsening, stagnation, improvement, in progress)
- **Delayed-care alerts**: every 15 minutes the nurse view checks for patients whose care plan has not been updated for more than 2 hours and shows an in-app alert
- **PDF export** of the medical file (`pdf` + `printing`)
- **Supervisor dashboard**: list of nurses, list of patients, password requests
- **Web build** configured for Firebase Hosting (`firebase.json`, public folder `build/web`)

## Tech stack

- Flutter / Dart (SDK ^3.7.2), French UI (`flutter_localizations`)
- Firebase: Authentication, Cloud Firestore, Hosting (web)
- Packages: `pdf`, `printing`, `flutter_screenutil`, `intl`, `reorderables`, `flutter_launcher_icons`

## Project structure

```
lib/
├── main.dart                    # Firebase init (web / Android options)
├── Home.dart, AcceuilPage.dart  # welcome and role choice
├── NurseLoginPage.dart, SuperviseurConxPage.dart, SuperviseurRegisterPage.dart
├── dashboard_inf.dart, DashboardSuperviseur.dart
├── ListePatient.dart, ListeInfermiers.dart, dossierMedicale.dart
├── CollecteDonnes.dart, ExamenClinique.dart, Evaluation.dart, passation.dart
├── edit_*.dart                  # edit screens of the patient file
├── demandes_mdp_page.dart       # password reset requests
└── pdf.dart                     # PDF generation
web/                             # web build + firebase-config.js
firebase.json, .firebaserc       # Firebase Hosting
```

## Getting started

### Prerequisites

- Flutter SDK (Dart 3.7+)
- A Firebase project with Email/Password authentication and Firestore
- Firebase CLI (only for web deployment)

### Configuration

The Firebase options are written in `lib/main.dart` (web and Android), `web/firebase-config.js` and `android/app/google-services.json`. Replace them with your own project, for example with `flutterfire configure`.

### Run

```bash
flutter pub get
flutter run              # Android device / emulator
flutter run -d chrome    # web
```

### Deploy the web version (Firebase Hosting)

```bash
flutter build web
firebase deploy --only hosting
```

## What I'd improve

- CI: `.github/workflows/ci.yml` is empty, so there is no working pipeline yet. A first job should run `flutter pub get`, `flutter analyze`, `flutter test` and `flutter build web` on each push, and could deploy to Firebase Hosting.
- Repository hygiene: the `.firebase/` hosting cache is committed (it should be in `.gitignore`), the default counter `widget_test.dart` does not match the app, and `firebase_dynamic_links` and `flutter_local_notifications` are declared but not used (Dynamic Links is a discontinued Firebase service).
- Configuration and security: generate `firebase_options.dart` instead of hardcoding options in `main.dart`, and version Firestore security rules so that a nurse can only access the patients of her service.

---

*Author: Takoua Khedhri*
