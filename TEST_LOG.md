# Test Log

Site tested: https://fahad332-w.github.io/ai101-midterm/

| Test | Steps | Expected | Actual | Result |
|---|---|---|---|---|
| Normal input | Enter Finish AI homework, select Add task, then select its checkbox. | Task appears and can be marked complete. | Task appeared and its text was crossed out after checking the box. | Pass |
| Empty input | Leave the field empty and select Add task. | Error appears and no blank task is added. | Please enter a task. appeared and the list stayed empty. | Pass |
| Repeated use | Add Study for exam and Submit assignment without refreshing. | Both tasks appear alongside the first task. | Three tasks were visible, including the completed first task. | Pass |
| Keyboard access | Use Tab to reach the input, type Practice English and press Enter. | Task is added without using the mouse. | Practice English appeared; I confirmed using Enter. | Pass |
| Narrow screen | Open the live site on a phone, add Study and select its checkbox. | Controls fit the screen and both features work. | The layout fit the screen and Study appeared. Checkbox completion worked according to my report. | Pass |

## Fix and retest
Before the revision, submitting an empty field added a blank task (Fail). The revised code trims the input and rejects empty values, shows an error and returns focus to the field. I repeated the empty-input test on the updated live site. The error appeared and no blank task was added (Pass).

Evidence: [Before](evidence/before.png), [After](evidence/after.png), [Normal](evidence/normal.png), [Repeated](evidence/repeated.png), [Keyboard](evidence/keyboard.png), [Mobile](evidence/mobile.jpeg). The mobile screenshot shows task addition, not checkbox completion.
