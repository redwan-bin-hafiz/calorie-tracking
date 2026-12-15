# Bangladeshi Calorie Tracker

A lightweight Flutter calorie and activity tracker featuring a built-in Bangladeshi food catalog, Bengali and English labels, meal logging, and nutrition summaries.

## Highlights

- Browse Bangladeshi foods with serving sizes and nutrition data.
- Log foods by meal and serving amount.
- Review daily calories and nutrients, including protein, carbohydrates, fat, fiber, sugar, and sodium.
- Track activities and use the app in English or Bangla.
- Build a release APK locally or with the included GitHub Actions workflow.

## Build

Requires Flutter 3 and Dart 3. From this folder, run:

```sh
flutter pub get
flutter run
```

For a release APK:

```sh
flutter build apk --release
```

The included [GitHub Actions workflow](.github/workflows/build-apk.yml) also builds an APK when manually triggered or when changes are pushed to the default branch.

## Notes

Nutrition values are estimates for tracking and informational use; they are not medical advice. Verify values against reliable sources for dietary or clinical decisions.

## License

No license file was included with the supplied project. Add a license you have chosen before inviting reuse or accepting contributions.
