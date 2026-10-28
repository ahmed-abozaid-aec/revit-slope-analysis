# Slope Analysis

**C# and Revit API · Windows Forms · Face geometry and normals**

## Overview

A Revit floor-slope inspection add-in that compares supported top faces with a user-defined percentage range and paints the result for review.

Individual KAITECH Revit API assignment.

## What It Does

- Analyzes selected floors' supported planar top faces.
- Paints faces green inside the inclusive range and red outside it.
- Stores managed face-paint history for Reset through Extensible Storage.
- Restores recorded paint while preserving later unrelated repainting, and reports unsupported or failed cases.

## How It Works

1. Open the slope-analysis dialog and enter the permitted range.
2. Select floors and run Analysis.
3. Inspect the painted result and use Reset when required.

## Technical Highlights

- C# and Revit API
- Windows Forms
- Face geometry and normals
- Extensible Storage
- Transactions and SubTransactions

## Scope and Limitations

- Non-planar or degenerate top regions and faces without stable identity are excluded.
- Reset cannot reconstruct unknown original paint when legacy records lack that information.
- The result is a visual slope check, not design-compliance certification or new numeric annotations.

**Model or data impact:** Creates result materials when needed, paints supported faces and stores restore records. Reset manages the tool-owned paint state.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
