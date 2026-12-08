# QA Log: Schenly Gwyneth C. Garcia

## Test Matrix
Legend: PASS, FAIL (bug ID), or FIXED (bug ID, retested)

| Page | HTML valid | 1280 px | 768 px | 375 px | 320 px | Keyboard + skip link | Second browser: Firefox |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| index.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| about.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| projects.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| domains.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| reflections.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| contact.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |

CSS validator (style.css): PASS

Lighthouse Accessibility (live home page): 100

## Bug Log

| Bug ID | Page and Width | What Happened | Cause | Fix | Commit |
| :---: | :--- | :--- | :--- | :--- | :--- |
| B01 | style.css | CSS Validator displayed `Value Error: font-size Parse Error` | The font-size declaration in the body rule was missing a value | Added the missing font-size value (`1rem`) and successfully validated the CSS again | `f05a886` |