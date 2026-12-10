# Static & Dynamic Radial O-Ring Calculator

**ZeroFlagLabs | Windows desktop application | v2.1.15**


## v2.1.15 dialogue colour maintenance

Application-owned dialogues now use the approved pale blue-grey background, white content panels and matching blue tab palette. Existing geometry, controls, calculation methods and reference data are unchanged.

## v2.1.14 dialogue consistency maintenance

Standardised dialogue formatting and content, modern scrollbars, consistent update checkboxes and About/Updates information. Inspector dropdowns use native Windows 11 appearance, release focus on selection or dismissal and retain the reading position for precision/condition changes; different results restart at the top. Inspector title no longer repeats the calculation method. Calculation methods and data are unchanged.

## v2.1.13 standardise main title and field label colours

Main title and ordinary input/field labels now match the standard ZeroFlagLabs palette. Engineering equations, precision, inputs and results are unchanged.

## v2.1.12 status bar centring

Vertically centred status text with a stable baseline; standard font, colours, height and message behaviour retained. Calculation engine unchanged.

## v2.1.11 status bar maintenance

Standardised the full-width status bar: Segoe UI 9 pt regular, dark blue text, neutral grey background and disabled resize grip. Calculation engine unchanged.

## v2.1.10 interface maintenance

Reset restores all startup selections and dimensions. Standardised main and dialogue action buttons. Calculations unchanged.

## v2.1.9 stationary inline units

Inline units remain stationary when focus or the caret changes and the numeric value fits the field. Long values retain native horizontal scrolling. Calculations and input precision are unchanged.

## v2.1.8 dialogue positioning

Settings, Inspect Results, Calculation Method and Size Reference are centred on the main window with screen-edge protection. Calculations and layout unchanged.

## v2.1.7 input maintenance

Units are now separate, non-interactive labels inside the input controls, rather than part of editable text. Clicking on or beyond a unit positions the caret immediately after the number, including the first click on an untouched angle or Limits field. The calculation engine, numeric precision and tolerance conversion are unchanged.

A portable calculator for dimensional screening of **static and reciprocating dynamic radial O-ring seals**. It supports male/piston and female/cylinder glands, rectangular and symmetrical double-dovetail profiles, diameter/depth entry modes, and optional groove radii/angles.

## Windows download

