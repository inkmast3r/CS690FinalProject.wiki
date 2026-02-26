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


# Business Requirement

The Car Care Tracker application will allow users to consolidate their information on the various components of owning a vehicle into one centralized location. The application includes features that enable users to monitor fuel consumption, track maintenance services, identify problems with their vehicles, and find out when their vehicle insurance needs to be renewed. Timely reminders, organized record management, and all data securely stored will allow users to decrease their likelihood of experiencing unexpected expenses, falling behind on service schedules, and being prepared to renew their vehicle insurance. Additionally, users will have access to all of their vehicle's data regardless of whether they've been in the application previously, so that they can reference this data when they need to.

# Use Cases

UC1: Add Fuel Log & View Fuel Summary
* FR1: [Fuel Log Entry](https://github.com/inkmast3r/CS690M8/issues/1)
  * Priority: High
  * Reason: A core feature needed to track fuel costs

* FR2: [Persistent Fuel Storage](https://github.com/inkmast3r/CS690M8/issues/2)
  * Priority: High
  * Reason: Unable to track data from previous sessions without saving data.

* FR3: [Total Fuel Cost Calculation](https://github.com/inkmast3r/CS690M8/issues/3)
  * Priority: High
  * Reason: The main reason for using the system is to determine costs to operate a vehicle.

* FR4: [Total Gallons Calculation](https://github.com/inkmast3r/CS690M8/issues/4)
  * Priority: High
  * Reason: Required for understanding fuel usage and determining MPG.

* FR5: [MPG Calculation](https://github.com/inkmast3r/CS690M8/issues/5)
  * Priority: High
  * Reason: A key measurement for determining fuel efficiency and fuel costs.

* FR6: [Fuel Input Validation](https://github.com/inkmast3r/CS690M8/issues/6)
  * Priority: Medium
  * Reason: Very important for accuracy of data, although the system would still function properly without advanced validation.

* NFR1: [Fast Fuel Summary Response](https://github.com/inkmast3r/CS690M8/issues/7)
  * Priority: High
  * Reason: Users will expect to see a response right away when viewing their summary.

* NFR2: [Reliable Data Persistence](https://github.com/inkmast3r/CS690M8/issues/8)
  * Priority: High
  * Reason: Essential for ongoing reliable long-term tracking.

* NFR3: [Input Error Handling](https://github.com/inkmast3r/CS690M8/issues/9)
  * Priority: Medium
  * Reason: Prevents the application from crashing, but will not affect calculations.

* NFR4: [Clear Console Prompts](https://github.com/inkmast3r/CS690M8/issues/10)
  * Priority: Low
  * Reason: Will help the user, but will have no impact on core functionality.
***
UC2: Add Maintenance Record & Check Reminders
* FE7: [Maintenance Record Entry](https://github.com/inkmast3r/CS690M8/issues/11)
  * Priority: High
  * Reason: This is one of the main functions for keeping track of preventive maintenance.

* FE8: [Next Due Mileage Calculation](https://github.com/inkmast3r/CS690M8/issues/12)
  * Priority: High
  * Reason: Needed to calculate schedule for servicing or performing maintenance on equipment.

* FE9: [Overdue Maintenance Alert](https://github.com/inkmast3r/CS690M8/issues/13)
  * Priority: High
  * Reason: Important to notify of overdue maintenance to prevent unforeseen expenses and create value.

* FE10: [Due Soon Maintenance Alert](https://github.com/inkmast3r/CS690M8/issues/14)
  * Priority: Medium
  * Reason: Provides a helpful warning to user but not a necessity for operation.

* FE11: [Multiple Maintenance Records](https://github.com/inkmast3r/CS690M8/issues/15)
  * Priority: Medium
  * Reason: Adds to usability of application; system still will function if only maintain one record.

* NFR5: [Accurate Mileage Logic](https://github.com/inkmast3r/CS690M8/issues/16)
  * Priority: High
  * Reason: An incorrect calculation erodes trust in the system.

* NFR6: [Easy Maintenance Input](https://github.com/inkmast3r/CS690M8/issues/17)
  * Priority: Medium
  * Reason: Improves overall user experience but not essential for operation.

* NFR7: [Fast Reminder Check](https://github.com/inkmast3r/CS690M8/issues/18)
  * Priority: Medium
  * Reason: More for performance advantages than core requirement.
***
UC3: Log and View Vehicle Issues
* FR12: [Issue Logging](https://github.com/inkmast3r/CS690M8/issues/19)
  * Priority: Medium
  * Reason: This requirement creates a method for tracking documentation but not necessarily a requirement for expense tracking.

* FR13: [Automatic Issue Date](https://github.com/inkmast3r/CS690M8/issues/20)
  * Priority: Medium
  * Reason: This requirement results in an increase accuracy; however, manual data entry could suffice.

* FR14: [Issue Viewing](https://github.com/inkmast3r/CS690M8/issues/21)
  * Priority: Medium
  * Reason: This is a necessary feature to retrieve an issue that was logged.

* NFR8: [Issue Data Retention](https://github.com/inkmast3r/CS690M8/issues/22)
  * Priority: Medium
  * Reason: This requirement has a long-term requirement for tracking the issue for future reference.

* NFR9: [Chronological Issue Display](https://github.com/inkmast3r/CS690M8/issues/23)
  * Priority: Low
  * Reason: The chronological display enhances readability but as this is a read-only format does not impact functionality.
***
UC4: Set and Check Insurance Information
* FR15: [Insurance Provider Entry](https://github.com/inkmast3r/CS690M8/issues/24)
  * Priority: High
  * Reason: Required to have renewal information recorded

* FR16: [Insurance Renewal Date Entry](https://github.com/inkmast3r/CS690M8/issues/25)
  * Priority: High
  * Reason: Essential for tracking renewals

* FR17: [Renewal Date Calculation](https://github.com/inkmast3r/CS690M8/issues/26)
  * Priority: High
  * Reason: Required to determine insurance status

* FR18: [Overdue Insurance Alert](https://github.com/inkmast3r/CS690M8/issues/27)
  * Priority: High
  * Reason: To prevent legal and financial risks

* FR19: [Upcoming Renewal Alert](https://github.com/inkmast3r/CS690M8/issues/28)
  * Priority: Medium
  * Reason: Helpful as warning, but not critical

* NFR10: [Accurate Date Calculation](https://github.com/inkmast3r/CS690M8/issues/29)
  * Priority: High
  * Reason:  Incorrect dates can lead to missing renewals

* NFR11: [Secure Insurance Storage](https://github.com/inkmast3r/CS690M8/issues/30)
  * Priority: Medium
  * Reason: To protect data, but local storage limits exposure

* NFR12: [Fast Insurance Status Check](https://github.com/inkmast3r/CS690M8/issues/31)
  * Priority: Low
  * Reason: Not critical to performance of this feature
***
UC5: Navigation and Record Management
* FR20: [Menu Navigation](https://github.com/inkmast3r/CS690M8/issues/32)
  * Priority: High
  * Reason: Necessary to access all functionality of the application

* FR21: [Execute Selected Action](https://github.com/inkmast3r/CS690M8/issues/33)
  * Priority: High
  * Reason: To ensure functions executed correctly

* FR22: [Edit/Delete Records](https://github.com/inkmast3r/CS690M8/issues/34)
  * Priority: High
  * Reason: To ensure data will remain correct

* FR23: [Save & Exit](https://github.com/inkmast3r/CS690M8/issues/35)
  * Priority: High
  * Reason: To prevent data loss before exiting the application

* NFR13: [Responsive Interface](https://github.com/inkmast3r/CS690M8/issues/36)
  * Priority: High
  * Reason: Slow performance results in a decreased level of usability

* NFR14: [Data Integrity](https://github.com/inkmast3r/CS690M8/issues/37)
  * Priority: High
  * Reason: If data is corrupted, it would not allow the application to fulfill its intended purpose

* NFR15: [Error Handling](https://github.com/inkmast3r/CS690M8/issues/38)
  * Priority: High
  * Reason: Errors in a program can easily result in system crashing and affect reliability of system

* NFR16: [Usable Display](https://github.com/inkmast3r/CS690M8/issues/39)
  * Priority: Medium
  * Reason: Enhances displeasing visual effect, but do not affect the core functionality of the system

# Constraints
* The UI will be console-based.

* Uses dotnet latest version (10 currently)

* Technological Limitation: The system will have to be constructed using Python version 3.x and will operate in a console application environment.

* Data Storage Limitation: The system will need to keep file-based data locally in a JSON file and not in any online database or cloud.

* Limitations on User Functionality: The system only allows 1 (one) user profile to be active at any one time.

* Network Access Limitations: The system needs to work without the availability of the Internet connection.

* Resources Limitation: The application must work efficiently on typical home computers or PC-type machines without requiring any high-level hardware requirements.

# Prototype
[Navigate to Prototype](https://github.com/inkmast3r/CS690M8/wiki/Prototype)