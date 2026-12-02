# FlutterLandingPage

> A simple landing page for a beauty store - header, hero and footer - built with Flutter for web.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Web](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

A Flutter web landing page for "Peta Beauty", a makeup store: a single static page with a header, a hero section and a footer. Same page idea as FlutterResponsiveLanding, but this is the minimal version - a fixed two-column layout with no responsive breakpoints.

## Features

- Header with logo, nav items (Home, Donate, Contact Us, Login, Shop)
- Hero section with headline, subtitle and two call-to-action buttons beside the product image
- Footer with copyright line and social links (Twitter, Facebook, LinkedIn, Instagram)
- Reusable rounded button component
- Google Fonts (Poppins and Reenie Beanie) throughout

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Fonts | `google_fonts` 1.0.2 |
| Icons | `cupertino_icons` 1.0.2 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/FlutterLandingPage.git
cd FlutterLandingPage
flutter pub get
flutter run -d chrome
```

## Project structure

```
lib/
  main.dart          # Entry point, theme (Poppins), home HomeScreen
  constants.dart     # Colors
  components/        # Header, Footer, MainButton
  screens/home/      # Home screen + hero (jumbotron) section
assets/images/       # logo.png, main.png (hero image)
web/                 # Web shell (index.html, manifest, favicon)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
