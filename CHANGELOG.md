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
