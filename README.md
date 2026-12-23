# donBren

A Chrome/Edge extension (Manifest V3) that inspects the web form in front of you, works out what each field is for, and fills it with realistic, internally consistent, fictional test data. It also generates bulk datasets and runs valid, invalid, empty and boundary-value scenarios. It runs entirely offline: no backend, no external API, no analytics.

donBren never submits a form and never clicks Save, Delete or Submit. The only things it clicks are checkboxes and radio buttons.

## Install

1. Unzip `donBren.zip`. You should see `manifest.json` directly inside the extracted folder.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the folder that contains `manifest.json`.
5. Pin donBren, open a page with a form, and click the icon.

Local `file://` pages: open the extension's details page and enable **Allow access to file URLs**.

## Using it

- **Form Inspector**: scans the tab. Each row shows the label, detected type, confidence and source, and an editable sample value. Change a wrong classification with the type dropdown. Hover a row to outline the field on the page. Choose a profile, regenerate data, select fields, then **Fill selected fields**.
- **Test Records**: generate 10, 50 or 100 records for a profile, preview them, export CSV, or click **Use in form** to fill the current form from one record.
- **Test Scenarios**: pick Valid, Invalid, Empty or Boundary, preview the values per field, then apply. Boundary can target the lower or upper limit, read from `min`, `max`, `minlength`, `maxlength`.
- **Settings**: default profile, data region (Philippines or US-style), scan scope (open dialog first, or entire page), automatic rescan.

When a dialog is open, the default scope shows only that dialog's fields. Switch to **Entire page** in Settings to see everything.

## How it works

| Piece | Where | Notes |
|---|---|---|
| Scanner | `content/scanner.js` | Visible, enabled, writable controls; modals; open shadow roots; same-origin iframes. Stable ids via `WeakMap`; live elements held by `WeakRef`. |
| Classifier | `content/field-classifier.js` | Label, aria, name, id, placeholder, autocomplete, nearby text, table header, fieldset legend, option text and input type, combined into a confidence score. |
| Filler | `content/field-filler.js` | Native value setter plus bubbling `input`/`change`/focus events (React, Vue, Angular). Checks the field still exists and matches its scan fingerprint, then verifies the value stuck. |
| Observer | `content/mutation-observer.js` | Debounced `MutationObserver` for new fields, dialogs, frames. |
| Generator | `data/` | One seeded entity generator shared by every view. Profiles: Employee, Customer, Applicant, Generic Person, Business. |
| Scenarios | `data/scenarios.js` | Turns fields plus an entity into values per scenario. |

The content script is injected on demand with `activeTab` + `scripting`, so the only permissions are `activeTab`, `scripting` and `storage` (settings and the last dataset). A ping prevents double injection.

### Add a data profile

Create a module that exports `{ id, label, description, ageRange, extend(base, rng, ctx, opts), columns, previewColumns }` and call `registerProfile()` from `data/generator.js`. `base` already holds a coherent person; return it extended.

### Add a field type

Add a rule in `content/field-classifier.js`, add the key to `data/field-keys.js`, and make sure generated entities have that property. `npm test` checks the two lists agree.

## Limitations

- Closed shadow roots and cross-origin iframes can't be inspected.
- Custom dropdowns and date pickers built from `div` elements (not a real `<select>` or `<input>`) aren't detected.
- Browsers sanitize `date`, `number` and similar inputs, so malformed text can't be placed in them. Invalid/boundary scenarios use out-of-range values there and say so in the notes; if the browser still refuses a value, the row is marked rejected.
- Masked or heavily customized inputs may reformat or revert a value. donBren reports "reverted" when it detects that.
- Fonts: the UI asks for Manrope and DM Sans and falls back to system fonts. To bundle them, add `.woff2` files and `@font-face` rules to `popup/popup.css` (kept offline on purpose).
- Framework compatibility is exercised with simulated tests (below) and the manual page, not an exhaustive matrix of real apps. Please test against your own apps.

## Testing

Automated (simulated DOM, no browser needed):

```
cd tests
npm install
npm test            # content scripts, classifier, filler, generator, scenarios, CSV
node popup-smoke.mjs   # popup renders and sends the right messages (needs esbuild, installed by npm i esbuild)
```

Manual: open `tests/manual/test-page.html` in the browser and try each section. It includes a plain form, a React-style controlled input that only updates on real input events, a dynamically shown dialog, a shadow DOM field, and a same-origin iframe. Then try it on your own React, Next.js, Vue and Angular forms, checking that the app's own state or validation reacts to the filled values.

## Privacy

All scanning and generation happen locally. All names, emails (`example.com`), phone numbers and IDs are fictional. Nothing leaves the browser.
