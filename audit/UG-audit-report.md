# .NET MAUI Toolkit UG: documentation audit report

Scope: all Markdown pages under `maui-toolkit/` (395 files, 393 changed).
Change-by-change log: [audit/UG-change-log.csv](UG-change-log.csv) (1,559 rows: page, line, category, original, correction).

## 1. Summary of applied changes

| Category | Lines changed | Notes |
|---|---|---|
| SF naming in prose | 627 + 6 partial | "SfAccordion supports..." became "accordion supports...". Control names in running text, parenthetical names and link text. |
| Heading sentence case | 847 (813 capitalization only, 34 also SF naming) | Title Case reduced to sentence case, for example "Getting Started with .NET MAUI Expander" became "Getting started with .NET MAUI Expander". Headings such as "## SfCartesian Chart" became "## Cartesian chart". |
| Alt text naming | 77 | Only the naming in alt text was corrected, for example "Maui" became "MAUI" and "SfCardLayout" became "card layout". Image paths were not changed. |
| Duplicate wording | 1 | "setting setting" removed. |
| Other terminology | 1 | "Maui" corrected to "MAUI" in an installation sentence. |

Total: 1,559 changed lines in 393 files.

## 2. Naming and terminology decisions

- **Control names in prose** follow the approach in the review example. The `Sf` prefix is removed and the control becomes its common noun: "accordion", "date picker", "tab view", "Cartesian chart", "circular chart", "chip group", and so on. "DataGrid" keeps its proper casing because it is a single product term.
- **Parenthetical names** such as "Bottom Sheet (SfBottomSheet) control" became "Bottom Sheet control".
- **Overview intros** with a link such as "([SfDatePicker](...))" became "([DatePicker](...))". The link target is unchanged.
- **Product names** remain "Syncfusion", "MAUI" and "NuGet".

Decision for review: the terminology list in the brief uses capitalized forms ("Accordion", "Chart", "Calendar"). Those forms apply only at the start of headings. Mid-sentence and mid-heading control nouns use lowercase. If the team prefers capitalized control names in prose, this is a single rule to change.

## 3. Items checked that needed no change

- **Source platform, target users and use-case sections.** No heading named "Source platform", "Target users" or "Scenarios" exists in the UG. The closest sections are "Business use cases" on overview pages. Their wording is already concise and was not changed.
- **Key capabilities.** No heading named "Key capabilities" exists. Overview pages use "Key features" (about 30 pages). The heading was not renamed because that would change wording rather than formatting. Confirm whether "Key features" is the approved name.
- **List punctuation.** All "Key features" and "Business use cases" items are full sentences ending with a period. The punctuation is consistent, so it was left as is.

## 4. Items intentionally not changed (technical content)

- Code in fenced blocks and `{% highlight %}` blocks, including C#, XAML and XML.
- Inline code (for example `SfPopup.Show`, `SfCardView`) and API member references.
- Link targets and URLs, including the `help.syncfusion.com` class references.
- Front matter (`title`, `description`, `control`), which is 463 lines. See section 5.
- HTML tables with class names and resource keys (`Migration.md`, `Themes/Keys.md`).
- Image paths and image file names.

## 5. Technical validation required (not modified)

These items need a manual decision or a separate technical fix.

