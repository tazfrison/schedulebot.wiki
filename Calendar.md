Defined in src/calendar.js.

The default calendar system will be Google Calendar.  Each team will have a separate calendar and use the calendar ID as the team ID.  Official matches will use the "primary" calendar.  Calendar will store be named the team name, and have the default server connect info(if applicable) stored in location.  Description may include links to appropriate team pages.

# Methods:

## init()
Returns a promise that resolves when the Google API has finished authorization.

## listCalendars()
Used to get a list of all current calendars.  Uses the calendarList portion of the API.

## getCalendar(calendarId)
## getEvents(calendarId
## createEvent(event, calendarId)
