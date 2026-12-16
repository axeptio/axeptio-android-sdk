<img src="https://github.com/user-attachments/assets/c4c2d3a6-52a1-4515-b27f-4041af19fcf6" width="600" height="300"/>

# Package axeptio-android-sdk

> **Status: LTS.** 2.7.0 is the long-term-support version of the legacy Android SDK: it works, but known bugs are not always fixed and it gets no new features. Versions older than 2.7.0 are deprecated: upgrade at least to 2.7.0.
> For a new integration, or an app on Android 13 or later, use the [native Android SDK](https://github.com/axeptio/native-android-sdk).


[![License](https://img.shields.io/badge/license-Axeptio%20Terms-blue.svg)](https://www.axept.io/fr/?axeptio_contract=terms_of_use_en) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/axeptio/sample-app-android/pulls)  [![Axeptio SDK Version](https://img.shields.io/github/v/release/axeptio/axeptio-android-sdk)](https://github.com/axeptio/axeptio-android-sdk/releases) [![Kotlin Integration](https://img.shields.io/badge/Integration-Kotlin%20%26%20Compose-blue)](https://github.com/axeptio/sample-app-android/tree/main/samplekotlin) [![Android SDK Compatibility](https://img.shields.io/badge/Android%20SDK-%3E%3D%2026-blue)](https://developer.android.com/studio)

This repository contains the Axeptio Android SDK, a powerful library for managing user consent in compliance with privacy regulations. It allows Android developers to seamlessly ask for and collect user consent for data processing, ensuring compliance with frameworks like GDPR and CCPA.

## 📑 Table of Contents
1. [Supported Standards](#supported-standards)
2. [Java Support (EOL)](#java-support-eol)
3. [Implementation](#implementation)
4. [Releases](#releases)
5. [License](#license)

This repository contains the Axeptio Android SDK Github-Package.
<br><br><br>
## Supported Standards
The **Axeptio Android SDK** supports the following consent management frameworks and standards:
- **IAB TCF v1** (Transparency and Consent Framework)

- **IAB TCF v2** (Transparency and Consent Framework)

- **Google Consent Mode v2**
<br><br><br>

## ⚠Java Support (EOL)
Java language support was **dropped in 2.2.0**. The **Axeptio Android SDK** is Kotlin-only.

- `@JvmStatic` annotations removed from `AxeptioSDK.instance()` and `AxeptioAPIRepository.instance()`
- The `samplejava` sample module has been removed

**Migration:** replace `AxeptioSDK.instance()` with `AxeptioSDK.INSTANCE.instance()`, or migrate your consumer to Kotlin. Consumers compiled against pre-2.2.0 releases may hit `NoSuchMethodError` at runtime — recompile against 2.2.0 or later.

See [release notes 2.2.0](releases/2.2.0.md) for the full breaking-change details.
<br><br><br>

## 🚀Implementation
The SDK is published on GitHub Packages, which requires authentication even to read. Create a GitHub personal access token (classic) with the `read:packages` scope, then expose your username and the token to Gradle as `GITHUB_ACTOR` and `GITHUB_TOKEN`.

On a local machine, export them before building:

```shell
export GITHUB_ACTOR=<your GitHub username>
export GITHUB_TOKEN=<your personal access token>
```

In GitHub Actions, `GITHUB_ACTOR` is already set, but `GITHUB_TOKEN` is not an environment variable by default. Store the token as a repository secret and map it in the build step:

```yaml
- run: ./gradlew assembleRelease
  env:
    GITHUB_TOKEN: ${{ secrets.AXEPTIO_PACKAGES_TOKEN }}
```

Add the repository to `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.pkg.github.com/axeptio/axeptio-android-sdk")
            credentials {
                username = System.getenv("GITHUB_ACTOR")
                password = System.getenv("GITHUB_TOKEN")
            }
        }
    }
}
```

Then add the dependency to your module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("io.axept.android:android-sdk:2.7.0")
}
```

For detailed implementation instructions and configuration steps, please refer to the official [sample apps repository](https://github.com/axeptio/sample-app-android) The repository provides example applications and step-by-step guides to help you integrate the **Axeptio Android SDK** into your project.
<br><br><br>

## Releases
Latest release: **2.7.0** (LTS)

| Version | Release notes |
|---|---|
| 2.7.0 | [notes](releases/2.7.0.md) — LTS |
| 2.6.0 | [notes](releases/2.6.0.md) |
| 2.5.1 | [notes](releases/2.5.1.md) |
| 2.5.0 | [notes](releases/2.5.0.md) |
| 2.4.0 | [notes](releases/2.4.0.md) |
| 2.3.0 | [notes](releases/2.3.0.md) |
| 2.2.0 | [notes](releases/2.2.0.md) — ⚠️ Java EOL |
| 2.1.2 | [notes](releases/2.1.2.md) |
| 2.1.1 | [notes](releases/2.1.1.md) |
| 2.1.0 | [notes](releases/2.1.0.md) |

<br><br><br>

## License

Versions published before 1.2.0 were released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) and remain governed by it. Starting from version 1.2.0, this SDK is licensed under Axeptio's licensing terms as set out below (see also the [LICENSE](LICENSE) file). English and French versions follow.

### IMPORTANT LICENSE NOTICE

Starting from version 1.2.0, this content is subject to Axeptio's licensing terms, which are accessible at: https://www.axept.io/fr/?axeptio_contract=terms_of_use_en By using this content, you acknowledge that you hold a valid Axeptio license and expressly agree to these Licensing Terms.

**Mandatory Updates:** To ensure optimal performance, security, and compatibility with Axeptio services, you are required to use the most up-to-date version of this content. Agilitation disclaims any liability, warranty, or technical support for issues or security vulnerabilities arising from the use of outdated versions.

### AVIS IMPORTANT CONCERNANT LA LICENCE

A partir de la version 1.2.0, ce contenu est soumis aux termes de la licence Axeptio, disponibles à l'adresse suivante : https://www.axept.io/fr/?axeptio_contract=terms_of_use_fr En utilisant ce contenu, vous reconnaissez disposer d'une licence Axeptio valide et accepter sans réserve ces Conditions de Licence.

**Mises à jour obligatoires :** Afin de garantir des performances optimales, la sécurité et une compatibilité avec les services d'Axeptio, vous êtes tenu d'utiliser la version la plus récente de ce contenu. Agilitation décline toute responsabilité, garantie ou obligation de support technique pour les problèmes ou failles de sécurité résultant de l'utilisation de versions obsolètes.



