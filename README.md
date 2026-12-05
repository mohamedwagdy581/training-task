<div align="center">

# 🛍️ Store App

**A Flutter shopping app on the DummyJSON API, with token login, a product grid with favorites and a product details screen.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![BLoC](https://img.shields.io/badge/State-Cubit-8A2BE2?style=flat-square)
![Dio](https://img.shields.io/badge/Networking-Dio-0A7EA4?style=flat-square)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-success?style=flat-square)

</div>

<!-- SCREENSHOTS: add 3-4 images in /screenshots (splash, onboarding, home grid, product details) and paste the gallery here -->

## ✨ Features

- **Splash routing**: first launch goes to onboarding; later launches go to Home if a token is saved, or to Login if not
- **Onboarding** pager with dot indicator
- **Login** against `dummyjson.com/auth/login`, with the access and refresh tokens saved in `shared_preferences`
- **Automatic token refresh**: a Dio interceptor adds the `Bearer` header and retries a request after a `401` by calling `auth/refresh`
- **Home**: auto-scrolling banner slider and a two-column product grid loaded from the API
- **Favorites**: tap the heart on any product; favorites are saved on the device and kept across restarts
- **Product details**: full-width product image, color picker, quantity stepper and an expandable "read more" description
- Responsive sizing with `flutter_screenutil`, and logging with `logger`

> **Work in progress:** Register and Forgot Password are not wired up yet (the Register route is commented out), category filtering is built in the cubit but hidden in the UI, and the cart, search and social sign-in buttons are placeholders.

## 🧱 Tech stack

| Layer | Tools |
|---|---|
| State management | `flutter_bloc` / `bloc` (Cubit) |
| Networking | `dio` with an auth/refresh interceptor |
| Routing | `go_router` |
| Local storage | `shared_preferences` |
| UI & utilities | `flutter_screenutil` (responsive sizing), `logger` |
| Backend | [DummyJSON](https://dummyjson.com) public test API |

## 📂 Project structure

Feature-first layout, with a cubit for each feature:

```
lib/
├── core/
│   ├── constants/   # colors, sizing, text styles, assets, API base URL
│   ├── network/     # DioHelper (interceptor + token refresh)
│   ├── storage/     # CacheHelper (shared_preferences, favorites)
│   ├── helper/      # AppLogger
│   └── utils/       # go_router config, extensions, shared widgets
└── features/
    ├── splash/      # SplashCubit: first-run / auth routing
    ├── onboarding/  # pager + OnboardingCubit
    ├── auth/        # login view, LoginCubit, form widgets
    └── home/        # data (ProductModel, ProductRepository) + cubits
                     # (products & favorites, banners, product details)
```

## 🚀 Getting started

```bash
git clone https://github.com/mohamedwagdy581/training-task.git
cd training-task
flutter pub get
flutter run
```

To log in, use one of the public demo users listed in the [DummyJSON users docs](https://dummyjson.com/docs/users).

## 👤 Author

**Mohamed Wagdy**, Flutter & iOS Developer · [GitHub](https://github.com/mohamedwagdy581) · [Email](mailto:mohamedwagdy2030@outlook.com)
