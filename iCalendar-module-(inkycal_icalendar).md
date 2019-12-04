# iCalendar module
The iCalendar module does not generate any image, but it does generate a list of events which is used by other modules.

Since the Agenda module and the Calendar module both work with events, a seperate module was created to manage events. Unfortunately, recurring events are still not supported so they will not show up on the display at all. Please keep this in mind so you don't miss any recurring events.

What's more is that the library used to parse events from an iCalendar (ics) does have some bugs. To make sure everything works as desired, some bug-fixes are applied on the spot to prevent problems. 

## Filtering events
We start off with some timings. There are 3 main reference points used to filter events:

```python
"""Set timelines for filtering upcoming events"""
now = arrow.now(tz=get_tz())                         # Get the current time and timezone
beginning_of_month = now.replace(days= - now.day +1) # Beginning of month
near_future = now.replace(days= 30)                  # 30 days from now
further_future = now.replace(days=40)                # 40 days from now
```

Create a list of calendars containing events with no alarms. This only happens locally, not on your live iCalendar.
```python
"""Parse the iCalendars from the urls, fixing some known errors with ics"""
calendars = [Calendar(fix_ical(url)) for url in ical_urls]
```

Filter all events which:
* End after the beginning of the month but within 40 days from now
* Begin after the beginning of the month but begin before 30 days from now

```python
"""Filter any upcoming events from all iCalendars and add them to a list"""
upcoming_events = [events for ical in calendars for events in ical.events
  if beginning_of_month  <= events.end <= further_future or
  beginning_of_month <= events.begin <= near_future]
```

* Sorting events
The filtered events are not yet ordered correctly (sorted by date of creation). To sort these, the following function is executed:

```python
"""Sort events according to their beginning date"""
def sort_dates(event):
  return event.begin                  # Find out when events begin
upcoming_events.sort(key=sort_dates)  # Sort events by their starting date

"""Multiday events are displayed incorrectly; fix that"""
for events in upcoming_events:                      # Bugfix for ics library to fix duration of multi-day events.
  if events.all_day and events.duration.days > 1:
    events.end = events.end.replace(days=-2)
```
