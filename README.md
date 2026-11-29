<div align="center">

# Sahyog

**A cooperative gig platform that connects local skilled workers with the people who need them.**

*Sahyog (सहयोग) means "cooperation".*

Smart India Hackathon · Problem statement **SIH26089**

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17%20%2B%20PostGIS-4169E1?logo=postgresql&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Run%20%7C%20SQL-4285F4?logo=googlecloud&logoColor=white)

</div>

---

## Overview

Electricians, plumbers, carpenters, cleaners and other local skilled workers usually find work through
word of mouth or through platforms that take a large commission. Sahyog is a booking app run by the
workers' own **cooperative**: customers find verified workers nearby, book a time slot and pay after
the job; workers manage their jobs, schedule and earnings; cooperative staff verify every worker
before they can take bookings.

The project is a complete, working system: an **Android app** with three modes (customer, worker and
admin) and a **Spring Boot backend** deployed on Google Cloud.

## Screenshots

| Find a worker | Book a slot | Pay after the job | Paid | Worker earnings |
|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/home.png" width="170" alt="Home screen with service categories and nearby workers"> | <img src="docs/screenshots/book.png" width="170" alt="Booking form with time slots and the choice of cash or online payment"> | <img src="docs/screenshots/pay.png" width="170" alt="Completed booking showing the amount to pay and a Pay button"> | <img src="docs/screenshots/paid.png" width="170" alt="Booking marked as paid online, with the review card and progress timeline"> | <img src="docs/screenshots/earnings.png" width="170" alt="Worker earnings split into received in cash, received online and still to collect"> |

## Features

### For customers
- Eight service categories, with search in English or Hindi (e.g. "बिजली", "नल")
- Workers near you, nearest first, with ratings, reviews and prices
- Book a two-hour slot and drop a pin on the map
- Live booking status, and a 4-digit **start code** the worker needs at the door
- **Pay after the job**: cash to the worker, or online by UPI, netbanking or card (Razorpay)
- Rate and review once the job is done

### For workers
- Profile with skills, up to eight services with prices, and a work area
- ID document upload and verification status
- Accept or decline requests, directions to the customer's pin, start the job with the customer's code
- Record cash payments in one tap
- Schedule by day, and earnings split into received in cash, received online and still to collect

### For the cooperative (admin)
- Overview: workers waiting for verification, bookings, live jobs, ratings, money collected
- Verification queue with the ID photo (screenshots blocked), a checklist, approve or reject with a reason
- Worker directory with search and filters; revoke a verification; every decision kept in an audit trail

### Throughout
English and Hindi · light and dark themes · purposeful animations · works offline from saved data ·
screen-reader labels

## How it works

```mermaid
flowchart LR
    subgraph Phone["Android app"]
        UI["Compose UI<br/>customer · worker · admin"] --> VM["ViewModels"] --> Repo["Repositories"]
        Repo <--> Room[("Room cache")]
    end
    Repo -- "HTTPS + Firebase ID token" --> API["Spring Boot API<br/>(Cloud Run)"]
    API --> DB[("PostgreSQL + PostGIS<br/>(Cloud SQL)")]
    API --> GCS[("ID photos<br/>(private bucket)")]
    API -- "verify payments" --> RZP["Razorpay"]
    Repo -. "phone sign-in" .-> FB["Firebase Auth"]
```

- **The server is the source of truth.** Roles, verification, booking rules and payments are enforced
  on the server, so a modified app cannot skip them.
- **Offline-first reads.** Screens read from the local Room cache and refresh from the API; changes to
  shared data (bookings, payments) are confirmed by the server before they appear.
- **Booking lifecycle** (server-enforced):

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Requested
    Requested --> Accepted: worker accepts
    Requested --> Declined: worker declines
    Requested --> Expired: nobody accepts in time
    Requested --> Cancelled: customer cancels
    Accepted --> Cancelled: customer cancels
    Accepted --> OnTheWay: worker sets off
    OnTheWay --> InProgress: customer's start code
    InProgress --> Completed: worker completes
    Completed --> [*]: paid, then rated
