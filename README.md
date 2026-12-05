# Week 7 Assignment: My Notes & The Report Builder

## Project Files
- `my_notes.py`: Writes, appends, reads, and counts lines in a text file.
- `my_notes.txt`: The generated text file containing four lines of notes.
- `hubs.csv`: The input CSV dataset containing learner names, hubs, and scores.
- `report_builder.py`: Reads learner data from the CSV, calculates pass/fail metrics and average score, and handles missing file errors.
- `report.txt`: The generated summary report of learner performance.

## Reflection
If `"a"` (append mode) were changed to `"w"` (write mode) in Question 1, opening `my_notes.txt` the second time would overwrite and erase the first three notes. The file would end up containing only `"I added this later"`, and the total line count would be 1 instead of 4.
