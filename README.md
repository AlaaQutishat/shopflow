# ShopFlow 🛍️

A production-grade Flutter e-commerce application demonstrating scalable architecture and modern engineering practices.

## Tech Stack & Architecture
- **Architecture:** Clean Architecture (Domain, Data, Presentation) + `fpdart` (`Either` error handling)
- **State Management:** `flutter_bloc` (BLoC & Cubit) + `bloc_concurrency`
- **Dependency Injection:** `get_it` & `injectable`
- **Networking:** `dio` with `QueuedInterceptor` for JWT access/refresh token flow
- **Routing & Deep Linking:** `go_router` with Auth Guards, `StatefulShellRoute`, and App/Universal Links
- **Testing:** Unit, BLoC (`bloc_test`), and Widget tests with `mocktail`
- **CI/CD:** GitHub Actions (format, analyze, test coverage, release build)
- **API:** [DummyJSON](https://dummyjson.com)