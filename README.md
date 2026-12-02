# Flutter Wallet UI

> A polished digital-wallet UI built purely with Flutter widgets and custom animations — onboarding, stacked credit cards with Hero transitions, and a swipe-to-pay button.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![UI](https://img.shields.io/badge/focus-UI%20%26%20animation-ff69b4)

## Highlights

- **Onboarding** — "My Wallet" intro with a *Get Started!* CTA
- **Wallet home** — card stack with empty-state messaging
- **Credit cards** — list ↔ detail with `Hero` animations between screens
- **Payment bottom sheet** — choose *Sending Card* and *Receiving Card*
- **Swipe-to-pay button** — custom drag gesture with threshold, snap-back and rotation animation (`AnimatedBuilder` + `Transform`)
- **Dashed border containers** drawn with a custom painter
- Zero third-party UI packages — everything is hand-built widgets

## Structure

```
lib/
├── main.dart
├── home_page.dart
├── on-boarding/on_boarding_page.dart
├── credit-cards/  credit_cards_page · credit_card_page · credit_card
├── payment/       payment_bottom_sheet · payment_button
└── core/
    ├── constants.dart · style.dart · utils.dart · data.dart
    └── widgets/   wallet · dashed_border_container
```

## Getting Started

```bash
git clone https://github.com/AnbuAnan/Flutter_wallet_ui.git
cd Flutter_wallet_ui
flutter pub get
flutter run
```

## Author

**Anand G** — Flutter Developer · [GitHub](https://github.com/AnbuAnan)
