# Scenario: A Day in the Life of Daniel

Morning

Daniel gets into his car and notices the fuel gauge is low. “Didn’t I just fill up last week?”he wonders. He can’t remember how much he spent or how long his last tank lasted. “It would be nice to track my fuel costs,” he thinks.


Late Morning

While driving to work, Daniel hears a strange noise from the engine. “When was the last time I got an oil change?”he asks himself. He flips through old receipts in the glovebox but can’t find the answer.


Lunch

At lunch, Daniel talks to a friend about car expenses. “I track my maintenance schedule,” his friend says. “It helps me avoid unexpected repairs.” Daniel realizes that his car is due for a tire rotation soon but has no system to remind him.


Afternoon

Later in the day, Daniel receives a notification from his insurance company about renewal. “I should probably check if my last inspection is still valid,” he thinks, unsure of when he last had it done.


Evening

As Daniel winds down for the day, he thinks about how much he relies on his car but feels unprepared when it comes to maintenance and expenses. “If I had a tool to log fuel usage, track service dates, and remind me about maintenance, I’d feel more in control,” he resolves.


# Business Requirements

1: Fuel Expense Visibility - High
* Users will have the ability to track their fuel purchases, costs, and fuel consumption through the system. This tracking will help the user understand their total vehicle operating expense.

2: Preventive Maintenance Management - High
* Users will log preventative maintenance services through the system and be notified about services that need to be performed in a timely manner to prevent the cost of overdue services or repairs.

3: Documentation of Vehicle Issues - Medium
* Users will be able to log vehicle issues and view them again when either repairing the vehicle or diagnosing a problem.

4: Insurance and Renewal Awareness - High
* The system will store the user's insurance information and provide reminders prior to either renewing the insurance or prior to the insurance expiring.

5: Data Persistence and Accessibility - High
* The system will persistently and securely store vehicle information, and will allow the user to access the information across different sessions.



# Use Cases

UC1: Add Fuel Log & View Fuel Summary
* FR1: [Fuel Log Entry](https://github.com/inkmast3r/CS690M8/issues/1)

* FR2: Persistent Fuel Storage

* FR3: Total Fuel Cost Calculation

* FR4: Total Gallons Calculation

* FR5: MPG Calculation

* FR6: Fuel Input Validation

* NFR1: Fast Fuel Summary Response

* NFR2: Reliable Data Persistence

* NFR3: Input Error Handling

* NFR4: Clear Console Prompts
***
UC2: Add Maintenance Record & Check Reminders

* FE7: Maintenance Record Entry

* FE8: Next Due Mileage Calculation

* FE9: Overdue Maintenance Alert

* FE10: Due Soon Maintenance Alert

* FE11: Multiple Maintenance Records

* NF5: Accurate Mileage Logic

* NF6: Easy Maintenance Input

* NF7: Fast Reminder Check
***
UC3: Log and View Vehicle Issues
* FR12: Issue Logging

* FR13: Automatic Issue Date

* FR14: Issue Viewing

* NFR8: Issue Data Retention

* NFR9: Chronological Issue Display
***
UC4: Set and Check Insurance Information
* FR15: Insurance Provider Entry

* FR16: Insurance Renewal Date Entry

* FR17: Renewal Date Calculation

* FR18: Overdue Insurance Alert

* FR19: Upcoming Renewal Alert

* NFR10: Accurate Date Calculation

* NFR11: Secure Insurance Storage

* NFR12: Fast Insurance Status Check
