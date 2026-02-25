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
* FR-1 (high): The user can enter a fuel log (date, number of gallons, cost, and the mileage when they made the purchase).

* FR-2 (high): The fuel log will be stored in a JSON file on the device.

* FR-3 (high): The total price of fuel that was purchased will be calculated.

* FR-4 (high): The total number of gallons of fuel used will be calculated.

* FR-5 (high): The estimated number of miles per gallon (MPG) will be calculated.

* FR-6 (medium): The user will be prompted to enter this information if they are entering a non-numeric value.

* NFR-1 (high): Fuel summary computation will occur no later than 2 seconds after completion.

* NFR-2 (high): System must reliably store data across multiple sessions.

* NFR-3 (medium): If invalid input is provided to the system, that input will not produce a corrupt record in the system.

* NFR-4 (low): Console prompts will be clear to help the user understand how to perform actions with the system.
***
UC2: Add Maintenance Record & Check Reminders
* FE-7 (high): User shall be able to enter service type, date, mileage and interval.

* FE-8 (high): System shall calculate next due mileage.

* FE-9 (high): User should be alerted when current mileage reaches or exceeds next due mileage.

* FE-10 (medium): User to be alerted when entering service interval of 500 miles or less.

* FE-11 (medium): System will allow for storing multiple maintenance records.

* NF-5 (high): The notification logic shall keep an accuracy of +/- 1 mile.

* NF-6 (medium): The system will allow for simple data entry using the menus.

* NF-7 (medium): The maintenance checks on the system will execute within 2 seconds.
***