# .NET MAUI Toolkit UG: documentation audit report

Scope: all Markdown pages under `maui-toolkit/` (368 files changed against the base commit).
Change-by-change log: [audit/UG-change-log.csv](UG-change-log.csv) (2,161 rows: page, line, category, original, correction).

## 1. Summary of applied changes

| Category | Lines changed | Notes |
|---|---|---|
| SF naming in prose | 748 | "The SfAccordion supports..." became "The Accordion supports...". Control names in running text, parenthetical names and link text. |
| Headings | 724 | Sentence case for the words, control names capitalized ("Getting started with .NET MAUI Expander", "Step 5: Add an Accordion component"). |
| Control name capitalization | 491 | Lowercase control nouns from the first pass ("accordion", "date picker") capitalized to "Accordion", "Date Picker". |
| Alt text | 197 | Control names and "Maui" to "MAUI" in alt text. Image paths unchanged. |
| Duplicate wording | 1 | Pre-existing "setting setting" removed. |

Total: 2,161 changed lines in 368 files.

## 2. Naming rules applied

- **Control names are always capitalized**, for example "Accordion", "Popup", "Tab View", "Date Picker", "Date-Time Picker", "Cartesian Chart", "Chip Group", "Pull-to-Refresh", "OTP Input".
- **The `Sf` prefix is removed** from every control name in prose, headings and alt text.
- **Product terms** keep their proper form: "DataGrid", "MAUI", "NuGet", "Syncfusion".
- **Parenthetical API names** such as "Bottom Sheet (SfBottomSheet) control" became "Bottom Sheet control".
- **Overview intros** with a link such as "([SfDatePicker](...))" became "([Date Picker](...))". The link target is unchanged.

## 3. What was deliberately not changed

These contain `Sf` but are technical identifiers, not prose. Changing them would break code or resource lookups. Each category was checked by script.

| Location | Count | Reason |
|---|---|---|
| Front matter (`title`, `description`, `control`) | 463 lines | Front matter values are protected. Needs your approval to change. |
| Link URLs (`help.syncfusion.com/.../SfAccordion.html`) | 905 | Link targets are protected. |
| Inline code with a member (`` `SfPopup.Show` ``) | 170 | Member references are real API names; kept. |
| HTML/XAML tags and `<code>` tags | 78 | Markup and API names. |
| API member references in prose (`SfPopup.Show`, `SfPullToRefresh.RefreshCommand`) | 20 | Fully qualified API member names. |
| Theme resource keys (`SfChipNormalBackground`, `SfChartTheme`) | about 230 | Resource keys used by the theme dictionaries in code. |
| Code blocks (C#, XAML) | all | Code samples are protected. |

Decision for review: the member references and inline code still carry `Sf` because they are real API names. If you want them changed too, that would be a rename in the API documentation and needs an engineering decision, not a docs edit.

## 4. Technical validation required (not modified)

1. **Typos in code, which would fail to compile or resolve:**
   - `Bottom-Sheet/BottomSheet-Customization.md` lines 80-84: `SfBottonSheet` (should be `SfBottomSheet`).
   - `Popup/styles.md` lines 325 and 353: `sfPopup:Sfpopup.PopupStyle` (should be `SfPopup`).
2. **Typos in front matter** (protected, needs approval):
   - `Accordion/overview.md` line 6: `control: SfAccrodion`.
   - `Button/Customization.md` line 6 and `Button/how-to/Add-the-custom-view-for-button.md` line 6: `control: Sfbutton`.
3. **Wrong resource class in localization samples:**
   - `DatePicker/localization.md` line 41, `DateTimePicker/localization.md` line 45, and `TimePicker/localization.md` line 42 call `SfPickerResources.ResourceManager`. The comment at `DatePicker/localization.md` line 38 says `SfDatePickeresources` (typo).
4. **Undeclared variable in sample:** `Chips/Chips-Types.md` lines 148 and 305 use `sfChipGroup.ChipType`, but the sample declares `chipGroup`.
5. **Empty link targets:** 42 links of the form `[text]()` in 12 files: `Button/Customization.md` (1), `Calendar/events.md` (2), `Cards/Events.md` (2), `Cartesian-Charts/Annotation.md` (1), `Cartesian-Charts/Axis/AxisRangeStyles.md` (7), `DatePicker/formatting.md` (15), `DateTimePicker/customizations.md` (1), `NavigationDrawer/Multi-Drawer.md` (1), `NumericEntry/Basic-Features.md` (2), `NumericEntry/Formatting.md` (1), `Polar-Charts/Axis/AxisRangeStyles.md` (7), `SunburstChart/Appearance.md` (2). Proposed fix: add the correct API reference URL.
6. **Backslash image paths:** `Accordion/appearance.md` lines 221, 424 and 628 use `Images\appearance\...`. Proposed fix: use forward slashes.
7. **Possible wrong assembly in migration table:** `Migration.md` line 26: the Accordion namespace points at `assembly=Syncfusion.Maui.Expander`. Verify against the package.
8. **Front matter prose:** `Themes/HowTo.md` line 4 description reads "Syncfusion® Maui controls" (protected, needs approval).

## 5. Sections checked against the brief

- **Key capabilities:** no heading with that name exists. The pages use "Key features" (about 30 pages). Not renamed, because that changes wording.
- **Source platform, Target users, Use cases:** no such headings exist. "Business use cases" appears on overview pages and was checked: its list items are full sentences, all ending with a period, so punctuation is consistent. Not changed.
- **Key features lists:** all items use the same "**Label** description." form. Not changed.

## 6. Final consistency check

| Check | Result |
|---|---|
| Fenced and `{% highlight %}` code blocks identical to base | Pass (368 files) |
| Front matter identical to base | Pass (368 files) |
| Link targets identical to base (per line) | Pass |
| Inline code: only exact control-name spans changed (`` `SfCalendar` `` to `Calendar`), all other spans identical | Pass |
| Headings containing `Sf` | 0 |
| Alt text containing `Sf` | 0 |
| Lowercase control names left in prose or headings | 0 |
| Prose `Sf` names left outside protected categories | 0 |
| Duplicate-word check on changed lines | Pass |

Documentation is ready for publication after the technical items in section 4 are reviewed.

## 5. Follow-up pass: control names in inline code

Exact control names in prose inline code and `<code>` tags were replaced: `` `SfCalendar` `` became `Calendar`, `` `SfPopup` `` became `Popup`. 55 lines in 47 files changed. Member references (for example `` `SfPopup.Show` ``), code blocks, resource keys, front matter and URLs were not changed.