Download [Radial-ORing-Calculator-v2.1.14-Windows-Portable.zip](https://github.com/ZeroFlagLabs/radial-oring-calculator/releases/tag/v2.1.14). Extract its single executable and run `Static & Dynamic Radial O-Ring Calculator v2.1.13.exe`. No installer, Python environment or `_internal` folder is required.

The EXE is unsigned: SmartScreen or workplace policies may warn or block it. Only run software you trust, and do not disable Windows security protections.

## v2.1.4 tolerance conversion maintenance

- Improved tolerance mode conversion for partially entered positive-only dimensional limits, allowing users to return to symmetrical tolerance mode without losing the populated dimension.
- Zero endpoints for radii and angles retain their literal meaning. Engineering calculations and validation are unchanged.

## v2.1.3 keyboard navigation maintenance

- Tab and Shift+Tab now follow the same dimension sequence with any combination of symmetrical and Min/Max tolerance inputs. Hidden fields and locked AS568 catalogue dimensions are skipped.
- The v2.1.2 update checker, calculations and report layout are unchanged.

## v2.1.2 GitHub update-check repair

- The Updates tab checks the **public GitHub Latest Release redirect** instead of the REST API, avoiding GitHub's unauthenticated API rate-limit failures.
- The Windows single-file build now **bundles Qt's Schannel TLS backend** to support HTTPS checks without requiring separately installed OpenSSL libraries.
- HTTP failures and connectivity errors have separate explanations; a GitHub rate limit is no longer misreported as an internet outage.
- No engineering calculations, reports or input layouts were changed.

## v2.1.1 presentation maintenance

- **Tolerance status bar:** symmetrical +/- entry now has an explanation, matching the existing Min/Max limits explanation. With mixed input modes, the status bar explains the active limits.
- **PNG and clipboard:** Minimum, Nominal and Maximum headings and values in the dimensional screening block have moved 50 pixels left, without changing the 101-pixel column-centre spacing, the report canvas or the rest of the layout.
- The engineering equations, tolerance endpoints, screening criteria, AS568 catalogue, and input geometry have not changed.

## v2.1.0 feature: symmetrical tolerances or absolute limits

Each physical dimension now has its own **+/- / Limits** toggle, so groove
diameter, width, radii, O-ring size and other fields can be entered in the
representation used by your drawing or specification. Fields can be mixed
freely: one row may use nominal +/- tolerance while another uses two
absolute limits. Both calculation methods use the same actual dimensional
endpoints.

- In **+/- mode**, enter a nominal dimension and its symmetrical tolerance.
- In **Limits mode**, enter the minimum and maximum permitted dimensions.
  The nominal calculation uses the midpoint of those limits.
- Switching modes converts the **currently displayed values**, in either
  direction. Example: 1.000 +/- 0.003 in becomes
  MIN 0.997 in / MAX 1.003 in, and vice versa.
- Zero tolerance gives equal limits. Incompatible or reversed limits prevent
  conversion rather than silently accepting invalid values.
- Original six-decimal precision is retained; if a six-decimal limit pair
  requires a seventh decimal in its midpoint and tolerance, the input fields
  display the necessary digit to preserve the physical endpoints.
- AS568 catalogue O-ring ID and cross-section inputs remain read-only, but
  each may be displayed as either +/- or Limits.

**Inspect Results** continues to show controlling tolerance cases, and the
compact **Copy Snapshot / Save PNG** reports retain the established
symmetrical *midpoint +/- half-range* presentation.

## v2.0.1 maintenance improvements

- The Status heading and PASS/REVIEW indicators are centred above the Save PNG button.
- Nominal begins at the left edge of the Dimension Guide frame; numeric-column spacing and result values remain consistent.
- Suggested Save PNG filenames now begin with **Detailed** or **Simplified**, matching the method used, followed by the existing configuration details.
- No engineering equations, tolerance rules or screening limits were changed.

## Detailed and Simplified calculation methods (new in v2.0.0)

Select **Calculation method** directly in Application setup, and change it on the fly without re-entering dimensions.

- **Detailed (default):** Manufacturer-informed installed-condition calculations. For positive ID stretch in male/piston glands, radial squeeze uses an empirical installed compression cross-section. Material area for gland fill uses a **separate constant-volume section correction**.
- **Simplified:** Uses the **free-state O-ring cross-section** for radial squeeze and the free-state circular material area for gland fill, **without stretch-related section or material-area reductions**.

Both methods use **identical groove geometry, dimensional tolerance evaluation, installation-fit calculations and screening limits**. Female-cylinder results are identical in both methods. The adjacent information icon explains the alternatives.

**Inspect Results** displays the chosen method's equations and controlling tolerance cases. **Copy Snapshot** and **Save PNG** record which method was used. Selecting Simplified does not change the acceptance limits or certify a seal application.

## Features

- Static and reciprocating-dynamic radial seals, male and female glands.
- Rectangular and double-dovetail groove profiles, optional wall angles and opening/base radii.
- AS568 reference catalogue or manually entered O-ring ID and cross-section.
- Independent symmetrical or absolute Min/Max tolerance entry on every dimension, with live two-way conversion.
- Minimum, nominal and maximum radial squeeze, ID stretch/OD interference and gland fill.
- **Inspect Results** with method-specific workings, substitutions and tolerance witnesses.
- Eight approved Dimension Guides, compact PNG/clipboard reports and PASS/REVIEW/INVALID screening.
- Readable text and dropdowns with Windows dark mode, consistent UI spacing and convenient keyboard progression through input dimensions.

## Shared dimensional screening limits

| Measure | PASS criterion |
|---|---|
| Minimum radial squeeze | >= 0.007 in |
| Maximum squeeze, static | <= 30% |
| Maximum squeeze, reciprocating dynamic | <= 16% |
| Male/piston installed ID stretch | 0-5% |
| Female/cylinder installed OD interference | 0-2% |
| Gland fill | 60-85% |

Limits are inclusive. **PASS** indicates the selected dimensional criteria are satisfied, **REVIEW** requires engineering assessment rather than automatic rejection, and **INVALID** indicates unevaluable dimensions/geometry. This is not pressure, material, extrusion or seal-life qualification. See [Engineering scope](docs/ENGINEERING_SCOPE.md).

## Run from source on Windows

~~~powershell
py -3.13 -m venv venv
& '.\venv\Scripts\python.exe' -m pip install -r requirements.txt
& '.\venv\Scripts\python.exe' -m src.main
~~~

Run the tests:

~~~powershell
& '.\venv\Scripts\python.exe' -m unittest discover -s tests -q
~~~

## Rebuild the single portable EXE

~~~powershell
& '.\venv\Scripts\python.exe' -m pip install -r requirements-build.txt
& '.\venv\Scripts\python.exe' .\tools\Build-OneFile-Portable.py --project (Get-Location).Path
~~~

The v2 package retains the v1.0.1 one-file builder: it embeds all eight guides, UI forms, icons and AS568 data, removes two unnecessary Qt Virtual Keyboard binaries, explicitly bundles Qt's native Windows TLS backend, checks the EXE inventory, and creates an EXE-only ZIP plus SHA-256 checksum.

See [Windows packaging](docs/WINDOWS_PACKAGING.md), [Qt rebuild and LGPL obligations](docs/ONEFILE_REBUILD_AND_LGPL.md), and [development instructions](docs/DEVELOPMENT.md).

## Documentation

- [v2.1.7 maintenance release notes](docs/RELEASE_NOTES_v2.1.7.md)
- [v2.1.6 maintenance release notes](docs/RELEASE_NOTES_v2.1.6.md)
- [v2.1.5 maintenance release notes](docs/RELEASE_NOTES_v2.1.5.md)
- [v2.1.4 maintenance release notes](docs/RELEASE_NOTES_v2.1.4.md)
- [v2.1.3 maintenance release notes](docs/RELEASE_NOTES_v2.1.3.md)
- [v2.1.2 maintenance release notes](docs/RELEASE_NOTES_v2.1.2.md)
- [v2.1.1 maintenance release notes](docs/RELEASE_NOTES_v2.1.1.md)
- [v2.1.0 release notes](docs/RELEASE_NOTES_v2.1.0.md)
- [v2.0.1 maintenance release notes](docs/RELEASE_NOTES_v2.0.1.md)
- [v2.0.0 feature release notes](docs/RELEASE_NOTES_v2.0.0.md)
- [Engineering methods, scope and limitations](docs/ENGINEERING_SCOPE.md)
- [Windows build and packaging](docs/WINDOWS_PACKAGING.md)
- [Third-party notices](docs/THIRD_PARTY_NOTICES.md), [release checklist](docs/THIRD_PARTY_RELEASE_CHECKLIST.md) and [licence texts](licenses/)

## Licensing and privacy

Original project code and project-created artwork are provided under [MIT](LICENSE), except independently licensed components. Qt/PySide6, Python and bundled dependencies retain their own licences and attribution/source obligations. The AS568 data is reference information and does not grant reproduction rights for manufacturer publications or underlying standards. No proprietary engineering publications, private drawings or local verification material are distributed.
