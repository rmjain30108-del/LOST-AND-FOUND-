# Security and privacy notes

- This version has no login, user accounts or cloud database.
- Reports and claim details are stored in the current browser's localStorage. Other visitors on other devices cannot see them.
- Local browser storage is not a secure private database. Do not enter passwords, phone numbers, student ID numbers, serial numbers or unique ownership clues.
- Anyone with access to the same browser profile may be able to view or modify locally stored data.
- Clearing browser site data may permanently remove saved reports.
- A real campus deployment with shared records would need server-side storage, authentication, access controls, moderation and a privacy review.


## Characteristic matching privacy

- The 7 characteristic values are stored in this browser's localStorage with the report. They are not printed on the public listing cards or in match notifications.
- Match notifications display the item names, finder name, found location and number of matching fields, not the values themselves.
- LocalStorage is not a secure private database. Anyone with access to this browser profile or developer tools may inspect the saved data. Do not enter serial numbers, passwords, student ID numbers, phone numbers or unique ownership secrets.
- Matching requires the same category and at least 4 exact field-value matches after case, punctuation and spacing normalisation. This is a possible-match hint, not proof of ownership. Verify an item before handing it over.
- The current build cannot deliver notifications to another student's browser. A real campus-wide service requires individual identity and a shared backend with access controls.
