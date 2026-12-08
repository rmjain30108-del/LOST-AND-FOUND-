# Manual testing checklist

- [ ] Open `index.html`; confirm the dashboard appears directly without a login screen.
- [ ] Confirm there are no Firebase setup prompts or authentication controls.
- [ ] Open Report a lost item and submit all required fields.
- [ ] Confirm the new report appears under My reports and Browse items.
- [ ] Refresh the page and confirm the report remains.
- [ ] Search by part of the item name and filter by type/category.
- [ ] Open an item and submit a claim request.
- [ ] For a report created in this browser, review claim requests and approve/decline one.
- [ ] Mark a report as returned and confirm it moves out of open listings.
- [ ] Check layout at desktop and mobile widths.
- [ ] Confirm that local storage is browser-specific and no cross-device sync is implied.


## Characteristic matching tests

- [ ] Open a Lost report and confirm it offers exactly 7 characteristic fields.
- [ ] Try to submit with only 4 characteristics; confirm the report is rejected and asks for at least 5.
- [ ] Submit a Lost report with 5–7 characteristics and a category.
- [ ] Submit a Found report in the same category with at least 4 matching characteristic values; confirm the bell badge appears.
- [ ] Open Notifications; confirm it shows the lost report, found item, finder name, found location and matched count.
- [ ] Test matching values with different capitalisation, spaces and punctuation; they should still match.
- [ ] Submit another Found report with only 3 matching characteristics; confirm no new match notification is created.
- [ ] Submit a report in a different category with 4 matching characteristic values; confirm it does not match.
- [ ] Optionally enable desktop alerts and test on HTTPS or localhost with browser notification permission granted.
- [ ] Confirm that only the number of matched characteristics is shown in the notification, not the private characteristic values.
- [ ] Confirm the notification limitation: local browser only, not sent to other devices.
