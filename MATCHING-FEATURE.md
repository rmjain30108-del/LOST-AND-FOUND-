# CampusFound — Characteristic Matching

## Reporting requirements

Both sides of a report (the person reporting a lost item and the person reporting a found item) must provide at least 5 and no more than 7 characteristics. The same seven fields are used for both forms:

1. Colour
2. Brand
3. Model / product type
4. Material
5. Size / dimensions
6. Distinctive visible feature
7. Included accessory / contents

The fields are optional individually, but at least five must be completed before the form can be submitted.

## Matching rule

The application compares open Lost and Found reports in the same category. Values are matched field-by-field after lowercasing, removing punctuation and spaces, and normalising common Unicode accents. A possible match is raised when at least four of the seven fields match exactly after normalisation.

This is a deterministic rule-based comparison, not an AI model. It is designed to be explainable and predictable. It may miss equivalent descriptions written with different words (for example, `navy` and `dark blue`), so users should use consistent wording.

## Notification contents

The in-app notification identifies the lost report, the found listing, the finder name, the found location and the number of matching characteristics. It does not show the characteristic values. Optional browser desktop alerts can be enabled from the notification panel.

## Important hosting limitation

This version is hosted as a static GitHub Pages site and stores data in the current browser's localStorage. Reports and notifications are not shared across devices. Notifications are visible only in the browser where both reports exist; browser desktop alerts require the site to be open and notification permission. Real notifications to a different student's device require a shared backend, student identity and a server-side notification mechanism.
