# Privacy Policy

Effective 2026-12-04 (first published 2026-11-23)

Project FDE is a family calendar assistant built and run by one household
for its own use. It is not offered to the public, and only members of that
household connect their Google accounts to it.

## What it reads

When a family member connects a Google account, the app asks Google for
read-only access to two things:

- the list of calendars the account can see
  (`calendar.calendarlist.readonly`)
- the events on those calendars (`calendar.events.readonly`)

From each event it keeps the title, start and end times, location, who is
on it and how they responded, whether it is marked busy or free, whether it
is private, and its color. An event marked private on any family calendar
is stored as its time only; its title and location are dropped before
anything is saved.

The app cannot create, change or delete calendar events, and it does not
read email, contacts, files or anything else in the Google account.

## Where it goes

Calendar data is kept on the household's own computers, on its home network:

- a small server that shows the family's week on a screen at home, and
- a laptop used to develop the app and to write a weekly summary.

It leaves those computers only in the ways listed here. It is never sold,
and there are no analytics, advertising or tracking services in the app.

- **The weekly summary.** Each Sunday a language model reads the coming
  week's events and writes a short summary for the household. Normally that
  model runs on the household's own laptop. When the laptop is unavailable,
  the home server sends the same week's events to Anthropic's Claude API
  instead, and the summary says so. Private events are reduced to their
  times before either model sees them.
- **Email.** The summary is emailed to two adults in the household from the
  household's own Gmail account, so it passes through Google's mail service.
- **The household's meal planner.** The home server tells the household's
  own meal-planning app, hosted on Cloudflare, who is home for dinner each
  day. It sends only names, a category such as "trip" or "school", and an
  "eat by" time; never an event's title, place or other times.
- **Weather.** The app asks Open-Meteo for the forecast at the home's
  location. That request carries the location only, never calendar data.

No calendar data is used by this app to train a model. If calendar data is
ever shared in a new way, this policy will be updated first.

## How long it is kept

The home screen keeps the next two weeks, refreshed every few minutes. The
weekly-summary work keeps daily copies of the coming months on the laptop,
and on the home server when it writes the summary, so the summaries can be
checked against what the calendars said; these are deleted when that work
is finished.

The Google access token is kept in a settings file on those two computers
and never leaves them.

## Removing access

Anyone who connected an account can withdraw access at any time at
<https://myaccount.google.com/permissions>. The app then stops receiving new
data, and the household deletes what it holds on request.

## Google API Services User Data Policy

Project FDE's use and transfer of information received from Google APIs
adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Contact

Questions about this policy go to the project's owner on GitHub,
[@GroveKeith](https://github.com/GroveKeith).
