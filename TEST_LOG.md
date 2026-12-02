# Test Log

Name: Fahad alharbi

Project: Student Task Planner

Live URL: https://fahad332-w.github.io/ai101-midterm/

## Test Results

| Test | Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| Normal input | Enter a task and click Add. | Task appears. | Task appeared. | Pass |
| Empty input | Click Add without entering text. | Error message appears. | Error message appeared. | Pass |
| Repeated use | Add multiple tasks. | All tasks appear. | All tasks appeared. | Pass |
| Keyboard | Enter a task and press Enter. | Task is added. | Task was added. | Pass |
| Mobile screen | Open the website on a phone and add a task. | Website works on a small screen. | Task was added successfully. | Pass |
| Progress tracker | Add two tasks and complete one. | Progress shows 50%. | Progress showed 50%. | Pass |

## Problem and Fix

The original website allowed empty tasks to be added.

I used ChatGPT to improve input validation and display an error message.

## Retest

After the fix, I tested empty input again. The website displayed an error message and did not add an empty task.

Result: Pass.

## Evidence

- evidence/before.png
- evidence/after.png
- evidence/normal.png
- evidence/repeated.png
- evidence/keyboard.png
- evidence/mobile.jpeg
- evidence/progress.png


## Final Verification

All five required tests were repeated on the final version of the website after adding the progress tracker.

All tests passed successfully. The website is ready for submission.
