# Changelog

## 1.0.8

**Security**
- Reminders give only the time ("Appointment at 14:30 — in 15 minutes")
  unless you choose otherwise (Settings → Calendar → Show the title and
  place in reminders): Omarchy's notification service currently passes every
  notification's text to a short-lived process other accounts could read.

**Fixed**
- Clicking a reminder opens that appointment in a window of its own, not
  the whole calendar.
- "Cannot call method 'destroy' of null" after a reminder or a read ended.

## 1.0.7

**Security** (needs Olook 1.2.7)
- Opening an appointment names it by uid and day; Olook reads the rest from
  its own cache. Its title, place, notes and organiser used to travel on the
  `omarchy-shell` command line, readable by every account on the machine.
- Reminders go through `olook notify`, which takes their text on stdin,
  instead of notify-send's command line. With an older Olook a reminder only
  says that an appointment is coming up.

## 1.0.6

- The agenda's default length is seven days everywhere; the settings form
  said two while the widget used seven.

## 1.0.5

- Without Olook the widget is a clock with the month and the year's
  progress, and says quietly where appointments would come from. Before, it
  showed the shell's "No such file or directory" in red.

## 1.0.4

**Security**
- The size cap on calendar reads now holds in the pipe. 1.0.3 checked the
  answer's size only after the whole of it had been collected in the shell,
  so an older Olook -- asked the old, unbounded way -- could still make the
  shell hold as much as it sent. Every read, the compatibility retry
  included, now runs the engine behind `head -c`: at most 8 MiB and one byte
  of its answer and 64 KiB of its errors ever reach the shell, and `timeout`
  ends the engine itself after 25 seconds. A read cut off at the limit is
  reported and not parsed; one ended by the timeout says so.

## 1.0.3

**Security**
- Reading the calendar is bounded. The whole answer from Olook was collected
  and parsed with no limit on its size or on how long it could take, so a
  very large calendar could swell the shell and a read that never finished
  left the widget "loading" for good. Now Olook is asked for at most 1500
  appointments with long text cut (Olook 1.2.2 or later; an older Olook is
  asked the old way), an answer over 8 MB is not parsed, and a read that
  takes more than 30 seconds is ended and tried again later.

## 1.0.2

**Security**
- Reminders are bounded. Each was a notify-send process living until its
  popup was answered, one per appointment, so a published calendar with
  hundreds of appointments in the next hour started hundreds of processes and
  popups. Now at most three wait at once, appointments due together become one
  summary ("200 appointments starting soon"), each reminder lets go after ten
  minutes, and the record of reminders already given no longer grows forever.

## 1.0.1

- Appointment titles and places, which come from whoever published the
  calendar, are only ever shown as plain text; an `<img>` in one could fetch
  a URL.
- Reminders pass the title to `notify-send` safely: a title starting with "-"
  is not read as an option, and the body is escaped.
- Screenshots, and SECURITY.md on reporting a vulnerability.
- Needs Olook 1.1.0 or later; 1.2.0 is recommended for its security fixes.

## 1.0.0

The first release: a clock that stands in for Omarchy's, laid out like its
popup, with your appointments from Olook.
