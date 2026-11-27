# Deadline Overload Planner

An interactive dashboard that shows how heavy a semester's workload really gets across all subjects, and where deadlines clash.

**Live demo:** https://dashboardkkl.vercel.app

## The problem

Every subject sets its own deadlines, and nobody looks at them together. The result is weeks where a student has a quiz, two assignments and a mid-sem exam all landing at once. This tool makes those crunch days visible and suggests better dates.

## Features

- **Workload overview**: a day-by-day heatmap of hours needed, with a weekly peak-load chart against your daily capacity.
- **Clashes by subject**: deadlines per week by type (exam, project, assignment, lab record, quiz), with filters by subject and type.
- **Reschedule suggestions**: a "teacher view" that proposes better due dates for movable deadlines on overload days, with an Apply button that recalculates everything.
- **What-if tools**: add your own deadline, or drag the daily capacity slider (2 to 8 h/day) and watch the heatmap change.
- **Light and dark mode**, and works on mobile.

## How the workload score works

1. **Spread the effort.** Each deadline needs some hours (exam 12, project 15, assignment 4, lab record 3, quiz 2). Those hours are spread evenly over a prep window before the due date (7, 10, 4, 3 and 2 days respectively).
2. **Add up all subjects.** The sum of every deadline's daily share is the hours a student needs on that day.
3. **Flag overload.** A day above the daily capacity (default 4 h) is an overload day. A week with 2 or more overload days is *Overloaded*, with 1 it is *Heavy*.
4. **Suggest dates.** For movable deadlines on overload days, the tool tries every weekday within 7 days either side and picks the one that lowers the peak load most. Exams are never moved and weekends are skipped.

## Tech

- Single file: plain HTML, CSS and JavaScript
- No frameworks, no build step, no dependencies
- Charts are drawn with inline SVG



- This is a web version of a Power BI dashboard, using the same data and scoring logic as the Python pipeline. It is not a Power BI file.
- The deadlines are sample data. Effort hours and prep windows are estimates.