1. **Front matter contains SF names.** 463 lines across the UG, mainly `description:` and `control:`. Examples: `control: SfAccrodion` in `Accordion/overview.md`, `control: Sfbutton` in `Button/Customization.md` and `Button/how-to/Add-the-custom-view-for-button.md`. The `description:` values also contain "Syncfusion® .NET MAUI ... (SfX)". Proposed fix: remove the "Sf" prefix in `description` only after approval, and correct the `control:` typos.
2. **Typo in `control:` value.** `Accordion/overview.md` line 6 says `SfAccrodion`. Proposed fix: `SfAccordion`.
3. **Typo in `control:` value.** `Button/Customization.md` and `Button/how-to/Add-the-custom-view-for-button.md` say `Sfbutton`. Proposed fix: `SfButton`.
4. **XAML element typo.** `Bottom-Sheet/BottomSheet-Customization.md` lines 80–84 use `bottomSheet:SfBottonSheet`. Proposed fix: `SfBottomSheet`. This would not compile as written.
5. **XAML element typo.** `Popup/styles.md` lines 325 and 353 use `sfPopup:Sfpopup.PopupStyle`. Proposed fix: `sfPopup:SfPopup.PopupStyle`.
6. **Table text typo.** `Themes/Keys.md` line 1129 says "Sfpopup Footer". Proposed fix: "popup footer" (or "SfPopup footer").
7. **Localization sample uses the wrong resource class.** `DatePicker/localization.md` line 41, `DateTimePicker/localization.md` line 45 and `TimePicker/localization.md` line 42 use `SfPickerResources`. The comment in `DatePicker/localization.md` line 38 says `SfDatePickeresources`. Proposed fix: confirm the resource class for each control, then correct the sample and comments.
8. **Undefined variable in code.** `Chips/Chips-Types.md` lines 148 and 305 use `sfChipGroup.ChipType`, but the sample declares `chipGroup`. Proposed fix: use `chipGroup`.
9. **Empty link targets.** 42 links of the form `[text]()` in 12 Markdown files: `Button/Customization.md` (1), `Calendar/events.md` (2), `Cards/Events.md` (2), `Cartesian-Charts/Annotation.md` (1), `Cartesian-Charts/Axis/AxisRangeStyles.md` (7), `DatePicker/formatting.md` (15), `DateTimePicker/customizations.md` (1), `NavigationDrawer/Multi-Drawer.md` (1), `NumericEntry/Basic-Features.md` (2), `NumericEntry/Formatting.md` (1), `Polar-Charts/Axis/AxisRangeStyles.md` (7), `SunburstChart/Appearance.md` (2). Proposed fix: add the correct API reference URL for each link.
10. **Windows-style image paths.** `Accordion/appearance.md` lines 221, 424 and 628 use `Images\appearance\...`. Proposed fix: use forward slashes.
11. **Possible wrong assembly.** `Migration.md` maps Accordion to `assembly=Syncfusion.Maui.Expander` in the old namespace column. Confirm the assembly name before editing.
12. **Migration table holds class names.** `Migration.md` is an HTML table whose class names and namespace values are technical content. It was not modified. Its description cells contain prose with "SfX" names. Confirm whether these should also become control nouns.
13. **Theme description.** `Themes/HowTo.md` front matter says "Syncfusion® Maui controls". Front matter is protected, so it was not changed. Proposed fix: "MAUI".
14. **Inline code and API member references remain.** Examples: `SfPopup.Show`, `SfPopup.IgnoreActionBar`, `SfPullToRefresh.RefreshCommand`, `SfEffects.Ripple`, `SfChipsType`. These are API names and were kept.

## 6. Final consistency review

| Check | Result |
|---|---|
| Code blocks (fenced and `{% highlight %}`) unchanged | Passed on all 393 changed files |
| Front matter unchanged | Passed (one accidental change was reverted in `Bottom-Sheet/Overview.md`) |
| Link targets unchanged | Passed on all changed files |
| Inline code unchanged | Verified by diff review (only prose changed) |
| Article agreement after replacement ("a/an") | Checked, no mismatches introduced |
| Repeated words introduced by the change | Fixed: "date picker picker", "time picker picker", "date-time picker picker" |
| Heading sentence case | 847 of 2,596 headings changed. Proper nouns, product names, acronyms and identifiers are kept |
| Remaining "Sf" in prose | None outside code, inline code, URLs, front matter, HTML tables and API member references |

Status: ready for publication, subject to the section 5 items. Items 1 to 9 need a decision or a fix in a separate task.
