# Peels

A social journaling web app. Users write daily entries, follow friends, and earn streaks, badges and levels for journaling regularly.

Group project at King's College London by a team of 9 (*Banana Byte*), January to March 2024.

**Stack:** React, Express, SQLite (Sequelize), Firebase Authentication, Jest

## My part

- Built the level and XP system and linked it to the badges.
- Built the badge system: badge conditions (streaks, entries, friends), earned badges and a favourite badge, stored on the User model.
- Built the profile page: avatar choice, streak badges and user characters.
- Connected the User backend to the statistics dashboard.
- Wrote Jest tests for the User API and the profile page.

The team's main repository is private. This is a copy of the finished project.

## Features

- Journal entries with templates, mood tracking, images and export
- Friends, a feed, bookmarks and notifications
- Streaks, badges, levels and a leaderboard
- Statistics dashboard

## Run locally

The Firebase keys were removed from this copy. To run it, create a Firebase project and put its config in `ui/src/firebase-config.js`.

```shell
cd api && npm install && npm run seed && npm start
cd ui && npm install && npm start      # in a second terminal
```

Tests: `npm test` in `api` or `ui`. Coverage: `npm test -- --coverage`.

## Team

Ahmet Kucuk, Bivas Aryal, Hassan Mahmood, Imran Mehdiyev, Kota Amemiya, Medant Sharan, Yasith Medagama Disanayakage, Yifei Shi, Yunus Sufian
