Other Shift-Left Infrastructure Missing in This Repo

  Ordered roughly from highest payoff to later-stage:

  1. ~~CI pipeline (no .github/workflows/): PRs aren't automatically gated on testDebugUnitTest, lintDebug, or
  assembleDebug (nor instrumented tests on an emulator)~~.
  2. ~~Formatting & static analysis: no .editorconfig, ktlint/spotless, or detekt—style rules live only in AGENTS.md
  and .idea/. Also no .gitattributes (CRLF/LF are mixed across files)~~.
  3. ~~Strict lint & StrictMode: no lint {} block (e.g., warningsAsErrors, explicit baseline) and no debug StrictMode
  in OrthophonApplication to catch accidental main-thread disk/network I/O early~~.
  4. Backup/privacy lockdown: android:allowBackup="true" in AndroidManifest.xml still points to empty sample
  app/src/main/res/xml/backup_rules.xml and app/src/main/res/xml/data_extraction_rules.xml—worth locking down before
  adding local storage.
  5. Release hardening: isMinifyEnabled = false and template app/proguard-rules.pro; R8/resource shrinking aren't
  exercised before release.
  6. ~~Dependency hygiene & security: no Dependabot/Renovate, Gradle dependency verification (gradle/verification-
  metadata.xml), or vulnerability scanning (e.g., OSV-Scanner)~~.
  7. ~~Automated test coverage & architecture guardrails: no Kover/JaCoCo report and no automated check enforcing that
  domain stays free of android.* imports (e.g., ArchUnit/Konsist or a simple Gradle check)~~.
  8. ~~Local crash-handling & diagnostics hook: no privacy-safe UncaughtExceptionHandler (no third-party crash SDKs per
  offline-first rules) or in-app debug log ring buffer sink yet~~.
  9. ~~Localization & a11y gates: French copy currently lives in values/strings.xml rather than values-fr/, with no
  automated translation-completeness check, and no automated Compose accessibility/screenshot tests yet~~.
  10. ~~Composition root / DI: manual object creation in Composables is fine today, but will make testing and swapping
  fakes harder as ViewModels and repositories grow~~.