# Chaverim SAR

**Search-and-rescue coordination for a volunteer emergency team in Baltimore.** This repo is an overview only. The source is private (see below).

## What it does

When someone goes missing, a dispatcher opens a search and every volunteer unit gets a push alert. From there:

- **Live map** (MapLibre GL, 3D and satellite): every searcher's position and breadcrumb trail, search rings around the last-seen point sized by the person's age, and preloaded landmarks.
- **Street-level task board:** when a search opens, the server pulls every street within 1.5 miles of the last-seen point from OpenStreetMap (Overpass, with fallback across 4 servers) and splits them into blocks. Units claim blocks, clear them and add notes.
- **Two-way WhatsApp group bridge** (Baileys, multi-device): group messages flow into the search log in real time. New searches, assignments, sightings and FOUND / CALL CLEAR go back out to the groups.
- **FOUND / STAND DOWN:** full-screen alert, sound and vibration on every open screen. The search closes and all locations and tracks are deleted.
- **Accounts and roles:** units, dispatchers and a family liaison. Passwords are hashed with scrypt, dispatchers approve new members, and resets force a password change.
- **Clients:** a web app (also installs to the iPhone Home Screen with push) and an Expo React Native app with background location.
- **Privacy by default:** locations are wiped when the search closes, and messages and media are purged 7 days after a search ends.

## Engineering

- Node backend (REST + WebSocket), with no paid map keys
- About 4,000 lines of code and 12 test files, including a full end-to-end drill (a dispatcher plus 3 units)

## Why the source is private

The app belongs to the volunteer team and handles sensitive data: members' phone numbers, missing-person details and live locations. Team codes and setup details live in the repo. Publishing it is the team's decision, not mine. Happy to demo it.