```

- **Payments** happen after the job. Online payments go through Razorpay's checkout, and the server
  marks a booking paid only after checking the payment signature **and** asking Razorpay directly that
  the right amount was captured. Cash is recorded by the worker who did the job.

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Tech stack

| Layer | Technology |
|---|---|
| Android app | Kotlin, Jetpack Compose, Material 3, MVVM + Clean Architecture, Hilt, Navigation Compose |
| On the device | Room cache and DataStore preferences (wiped on sign-out) |
| Networking | Retrofit, OkHttp, kotlinx.serialization |
| Sign-in | Firebase Authentication (phone number + one-time code) |
| Maps | Google Maps SDK for Android, Geocoder, Google Maps directions |
| Payments | Razorpay Standard Checkout (Android), verified on the server |
| Server | Spring Boot 4.1 (Kotlin, Java 25), Spring Security (Firebase JWT), JdbcClient, Flyway |
| Database | PostgreSQL 17 + PostGIS (distance search) |
| Cloud | Google Cloud Run, Cloud SQL, Cloud Storage, Secret Manager (Mumbai region) |
| Testing | JUnit, Turbine, MockWebServer, Room migration tests, Testcontainers, Android Lint |

## Project structure

```
app/                 Application, MainActivity, navigation shells, Razorpay checkout bridge
core/
  common/            Results and errors, dispatchers, time, validation
  model/             Domain models (pure Kotlin)
  data/              Repositories, Retrofit API, offline-first caching
  database/          Room database, DAOs, migrations
  datastore/         User preferences
  designsystem/      Theme, components, icons, motion
  location/          Location and address lookup
  ui/                Shared UI helpers and formatting
  testing/           Test doubles and fixtures
feature/
  auth/ onboarding/ discovery/ booking/ worker/ account/ admin/
backend/             Spring Boot server (separate Gradle build), deploy scripts
build-logic/         Gradle convention plugins
docs/                Architecture, milestone checklist, licenses, screenshots
```

## Getting started

### Prerequisites
- Android Studio (recent stable), with its bundled JDK
- An Android device or emulator running Android 8.0 (API 26) or newer
- For the server: JDK 25 (Android Studio's bundled runtime works) and Docker Desktop

### 1. Firebase
Create a Firebase project with **Phone** sign-in enabled, add an Android app with the package name
`com.sahyog.app` and your signing certificate's SHA-1/SHA-256, and place its `google-services.json`
in `app/`. The file is git-ignored.

### 2. Local configuration
Create or edit `local.properties` in the project root (git-ignored):

```properties
# Google Maps SDK for Android key, restricted to this app. Optional: without it the map picker is hidden.
MAPS_API_KEY=your-maps-key

# API address. Optional: defaults to http://127.0.0.1:8080/ (the laptop server over USB).
# SAHYOG_API_URL=https://your-server.example.com/
```

### 3. Run the server

```sh
cd backend
./gradlew bootRun
```

This starts PostgreSQL + PostGIS in Docker, applies the migrations and serves on
`http://localhost:8080` with fictional sample workers. Connect a phone over USB and forward the port:

```sh
adb reverse tcp:8080 tcp:8080
```

Online payments are optional. To enable them with Razorpay **test** keys, create
`backend/config/application.properties` (git-ignored):

```properties
sahyog.razorpay.key-id=rzp_test_...
sahyog.razorpay.key-secret=...
```

Without keys, the app simply offers cash payment only. See [backend/README.md](backend/README.md)
for admin accounts, the API and cloud deployment.

### 4. Run the app
Open the project in Android Studio and run the `app` configuration, or:

```sh
./gradlew :app:installDebug
```

## Testing

```sh
./gradlew testDebugUnitTest                      # app unit tests
./gradlew :core:database:connectedDebugAndroidTest   # Room migration tests on a device
./gradlew lintDebug                              # Android Lint
cd backend && ./gradlew test                     # server tests against a real PostGIS (Docker)
```

Every milestone is also checked end to end on a physical Android 16 device.

## Security and privacy

- **No secrets in the repository.** API keys live in git-ignored `local.properties` and
  `backend/config/`; in the cloud, the database password and payment key secret are in Secret Manager.
- **Every request is authenticated.** The server verifies each Firebase ID token with Google's keys.
- **Roles come from the server.** Admin access is granted by server configuration, never from the app.
- **Payments cannot be faked** by a modified app: only the server, which holds the key secret, can
  confirm a payment, and it checks with Razorpay itself.
- **Minimal personal data.** Locations are rounded for public display, ID photos are stored in a
  private bucket and never cached on phones, and personal data on the phone is wiped at sign-out.

## Deployment

The server deploys to Google Cloud (Cloud Run, Cloud SQL, Cloud Storage, Secret Manager) with
`backend/deploy/deploy.sh`, and everything is removed again with `backend/deploy/teardown.sh`.
See [backend/README.md](backend/README.md).

## Roadmap

- [x] Customer, worker and admin modes
- [x] Bookings with start codes, reviews, maps and location
- [x] Cloud backend with worker verification
- [x] Payments after the job: cash or online (Razorpay)
- [ ] Push notifications (Firebase Cloud Messaging)
- [ ] Live payments after the cooperative's Razorpay verification; payment webhook
- [ ] Release hardening (R8, accessibility pass) and Play Store release

The detailed milestone list is in [docs/CHECKLIST.md](docs/CHECKLIST.md).

## Team

Built for the Smart India Hackathon (SIH26089) by **Ayush Singh** and **Rishav Rihalia**.

## License

No open-source license has been chosen yet, so all rights are reserved by the authors.
Third-party notices for bundled assets are in [docs/licenses](docs/licenses).
