# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## 2026-12-18

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`platform_linux` - `v0.1.4+1`](#platform_linux---v0141)
 - [`ubuntu_localizations` - `v0.6.0+1`](#ubuntu_localizations---v0601)
 - [`ubuntu_test` - `v0.3.0+1`](#ubuntu_test---v0301)
 - [`ubuntu_flavor` - `v0.5.0+4`](#ubuntu_flavor---v0504)
 - [`ubuntu_widgets` - `v0.9.0+1`](#ubuntu_widgets---v0901)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `ubuntu_flavor` - `v0.5.0+4`
 - `ubuntu_widgets` - `v0.9.0+1`

---

#### `platform_linux` - `v0.1.4+1`

 - **FIX**: loosen mockito version constraint.
 - **FIX**(ubuntu_localizations): preserve supported native translations (#552).

#### `ubuntu_localizations` - `v0.6.0+1`

 - **FIX**(ubuntu_localizations): preserve supported native translations (#552).
 - **FIX**(l10n): translated using Weblate (Macedonian).
 - **FIX**(l10n): translated using Weblate (Spanish).
 - **FIX**(l10n): translated using Weblate (Esperanto).
 - **FIX**(ubuntu_localizations): remove redundant test import.
 - **FIX**(ubuntu_localizations): use Sweden country code for Swedish.

#### `ubuntu_test` - `v0.3.0+1`

 - **FIX**: loosen mockito version constraint.
 - **FIX**(ubuntu_localizations): preserve supported native translations (#552).


## 2026-11-25

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_lints` - `v0.4.3`](#ubuntu_lints---v043)

---

#### `ubuntu_lints` - `v0.4.3`

 - **FEAT**(ubuntu_lints): disable avoid_redundant_argument_values.


## 2026-11-17

### Changes

---

Packages with breaking changes:

 - [`ubuntu_localizations` - `v0.6.0`](#ubuntu_localizations---v060)
 - [`ubuntu_test` - `v0.3.0`](#ubuntu_test---v030)
 - [`ubuntu_widgets` - `v0.9.0`](#ubuntu_widgets---v090)

Packages with other changes:

 - There are no other changes in this release.

---

#### `ubuntu_localizations` - `v0.6.0`

 - **BREAKING** **FEAT**(ubuntu_localizations): migrate to standalone UI localizations.

#### `ubuntu_test` - `v0.3.0`

 - **BREAKING** **FEAT**(ubuntu_test): use standalone Yaru test helpers.

#### `ubuntu_widgets` - `v0.9.0`

 - **BREAKING** **FEAT**(ubuntu_widgets): migrate to standalone Material.


## 2026-11-13

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`platform_linux` - `v0.1.4`](#platform_linux---v014)
 - [`ubuntu_localizations` - `v0.5.2+6`](#ubuntu_localizations---v0526)
 - [`ubuntu_flavor` - `v0.5.0+3`](#ubuntu_flavor---v0503)
 - [`ubuntu_widgets` - `v0.8.2+1`](#ubuntu_widgets---v0821)
 - [`ubuntu_test` - `v0.2.3+4`](#ubuntu_test---v0234)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `ubuntu_flavor` - `v0.5.0+3`
 - `ubuntu_widgets` - `v0.8.2+1`
 - `ubuntu_test` - `v0.2.3+4`

---

#### `platform_linux` - `v0.1.4`

 - **FIX**: breakage with `platform: 3.2.0`.
 - **FEAT**: allow overriding desktop and distro for tests (#501).
 - **FEAT**: allow overriding desktop and distro.

#### `ubuntu_localizations` - `v0.5.2+6`

 - **FIX**(l10n): translated using Weblate (Japanese).
 - **FIX**(l10n): translated using Weblate (Georgian).
 - **FIX**(l10n): translated using Weblate (Japanese).


## 2026-10-16

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`platform_linux` - `v0.1.3`](#platform_linux---v013)
 - [`ubuntu_flavor` - `v0.5.0+2`](#ubuntu_flavor---v0502)
 - [`ubuntu_localizations` - `v0.5.2+5`](#ubuntu_localizations---v0525)
 - [`ubuntu_test` - `v0.2.3+3`](#ubuntu_test---v0233)
 - [`ubuntu_widgets` - `v0.8.1+1`](#ubuntu_widgets---v0811)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `ubuntu_widgets` - `v0.8.1+1`

---

#### `platform_linux` - `v0.1.3`

 - **FIX**: resolve CI failures caused by newer dependencies.
 - **FEAT**: add COSMIC desktop environment (#524).
 - **FEAT**: add COSMIC desktop environment.

#### `ubuntu_flavor` - `v0.5.0+2`

 - **FIX**: resolve CI failures caused by newer dependencies.

#### `ubuntu_localizations` - `v0.5.2+5`

 - **FIX**: gen-l10n.
 - **FIX**(l10n): translated using Weblate (Azerbaijani).
 - **FIX**(l10n): translated using Weblate (Swedish).
 - **FIX**(l10n): translated using Weblate (Azerbaijani).
 - **FIX**(l10n): added translation using Weblate (Azerbaijani).
 - **FIX**(l10n): translated using Weblate (Slovak).
 - **FIX**(l10n): translated using Weblate (Italian).
 - **FIX**(l10n): translated using Weblate (Chinese (Simplified Han script)).
 - **FIX**(l10n): translated using Weblate (Slovak).
 - **FIX**(l10n): translated using Weblate (Arabic).
 - **FIX**(l10n): translated using Weblate (Greek).

#### `ubuntu_test` - `v0.2.3+3`

 - **FIX**: resolve CI failures caused by newer dependencies.


## 2026-08-13

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_localizations` - `v0.5.2+4`](#ubuntu_localizations---v0524)

---

#### `ubuntu_localizations` - `v0.5.2+4`

 - **FIX**(l10n): Add en_GB translations.
 - **FIX**: Correctly fallback to en.


## 2026-06-17

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_lints` - `v0.4.2`](#ubuntu_lints---v042)

---

#### `ubuntu_lints` - `v0.4.2`

 - **FEAT**(ubuntu_lints): preserve trailing commas.


## 2026-05-14

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.8.1`](#ubuntu_widgets---v081)

---

#### `ubuntu_widgets` - `v0.8.1`

 - **FIX**(ubuntu_widgets): adjust scroll alignment to satisfy boundary tests.
 - **FIX**(a11y): resolve focus traps and silent semantics in ListWidget.
 - **FEAT**(ubuntu_widgets): expose errorMaxLines for ValidatedFormField.


## 2026-04-15

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_localizations` - `v0.5.2+3`](#ubuntu_localizations---v0523)

---

#### `ubuntu_localizations` - `v0.5.2+3`

 - **FIX**(l10n): translations update from Hosted Weblate (#470)


## 2026-03-12

### Changes

---

Packages with breaking changes:

 - [`ubuntu_widgets` - `v0.8.0`](#ubuntu_widgets---v080)

Packages with other changes:

 - [`ubuntu_test` - `v0.2.3+2`](#ubuntu_test---v0232)

---

#### `ubuntu_widgets` - `v0.8.0`

 - **BREAKING** **FIX**(ListWidget): fix accessibility focus trap and remove tabFocusNode.
 - **CHORE**: Bump Yaru to 10.x.x

#### `ubuntu_test` - `v0.2.3+2`

 - **CHORE**: Bump Yaru to 10.x.x

## 2025-12-11

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.7.4`](#ubuntu_widgets---v074)

---

#### `ubuntu_widgets` - `v0.7.4`

- **CHORE**: Bump to Yaru 9.0.0

## 2025-06-13

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`platform_linux` - `v0.1.2+1`](#platform_linux---v0121)
 - [`safe_change_notifier` - `v0.4.0+1`](#safe_change_notifier---v0401)
 - [`ubuntu_flavor` - `v0.5.0+1`](#ubuntu_flavor---v0501)
 - [`ubuntu_lints` - `v0.4.1+1`](#ubuntu_lints---v0411)
 - [`ubuntu_localizations` - `v0.5.2+2`](#ubuntu_localizations---v0522)
 - [`ubuntu_logger` - `v0.2.1+1`](#ubuntu_logger---v0211)
 - [`ubuntu_service` - `v0.4.0+1`](#ubuntu_service---v0401)
 - [`ubuntu_test` - `v0.2.3+1`](#ubuntu_test---v0231)
 - [`ubuntu_widgets` - `v0.7.2+1`](#ubuntu_widgets---v0721)
 - [`wizard_router` - `v1.4.1`](#wizard_router---v141)
 - [`xdg_icons` - `v0.1.2`](#xdg_icons---v012)

---

#### `platform_linux` - `v0.1.2+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `safe_change_notifier` - `v0.4.0+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_flavor` - `v0.5.0+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_lints` - `v0.4.1+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_localizations` - `v0.5.2+2`

 - **FIX**(ubuntu_localizations): use fallback if locale is 'POSIX' or 'und' (#476).
 - **FIX**(l10n): translations update from Hosted Weblate (#467).
 - **FIX**(l10n): translations update from Hosted Weblate (#461).
 - **FIX**(l10n): translations update from Hosted Weblate (#459).
 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_logger` - `v0.2.1+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_service` - `v0.4.0+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_test` - `v0.2.3+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `ubuntu_widgets` - `v0.7.2+1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `wizard_router` - `v1.4.1`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).

#### `xdg_icons` - `v0.1.2`

 - **FIX**(l10n): translations update from Hosted Weblate (#451).
 - **FEAT**(xdg_icons): replace flutter_svg dependency with jovial_svg (#475).


## 2024-10-14

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_lints` - `v0.4.1`](#ubuntu_lints---v041)
 - [`ubuntu_localizations` - `v0.5.1`](#ubuntu_localizations---v051)
 - [`ubuntu_widgets` - `v0.7.1`](#ubuntu_widgets---v071)
 - [`ubuntu_test` - `v0.2.2`](#ubuntu_test---v022)

---

#### `ubuntu_lints` - `v0.4.1`

 - **FIX**(deps): update dependency flutter_lints to v5 (#446).

#### `ubuntu_localizations` - `v0.5.1`

 - **FIX**(l10n): translations update from Hosted Weblate (#445).

#### `ubuntu_widgets` - `v0.7.1`

 - **FIX**: MenuButtonBuilder only find render object when mounted (#449).

#### `ubuntu_test` - `v0.2.2`

 - Bump dependencies


## 2024-09-19

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_test` - `v0.2.1`](#ubuntu_test---v021)
 - [`wizard_router` - `v1.4.0`](#wizard_router---v140)

---

#### `ubuntu_test` - `v0.2.1`

#### `wizard_router` - `v1.4.0`

 - **FEAT**: wizard_router add previous (#433).


## 2024-09-18

### Changes

---

Packages with breaking changes:

 - [`ubuntu_test` - `v0.2.0`](#ubuntu_test---v020)
 - [`wizard_router` - `v1.3.0`](#wizard_router---v130)
 - [`safe_change_notifier` - `v0.4.0`](#safe_change_notifier---v040)
 - [`ubuntu_flavor` - `v0.5.0`](#ubuntu_flavor---v050)
 - [`ubuntu_localizations` - `v0.5.0`](#ubuntu_localizations---v050)
 - [`ubuntu_logger` - `v0.2.0`](#ubuntu_logger---v020)
 - [`ubuntu_service` - `v0.4.0`](#ubuntu_service---v040)
 - [`ubuntu_widgets` - `v0.7.0`](#ubuntu_widgets---v070)
 - [`xdg_icons` - `v0.1.0`](#xdg_icons---v010)

Packages with other changes:

 - There are no other changes in this release.

---

#### `ubuntu_test` - `v0.2.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `wizard_router` - `v1.3.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `safe_change_notifier` - `v0.4.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `ubuntu_flavor` - `v0.5.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `ubuntu_localizations` - `v0.5.0`

 - **FIX**(l10n): translated using Weblate (Serbian).
 - **FIX**(l10n): translated using Weblate (French).
 - **FIX**(l10n): translated using Weblate (Hungarian).
 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `ubuntu_logger` - `v0.2.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `ubuntu_service` - `v0.4.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `ubuntu_widgets` - `v0.7.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.

#### `xdg_icons` - `v0.1.0`

 - **BREAKING** **CHORE**: Bump to Flutter 3.24.3.


## 2024-08-29

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_localizations` - `v0.4.1`](#ubuntu_localizations---v041)
 - [`ubuntu_widgets` - `v0.6.1`](#ubuntu_widgets---v061)
 - [`ubuntu_test` - `v0.1.0-beta.11`](#ubuntu_test---v010-beta11)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `ubuntu_test` - `v0.1.0-beta.11`

---

#### `ubuntu_localizations` - `v0.4.1`

 - **FIX**: Bump translations


#### `ubuntu_widgets` - `v0.6.1`

 - **FIX**: Correct name for ClickableText.
 - **FEAT**: Add a widget for clickable text.


## 2024-08-29

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.6.1`](#ubuntu_widgets---v061)

---

#### `ubuntu_widgets` - `v0.6.1`

 - **FIX**: Correct name for ClickableText.
 - **FEAT**: Add a widget for clickable text.


## 2024-06-19

### Changes

---

Packages with breaking changes:

 - [`ubuntu_lints` - `v0.4.0`](#ubuntu_lints---v040)

Packages with other changes:

 - There are no other changes in this release.

---

#### `ubuntu_lints` - `v0.4.0`

 - **BREAKING** **FEAT**: Require trailing commas on overflow.


## 2024-05-27

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_localizations` - `v0.4.0`](#ubuntu_localizations---v040)
 - [`ubuntu_widgets` - `v0.6.0`](#ubuntu_widgets---v060)
 - [`ubuntu_lints` - `v0.3.1`](#ubuntu_lints---v031)
 - [`ubuntu_test` - `v0.1.0-beta.10`](#ubuntu_test---v010-beta10)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `ubuntu_test` - `v0.1.0-beta.10`

---

#### `ubuntu_localizations` - `v0.4.0`

- Bump Flutter to `3.22.1`
-
#### `ubuntu_widgets` - `v0.6.0`

- Bump Flutter to `3.22.1`

#### `ubuntu_lints` - `v0.3.1`

- Bump ubuntu_lints to `4.0.0`

## 2024-04-29

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_localizations` - `v0.3.6`](#ubuntu_localizations---v036)
 - [`ubuntu_widgets` - `v0.5.5`](#ubuntu_widgets---v055)
 - [`ubuntu_test` - `v0.1.0-beta.9`](#ubuntu_test---v010-beta9)

Packages with dependency updates only:

> Packages listed below depend on other packages in this workspace that have had changes. Their versions have been incremented to bump the minimum dependency versions of the packages they depend upon in this project.

 - `ubuntu_test` - `v0.1.0-beta.9`

---

#### `ubuntu_localizations` - `v0.3.6`

 - **FIX**: update unsupported country code.

#### `ubuntu_widgets` - `v0.5.5`

 - Bump "ubuntu_widgets" to `0.5.5`.


## 2024-04-19

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.5.4`](#ubuntu_widgets---v054)

---

#### `ubuntu_widgets` - `v0.5.4`

 - **FIX**: Expose `shrinkWrap` on `ListWidget`.


## 2024-04-17

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.5.3`](#ubuntu_widgets---v053)

---

#### `ubuntu_widgets` - `v0.5.3`

 - **FIX**: Properly pass the `tabFocusNode`.


## 2024-04-17

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.5.2`](#ubuntu_widgets---v052)

---

#### `ubuntu_widgets` - `v0.5.2`

 - **FEAT**: Possibility to tab out of ListWidget.


## 2024-04-12

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_service` - `v0.3.2`](#ubuntu_service---v032)

---

#### `ubuntu_service` - `v0.3.2`


## 2024-04-10

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.5.1`](#ubuntu_widgets---v051)

---

#### `ubuntu_widgets` - `v0.5.1`

 - **FIX**: LogView should allow multiple lines.


## 2024-04-09

### Changes

---

Packages with breaking changes:

 - [`ubuntu_widgets` - `v0.5.0`](#ubuntu_widgets---v050)

Packages with other changes:

 - There are no other changes in this release.

---

#### `ubuntu_widgets` - `v0.5.0`

 - **FIX**: Scrollbar should be in the side of the logview.
 - **BREAKING** **FIX**: Remove support for max lines.


## 2024-03-08

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`xdg_icons` - `v0.0.5`](#xdg_icons---v005)

---

#### `xdg_icons` - `v0.0.5`

 - **FEAT**: providing an optional render when an icon fails to resolve entirely.


## 2024-03-07

### Changes

---

Packages with breaking changes:

 - [`ubuntu_flavor` - `v0.4.0`](#ubuntu_flavor---v040)

Packages with other changes:

 - [`ubuntu_widgets` - `v0.4.0`](#ubuntu_widgets---v040)

---

#### `ubuntu_flavor` - `v0.4.0`

 - **BREAKING** **FEAT**(ubuntu_flavor): use enum instead of immutable class.

#### `ubuntu_widgets` - `v0.4.0`

 - **FIX**: Allow `ValidatedFormField` to have a custom fill color.


## 2024-02-14

### Changes

---

Packages with breaking changes:

 - [`ubuntu_flavor` - `v0.3.0`](#ubuntu_flavor---v030)

Packages with other changes:

 - There are no other changes in this release.

---

#### `ubuntu_flavor` - `v0.3.0`

 - **BREAKING** **FEAT**(ubuntu_flavor): use enum instead of immutable class.


## 2024-02-05

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`wizard_router` - `v1.2.0`](#wizard_router---v120)

---

#### `wizard_router` - `v1.2.0`

 - **FEAT**(wizard_router): add errorRoute and showError().
 - **FEAT**: allow the user to complete the wizard flow.


## 2024-02-01

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.3.3`](#ubuntu_widgets---v033)
 - [`platform_linux` - `v0.1.2`](#platform_linux---v012)
 - [`safe_change_notifier` - `v0.3.2`](#safe_change_notifier---v032)
 - [`ubuntu_flavor` - `v0.2.2`](#ubuntu_flavor---v022)
 - [`ubuntu_localizations` - `v0.3.5`](#ubuntu_localizations---v035)
 - [`ubuntu_logger` - `v0.1.1`](#ubuntu_logger---v011)
 - [`ubuntu_service` - `v0.3.1`](#ubuntu_service---v031)
 - [`ubuntu_test` - `v0.1.0-beta.8`](#ubuntu_test---v010-beta8)
 - [`wizard_router` - `v1.1.0`](#wizard_router---v110)
 - [`xdg_icons` - `v0.0.4`](#xdg_icons---v004)

---

#### `ubuntu_widgets` - `v0.3.3`

 - **FIX**: Remove Flexible from AnimatedExpanded.

#### `platform_linux` - `v0.1.2`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FEAT**: Activate ubuntu_lints.

#### `safe_change_notifier` - `v0.3.2`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FEAT**: Activate ubuntu_lints.

#### `ubuntu_flavor` - `v0.2.2`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FEAT**: Activate ubuntu_lints.

#### `ubuntu_localizations` - `v0.3.5`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FEAT**: Activate ubuntu_lints.

#### `ubuntu_logger` - `v0.1.1`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FIX**: Remove and fix all unnecessary ignores.
 - **FEAT**: Activate ubuntu_lints.

#### `ubuntu_service` - `v0.3.1`

 - **FEAT**: Activate ubuntu_lints.

#### `ubuntu_test` - `v0.1.0-beta.8`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **REFACTOR**(ubuntu_test): finder-based localizations (#218).
 - **FEAT**(ubuntu_test): add markdownBody finder.
 - **FEAT**(ubuntu_test): import IntegrationTester.runApp() from UDI (#251).
 - **FEAT**(ubuntu_test): print original pumpUntil() stack trace on timeout (#249).
 - **FEAT**(ubuntu_test): add test helpers for done/no/yes (#244).
 - **FEAT**(ubuntu_test): import flutter_html & flutter_svg deps from yaru_test (#228).
 - **FEAT**(ubuntu_test): add convenience finders for common stock labels (#220).

#### `wizard_router` - `v1.1.0`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FEAT**: Activate ubuntu_lints.

#### `xdg_icons` - `v0.0.4`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FEAT**: Activate ubuntu_lints.


## 2024-01-04

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.3.2`](#ubuntu_widgets---v032)

---

#### `ubuntu_widgets` - `v0.3.2`

 - **FIX**: returning to original behavior, with a parameter ‘expanded’ to determine the width of the button.


## 2023-12-20

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_widgets` - `v0.3.1`](#ubuntu_widgets---v031)

---

#### `ubuntu_widgets` - `v0.3.1`

 - **REFACTOR**: Apply ubuntu lints to all packages (#340).
 - **FIX**: Remove and fix all unnecessary ignores.
 - **FEAT**: The MenuButtonBuilder should scale depending on his childrens.
 - **FEAT**: Activate ubuntu_lints.


## 2023-12-11

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_lints` - `v0.3.0`](#ubuntu_lints---v030)

---

#### `ubuntu_lints` - `v0.3.0`


## 2023-12-08

### Changes

---

Packages with breaking changes:

 - There are no breaking changes in this release.

Packages with other changes:

 - [`ubuntu_lints` - `v0.2.0`](#ubuntu_lints---v020)

---

#### `ubuntu_lints` - `v0.2.0`

 - **FIX**: Remove and fix all unnecessary ignores.
 - **FEAT**: Activate ubuntu_lints.
 - **FEAT**: Introduce the `ubuntu_lints` package (#336).
 - **DOCS**: Update to correct name of ubuntu_lints in readme (#337).
