# Event Manager

[Project page](https://jishnu-portfolio-21.vercel.app/work/events.html)

Node.js · Express · EJS · SQLite3

An event booking web app with two sides: organisers create and publish events, and attendees browse them and book tickets.

## How to use

Register or sign in. As an organiser, create a draft, add the date, times, ticket counts and prices, then publish it. Use Manage Bookings to see attendees or cancel a booking, and Settings to rename the site. As an attendee, browse upcoming events, choose ticket quantities and confirm. My Tickets lists your bookings.

Runs on a Node.js server with a SQLite database.

## Architecture

Express routes are split into organiser and attendee modules, and EJS templates render each page from SQLite data. Events start as drafts and go live when published. Each event stores full-price and concession ticket counts and prices, and every booking reduces the tickets left. Queries use placeholders instead of string concatenation, and the edit form checks that the event date is in the future, the booking deadline comes first and the end time follows the start time.

```mermaid
flowchart LR
  A["EJS views: Organiser and attendee pages"] --> B["Express routes: Sessions and validation"] --> C["SQLite3: Events, bookings, users"]
```

## Screenshots

![Organiser dashboard with published and draft events](events1.webp)

![Booking full-price and concession tickets](events2.webp)
