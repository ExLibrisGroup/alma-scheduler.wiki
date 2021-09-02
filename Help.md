## Table of Contents
- [Introduction](#introduction)
- [Configuration](#configuration)
  * [Locations](#locations)
  * [Notifications](#notifications)
  * [General](#general)
  * [Actions](#actions)
- [Schedule](#schedule)
  * [Selecting the date & locations](#selecting-the-date--locations)
  * [Adding appointments](#adding-appointments)
  * [Editing appointments](#editing-appointments)
- [Search](#search)


## Introduction

Welcome to the online help for the Alma Appointment Scheduler app. This app adds appointment functionality allowing you to schedule visits to library resources such as circulation or research desks. 

## Configuration

Before you use the app for the first time, it must be configured. Configuration is available to anyone with the Alma General Administrator role. Open the configuration screen by clicking the three dots next to the title, then clicking the wrench icon.

![Open Configuration](images/open-configuration.png)

### Locations
Locations represent any place or resource which can be scheduled. This might include circulation desks, research desks, or study rooms. Since this app uses a calendar interface, resources which can have more than 5 simultaneous users (such as classrooms) are not recommended.

Each location supports a name, the capacity, and a color for the scheduling interface. You can also add a reply-to address which will override the setting on the notification configuration. To add a new location, click the "Add location" button. To remove a location, click the trash icon next to the name.

![Configure Locations](images/configuration-locations.png)


### Notifications
The scheduling app can send notifications to users when appointments are scheduled or cancelled. To configure the notifications, select the _Notification_ tab.

Email and SMS notifications are supported. Enable sending a notification by checking the appropriate checkbox. Then you can set the subject, from name, reply-to-address, default country code for phone numbers, and body of the notification. The body and cancelleation body support replacement text by placing the code in a set of curly brackets, i.e. `{{location}}`. The following replacement codes are available:
* location
* startTime
* duration

Notifications are sent if the user has an email address or phone number marked as "preferred." Enter a default country code to be added to phone numbers that do not begin with a '+'. To specify a date format enter the [language code](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) of the desired format. (By default the user's langage will be used.)

![Configure Notification](images/configuration-notification.png)


### General
Click the _General_ tab to reveal the general configuration options. The following options are supported:
* _Default duration_: the default length of appointments. The scheduling calendar is set to show appointment slots according to this setting.
* _Start hour_: The start hour of the scheduling interface
* _End hour_: The end hour of the scheduling interface

![Configure General](images/configuration-general.png)


### Actions
The following configuration actions are available:
* _Save_: Saves the configuration to Alma
* _Reset_: Resets any changes made to the configuration
* _Cancel_: Returns to the calendar interface
* _Restore_: Discards saved configuration and restores defaults


## Schedule
Once the app has been configured, you're ready to begin scheduling appointments. The app supports full-screen mode and the calendar is best used in that mode. To open the app in full screen, click the full screen icon.

![Full screen](images/full-screen.png)


### Selecting the date & locations
To begin scheduling appointments, select the locations you want to display. You can display multiple locations by clicking the checkbox next to each desired location.

![Select locations](images/select-locations.png)

To select a date, you can use the Previous / Today / Next buttons. Or you can click the calendar icon and select a date from the displayed calendar.

![Select date](images/select-date.png)

The calendar interface for the selected date will be displayed.

![Calendar](images/calendar.png)

To print a view of the calendar, click the Print button at the bottom of the calendar.

### Adding appointments
To add a new appointment, double click the slot on the calendar of the desired location. The new appointment screen will be displayed. Edit the start time, location, and duration as desired. To select the user, enter the first name, last name or primary ID of the user record. Select the user from the drop down. Then click _Save_ to save the appointment. Once saved, the app will return to the calendar view. If the app is configured to send notifications, an email will be sent to the primary email address of the selected user.

![New appointment](images/new-appointment.png)


### Editing appointments
To edit an appointment, you can do one of the following:
* Click the appointment
* Drag the appointment to a new time slot
* Drag the appointment to a new location

The edit appointment screen will be displayed. Make the desired changes and click the _Save_ button. If the app is configured to send notifications, an email will be sent to the primary email address of the selected user.

To delete the appointment, click the _Delete_ button.

## Search
To find appointments for a particular user, click the _Search_ tab. Enter the first name, last name, or primary ID of the desired user. Select the user from the drop down. A list of appointments for the user will be displayed. Click the edit icon to change or delete the user's appointment.

![Search](images/search.png)
