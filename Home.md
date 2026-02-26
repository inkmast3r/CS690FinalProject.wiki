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

1: Fuel Expense Visibility
* Users will have the ability to track their fuel purchases, costs, and fuel consumption through the system. This tracking will help the user understand their total vehicle operating expense.

2: Preventive Maintenance Management
* Users will log preventative maintenance services through the system and be notified about services that need to be performed in a timely manner to prevent the cost of overdue services or repairs.

3: Documentation of Vehicle Issues
* Users will be able to log vehicle issues and view them again when either repairing the vehicle or diagnosing a problem.

4: Insurance and Renewal Awareness
* The system will store the user's insurance information and provide reminders prior to either renewing the insurance or prior to the insurance expiring.

5: Data Persistence and Accessibility
* The system will persistently and securely store vehicle information, and will allow the user to access the information across different sessions.



# Use Cases

UC1: Add Fuel Log & View Fuel Summary
* FR1: [Fuel Log Entry](https://github.com/inkmast3r/CS690M8/issues/1)

* FR2: [Persistent Fuel Storage](https://github.com/inkmast3r/CS690M8/issues/2)

* FR3: [Total Fuel Cost Calculation](https://github.com/inkmast3r/CS690M8/issues/3)

* FR4: [Total Gallons Calculation](https://github.com/inkmast3r/CS690M8/issues/4)

* FR5: [MPG Calculation](https://github.com/inkmast3r/CS690M8/issues/5)

* FR6: [Fuel Input Validation](https://github.com/inkmast3r/CS690M8/issues/6)

* NFR1: [Fast Fuel Summary Response](https://github.com/inkmast3r/CS690M8/issues/7)

* NFR2: [Reliable Data Persistence](https://github.com/inkmast3r/CS690M8/issues/8)

* NFR3: [Input Error Handling](https://github.com/inkmast3r/CS690M8/issues/9)

* NFR4: [Clear Console Prompts](https://github.com/inkmast3r/CS690M8/issues/10)
***
UC2: Add Maintenance Record & Check Reminders

* FE7: [Maintenance Record Entry](https://github.com/inkmast3r/CS690M8/issues/11)

* FE8: [Next Due Mileage Calculation](https://github.com/inkmast3r/CS690M8/issues/12)

* FE9: [Overdue Maintenance Alert](https://github.com/inkmast3r/CS690M8/issues/13)

* FE10: [Due Soon Maintenance Alert](https://github.com/inkmast3r/CS690M8/issues/14)

* FE11: [Multiple Maintenance Records](https://github.com/inkmast3r/CS690M8/issues/15)

* NFR5: [Accurate Mileage Logic](https://github.com/inkmast3r/CS690M8/issues/16)

* NFR6: [Easy Maintenance Input](https://github.com/inkmast3r/CS690M8/issues/17)

* NFR7: [Fast Reminder Check](https://github.com/inkmast3r/CS690M8/issues/18)
***
UC3: Log and View Vehicle Issues
* FR12: [Issue Logging](https://github.com/inkmast3r/CS690M8/issues/19)

* FR13: [Automatic Issue Date](https://github.com/inkmast3r/CS690M8/issues/20)

* FR14: [Issue Viewing](https://github.com/inkmast3r/CS690M8/issues/21)

* NFR8: [Issue Data Retention](https://github.com/inkmast3r/CS690M8/issues/22)

* NFR9: [Chronological Issue Display](https://github.com/inkmast3r/CS690M8/issues/23)
***
UC4: Set and Check Insurance Information
* FR15: [Insurance Provider Entry](https://github.com/inkmast3r/CS690M8/issues/24)

* FR16: [Insurance Renewal Date Entry](https://github.com/inkmast3r/CS690M8/issues/25)

* FR17: [Renewal Date Calculation](https://github.com/inkmast3r/CS690M8/issues/26)

* FR18: [Overdue Insurance Alert](https://github.com/inkmast3r/CS690M8/issues/27)

* FR19: [Upcoming Renewal Alert](https://github.com/inkmast3r/CS690M8/issues/28)

* NFR10: [Accurate Date Calculation](https://github.com/inkmast3r/CS690M8/issues/29)

* NFR11: [Secure Insurance Storage](https://github.com/inkmast3r/CS690M8/issues/30)

* NFR12: [Fast Insurance Status Check](https://github.com/inkmast3r/CS690M8/issues/31)
***
UC5: Navigation and Record Management
* FR20: The system shall provide a menu of options that permit the user to select a number.[Menu Navigation](url)

* FR21: The system shall deliver the users choice to its respective function.[Execute Selected Action](url)

* FR22: The system shall let the user change or remove already existing records.[Edit/Delete Records](url)

* FR23: The system shall ensure that all data is saved prior to exiting the application.[Save & Exit](url)

* NFR13: Menu actions must happen within 1 second after pressing the button or using a mouse.[Responsive Interface](url)

* NFR14: Changes made to records (Deleting or Changing) must not cause any data corruption in the database. [Data Integrity](url)

* NFR15: The system must not crash from invalid inputs. [Error Handling](url)

* NFR16: All menus; records and displays must be clearly legible including font sizes and contrast ratios. [Usable Display](url)
