# androidCMED

> **Status: Archived / Not Maintained**
> This is a legacy Android (Java) project built around **2019–2020** and is preserved here strictly for archival and reference purposes. It is no longer actively maintained.

## Overview

An early Android Studio learning/prototype application in Java demonstrating multi-fragment UI navigation (`Top_fragment`, `Bottom_fragment`, `UpperFragment`, `LowerFragment`), `FragmentTransaction` callbacks between fragments and `MainActivity`, and shared application state (`GlobalClass`).

## Android & Build Environment (Original 2019–2020 Configuration)

| Component | Version |
|---|---|
| **Target / Compile SDK** | **Android 10** (`API Level 29`) |
| **Minimum SDK** | **Android 4.4 KitKat** (`API Level 19`) |
| **Build Tools** | `29.0.0` |
| **Android Gradle Plugin (AGP)** | `3.4.1` |
| **Gradle Wrapper** | `5.1.1` |
| **Language** | Java |
| **UI Libraries** | `androidx.appcompat:1.0.2`, `androidx.constraintlayout:1.1.3` |

## Legacy Build Note

Because this project dates back to 2019–2020, `build.gradle` references the now-deprecated `jcenter()` repository and older Gradle/AGP versions. Building it in a modern Android Studio installation requires migrating `jcenter()` to `mavenCentral()` and upgrading the Gradle wrapper, AGP, and `compileSdk` / `targetSdk` versions.

## Author

**Sakib Abrar Hossain** — [biostoicstician.github.io](https://biostoicstician.github.io/)
