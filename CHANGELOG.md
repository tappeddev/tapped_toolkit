## 3.0.0

- **Breaking:** Migrate from `package:flutter/material.dart` to the standalone `material_ui` package. `BaseTextField.decoration` now expects the `InputDecoration` of `material_ui`, and the widgets read `Theme` and `Material` ancestors from `material_ui`.
- Require Flutter 3.47.0 or newer.
- Replace the deprecated `SizeTransition.axisAlignment` in `CustomDropDown` (no visual change).

## 2.1.1

- Remove the `non_uniform_border` dependency in favor of Flutter's built-in `Border` (no visual change in `CustomDropDown`).
- Set the package version in `pubspec.yaml` to match the release tags.

## 2.1.0

- Add `InterceptPlatformView`, `KeyboardDismissOnTap` and `MeasureSize`.

## 2.0.0

- **Breaking:** `BaseTextField.onChanged` no longer passes a `TextFieldSource`; `TextFieldSource` was removed.
- Fix `setState() or markNeedsBuild() called during build` when `BaseTextField.text` is updated from outside.

## 1.0.0

- Initial release with `AfterFirstBuildMixin`, `onNextFrame`, `CustomDropDown` and `BaseTextField`.
- Add MIT license.
