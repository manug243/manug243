<p align="center">
  <img alt="Kotlin, Compose Multiplatform, Material 3, Lottie, Koin, Room, Coil" src="https://raw.githubusercontent.com/manug243/manug243/main/assets/stack.svg"/>
</p>

---

### WeList &nbsp;<img align="absmiddle" alt="Private beta" src="https://img.shields.io/badge/status-private%20beta-0A8240"/>

Shared shopping lists for groups, built with Kotlin Multiplatform and Compose Multiplatform. Create a party, invite people and check off items together across all your stores, with live updates in the native apps. Personal lists work without an account and stay on your device. One codebase for Android, iOS, Desktop and Web, in English and German, with light and dark themes, plus a Spring Boot backend in Kotlin. Currently in private beta on Android.

---

### knit &nbsp;<a href="https://central.sonatype.com/artifact/io.github.manug243/knit"><img align="absmiddle" alt="Maven Central" src="https://img.shields.io/maven-central/v/io.github.manug243/knit?label=Maven%20Central&color=0A8240"/></a>

Native navigation for Compose Multiplatform, built on Navigation 3: one Compose tree, one navigation state, no Swift. On iOS you get a real `UITabBar` and `UINavigationBar` (Liquid Glass when built with the iOS 26 SDK), on Android Material 3 bars with a rail on wide screens and predictive back. Desktop (JVM) and Web (js and wasmJs) are targets as well; the web targets compile but have not been tried in a browser yet. Published on [Maven Central](https://central.sonatype.com/artifact/io.github.manug243/knit).

---

### compose-skeleton &nbsp;<a href="https://central.sonatype.com/artifact/io.github.manug243/compose-skeleton"><img align="absmiddle" alt="Maven Central" src="https://img.shields.io/maven-central/v/io.github.manug243/compose-skeleton?label=Maven%20Central&color=0A8240"/></a>

<a href="https://github.com/manug243/compose-skeleton">
<img src="https://raw.githubusercontent.com/manug243/manug243/main/assets/demo-rounded.svg" width="20%" align="right"/>
</a>

Layout-aware skeleton placeholders with one synchronized shimmer for Compose Multiplatform. You keep building the real component and add `Modifier.skeleton()` where you would add a background. Four modes (`Shimmer`, `Solid`, `Keep`, `Hide`) decide what each element does while loading, and the style is fully customizable: colors, shape, shimmer width, tilt, speed and direction. Published on [Maven Central](https://central.sonatype.com/artifact/io.github.manug243/compose-skeleton) for Android, Desktop and iOS, all from `commonMain`.

<br clear="right"/>

---

### gello-app &nbsp;<a href="https://github.com/manug243/gello-app"><img align="absmiddle" alt="Archived" src="https://img.shields.io/badge/status-archived-6e7781"/></a>

A Kotlin Multiplatform demo app for lab journals with gel image analysis (Android, iOS, Desktop). Sign in, organize journals and entries, search across them, and create entries in a guided flow with image cropping and automatic lane detection. Shared UI with Compose Multiplatform, Koin, Room and Ktor. Built as a school project.
