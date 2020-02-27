This doc describes the specs to implement relationship reminders for guanxi.io across web and mobile.

## Data Models

### 1. Recurrence Rule

iCalendar has an existing standard https://tools.ietf.org/html/rfc5545 for the data structure of a recurring reminder.

We can reuse this lib directly https://www.npmjs.com/package/rrule

### 2. Task-Contact Association 

Option 1. Using new `Task` model

```tsx
type Task = {
  ...,
  rrule: RRule
  contacts: [Contact]
}

type Contact = {
  ...
  tasks: [Task]
}
```

Option 2. Using `ics` Format

Alternative way is to use iCalendar type for task as well

https://mozilla-comm.github.io/ical.js/

Here is an example of the `ics` file format:

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//ZContent.net//Zap Calendar 1.0//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
BEGIN:VEVENT
SUMMARY:Abraham Lincoln
UID:c7614cff-3549-4a00-9152-d25cc1fe077d
SEQUENCE:0
STATUS:CONFIRMED
TRANSP:TRANSPARENT
RRULE:FREQ=YEARLY;INTERVAL=1;BYMONTH=2;BYMONTHDAY=12
DTSTART:20080212
DTEND:20080213
DTSTAMP:20150421T141403
CATEGORIES:U.S. Presidents,Civil War People
LOCATION:Hodgenville\, Kentucky
GEO:37.5739497;-85.7399606
DESCRIPTION:Born February 12\, 1809\nSixteenth President (1861-1865)\n\n\n\nhttp://AmericanHistoryCalendar.com
URL:http://americanhistorycalendar.com/peoplecalendar/1,328-abraham-lincoln
END:VEVENT
END:VCALENDAR
```

Option 1 is preferred because it is simpler.


### Task Model

```tsx
type Task = {
  id: string,
  title?: string,
  due?: Date,
  done?: boolean,
  rrule?: RRule
  contacts?: [Contact]
}
```

