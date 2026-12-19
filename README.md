# Life Balance Planner

I built this planner to see how I divide my week between work, study, church, exercise and rest. I can compare the hours I planned with the hours I actually spent in each category.

## Run the planner

Open `index.html` in a browser with a week picker, such as Chrome. You can also open the project folder in VS Code and click **Go Live** if you have the Live Server extension installed.

The planner uses plain HTML, CSS and JavaScript. No build step or package installation is required.

## Plan a week

1. Under **Weekly targets**, enter your work maximum, combined work, study and church maximum, exercise goal and minimum personal or rest time in hours. Click **Update targets**. These targets apply to every week.
2. Under **Add activity**, enter a name, category, date and planned start and end times. The end time must be later on the same day. To repeat the activity, choose each additional date and click **Add date**.
3. Click **Add activity**. Under **Weekly timetable**, select the week containing your activity. Each day lists activities in time order, with a colour and label for each category.
4. Check **Warnings** for overlapping planned activities, planned or actual hours above a maximum, or planned rest below your minimum.

## Record actual hours

Click **Completed as planned** to copy the planned times. If you already saved different actual times, the planner asks before replacing them. If your schedule changed, enter the actual start and end times and click **Save Actual Times**.

For example, set a 3-hour exercise goal for a week with no other exercise. Plan a workout from 09:00 to 11:00, then record 09:15 to 10:45. **Weekly hours** should show 2 planned hours, 1.5 actual hours and 50% progress.

## Reuse or correct an activity

- Choose an entry under **Recent activities** to reuse its name, category and planned times. Choose a new date and click **Add activity**. The new entry starts with blank actual times.
- To correct a planned activity, click **Delete** and add it again. Deleting it also updates the weekly totals.

## Where data is saved

The planner saves activities, actual times, weekly targets and up to 10 recent activity suggestions in the browser's `localStorage`. Use the same browser profile and address each time. Opening the file directly and using Live Server can show different saved data. Clearing site data removes the saved planner entries.
