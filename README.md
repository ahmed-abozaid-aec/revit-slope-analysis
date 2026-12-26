# Slope Analysis

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API 2018–2027](https://img.shields.io/badge/Revit%20API-2018%E2%80%932027-186BFF?style=flat-square)
![Extensible Storage](https://img.shields.io/badge/Data-Extensible%20Storage-5C2D91?style=flat-square)

Checks the slope of selected floors against a range in percent and paints each top face green (inside the range) or red (outside it). Reset puts the faces back the way they were.

*Individual project. KAITECH Revit API course assignment. Built for Revit 2018–2027, tested in 2024–2027.*

![Same 3 floors, a wider range each run: the top faces turn from red to green](evidence/screenshots/slope-demo.gif)

**[▶ Watch the 1-minute walkthrough on YouTube](https://youtu.be/YrdQH2IyB_4)**: the ribbon button, a guard, picking the floors, 7 runs from all red to all green, Reset and the built-in guards.

**[Read the full case study](https://ahmed-abozaid-aec.github.io/slope-analysis/)** on the portfolio website.

*Short version: [23-second demo clip](evidence/demo/slope-demo.mp4).*

## The problem

Sloped floors, such as ramps and drained slabs, must stay inside a required slope range. Checking them by reading spot slopes face by face is slow, and it is easy to miss a face.

## What it does

- The user picks floors in the model and enters a start and an end slope in percent.
- The add-in reads the top faces of the selected floors as Revit reports them and calculates each face's slope.
- A face is in range when start ≤ slope ≤ end (the limits count as inside). In-range faces are painted green and out-of-range faces red.
- A summary shows the faces analyzed, in range, out of range, skipped and failed.
- Reset removes the add-in's paint and puts back what each face had before: a material or no paint.

![The Slope Analysis window: Select Floors, the slope range, the legend, Analysis and Reset](evidence/screenshots/slope-window.png)

## Result

The demo uses **3 shape-edited floors with 23 top faces**. The same floors are analyzed **7 times**, starting from 0 % each time and with a wider end each run:

| Run | Range | In range (green) | Out of range (red) |
|---|---|---|---|
| 1 | 0 % to 5 % | 0 | 23 |
| 2 | 0 % to 10 % | 0 | 23 |
| 3 | 0 % to 15 % | 1 | 22 |
| 4 | 0 % to 20 % | 9 | 14 |
| 5 | 0 % to 25 % | 10 | 13 |
| 6 | 0 % to 30 % | 12 | 11 |
| 7 | 0 % to 125 % | 23 | 0 |

Every run: 3 floors processed, 23 faces analyzed, 0 skipped, 0 failed.

![Runs 1, 4 and 7: all red, 9 green and 14 red, all green](evidence/screenshots/slope-runs.png)

Before the first run the floors have no paint. After run 6 (0 % to 30 %), 12 faces are green and 11 are red:

![The 3 floors before any run](evidence/screenshots/slope-before.png)

![Run 6: 12 faces in range (green), 11 out of range (red)](evidence/screenshots/slope-result.png)

The summary after run 4:

![Summary: 3 floors, 23 faces analyzed, 9 in range, 14 out of range, 0 skipped, 0 failed, range 0% to 20%](evidence/screenshots/slope-summary.png)

**Reset** at the end: 3 floors processed, **23 of 23 faces restored to original**, 0 skipped, 0 failed.

![After Reset: the floors are back to their original look](evidence/screenshots/slope-reset.png)

The slope labels on the faces are Revit's own spot slopes. They are in the model before the first run and after Reset. The add-in does not draw labels or arrows.

## Guards

Input checks, before anything runs:

| Case | Message |
|---|---|
| Analysis with no floor selected | "Select at least one floor before running analysis." |
| Start or End is not a number | "Start Range must be a valid numeric percentage." (or End Range) |
| A negative value | "Slope range values cannot be negative." |
| Start is greater than End | "Start Range must be less than or equal to End Range." |
| NaN or Infinity | "Slope range values must be finite numbers (NaN/Infinity are not allowed)." |
| A family document, or no project open | It stops with a clear message |
| Reset with no floor selected | It asks first, because it will check every floor in the model |

Safety rules in the code:

- **Paint and its record together:** painting a face and saving its "before" record happen in one `SubTransaction`, so both are saved or neither is.
- **Honest counts:** if the main transaction does not commit, every counter is set to 0 and the message says nothing was painted.
- **No untraceable paint:** a face without a stable reference is not painted, because Reset could never find it again. It is counted as failed, with a warning.
- **The true original:** running Analysis again keeps the first "before" record, so Reset still goes back to the original.
- **Manual paint is kept:** Reset leaves alone a face that was repainted by hand after Analysis, and paint that is not the add-in's.
- **Records live in the model:** the "before" records are stored with Extensible Storage on each floor, so they survive save and reopen.
- **Curved faces are listed, not guessed:** non-planar top faces are not analyzed. They are counted and named in a warning that the result is incomplete.

## How it works

1. **Abozaid Tools › Architecture › Slope Analysis** on the ribbon opens the window.
2. **Select Floors** hides the window and lets the user pick floors in the model (only floors can be picked). The window comes back with `Selected: N`.
3. The user enters **Start Range** and **End Range** in percent and clicks **Analysis**.
4. The top faces are classified, their slope is calculated, and each face is painted green or red. A summary follows.
5. **Reset** removes the add-in's paint from the selected floors and restores the original.

## How it is built

- **Slope from the face normal:** slope % = √(nx² + ny²) / |nz| × 100, so a flat face is 0 % and a 45° face is 100 %.
- **Separate services** for finding the top faces, calculating the slope, creating the two materials, painting, and keeping the ownership records.
- **Own materials:** `Slope Analysis - In Range Green` (RGB 0, 180, 80) and `Slope Analysis - Out of Range Red` (RGB 220, 54, 54), solid fill. Which two materials belong to the add-in is stored by ElementId, not by name, so a same-name material in the model is never reused.
- **Restore records** are keyed by each face's stable reference and hold the material the face had before (or none).
- **Undo-friendly:** each step is one named transaction: `Slope Analysis - Ensure Materials`, `Slope Analysis - Paint Floor Faces`, `Slope Analysis - Reset Paint`.

## Revit API used

`PickObjects` with an `ISelectionFilter`, `HostObjectUtils.GetTopFaces`, `PlanarFace` normals, `Document.Paint` and `Document.RemovePaint`, `Material` creation, Extensible Storage (`Schema`, `Entity`), `Reference.ConvertToStableRepresentation`, `Transaction` and `SubTransaction`, and an `IExternalApplication` ribbon panel.

## How it is checked

- **Seven recorded runs on one model:** 3 shape-edited floors with 23 top faces, with the range end raised from 5 % to 125 %. Every run analyzed all 23 faces with 0 skipped and 0 failed, and the in-range count only grew as the range widened: 0, 0, 1, 9, 10, 12, 23.
- **Reset:** 23 of 23 faces restored to their original look, 0 failed.
- **Input checks:** the message for a run with no floor selected is shown in the video; the other messages are read from the code.
- **Revit versions:** the recorded runs are in Revit 2024. The runs in 2025, 2026 and 2027 are from September 2026. Older versions were built, not run.
- There is no automated test project.

## Limits

- Only the top faces Revit reports are analyzed; side and bottom faces are not.
- Non-planar top faces are not analyzed (they are listed in a warning).
- Editing a floor's shape can change its face references, so Reset may not find faces painted before the edit.
- The two result materials are created in their own transaction, so they can stay in the model if painting fails afterwards.
- It is a visual check, not a design compliance certificate.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
