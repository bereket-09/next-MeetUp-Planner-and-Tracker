# NEXT Meetups: meetup planner built with Next.js and MongoDB

**A Next.js 13 app for listing and creating meetups. Each meetup has a title, image, address and description; the list and details pages are statically generated from MongoDB with incremental regeneration, and new meetups are saved through a Next.js API route.**

| All meetups | Meetup details | Add a meetup |
|---|---|---|
| ![Meetup list with image card, title, address and Show Details button](docs/screenshots/meetups.png) | ![Meetup details page with image, title, address and description](docs/screenshots/meetup-details.png) | ![New meetup form with title, image URL, address and description](docs/screenshots/new-meetup.png) |

> The meetups in the screenshots are made-up sample data in a local MongoDB.

## Features

- **Meetup list** built with `getStaticProps` and `revalidate: 1`, so the page is static but picks up new meetups.
- **Details page** per meetup using `getStaticPaths` and `getStaticProps` on the `[meetUpId]` route.
- **Add a meetup** with a form (title, image URL, address, description) that posts to `/api/new-meetup`, which stores it in MongoDB.
- Simple layout with a top navigation bar and CSS modules.

## Tech stack

Next.js 13 (pages router, SSG with ISR, API routes), React 18, TypeScript, MongoDB Node.js driver and CSS Modules.

## Run it locally

You need Node.js and a MongoDB database. A throwaway local one works:

```bash
docker run -d --rm --name meetups-mongo -p 27017:27017 mongo:7
```

Then:

```bash
npm install
# set your MongoDB URI in the files listed in .env.example
npm run dev        # http://localhost:3000
```

Meetups are stored in the `meetups` collection as `{ data: { title, image, address, description } }`. See [`.env.example`](.env.example); never commit a real connection string.

## Project layout

```
pages/index.tsx                 meetup list (static, revalidated)
pages/[meetUpId]/index.tsx      meetup details (static paths)
pages/new-meetup/index.tsx      add-meetup page
pages/api/new-meetup.tsx        API route that inserts a meetup
pages/api/meetups.tsx           empty API route stub
components/meetups/             MeetupList, MeetupItem, MeetupDetail, NewMeetupForm
components/layout/              Layout and MainNavigation
components/ui/Card.tsx          card wrapper
```
