# NTU Circles

**Beyond Binary Hackathon · February 2026 · Top 9 / Special Mention**

NTU Circles is a team-built campus prototype that helps students find people to spend time with. A student can discover an activity nearby, join it and chat with the group before meeting. We designed this experience to make starting conversations easier and help students feel less isolated on campus.

## How students use it

### SideQuest

Students can browse a campus map, filter meetups by category and date, and create or join activities. Group chat and unread indicators help participants coordinate. The map clusters nearby activities so students can explore busy locations.

- [Map, meetups and real-time chat](src/pages/SideQuest.tsx)
- [Sign-up and sign-in](src/pages/AuthPage.tsx)

### QuestBreak

Students can use guided reflection prompts, save journal entries and filter past responses by month. The prototype also includes motivational quotes and a directory of support resources.

- [Guided reflections](src/pages/Reflections.tsx)
- [Motivational quotes](src/pages/MotivationQuotes.tsx)
- [Support directory](src/pages/SelfHelpResources.tsx)

## Implementation

| Component | Implementation |
| --- | --- |
| Interface | React, TypeScript and Vite |
| Campus discovery | Google Maps JavaScript API, geocoding and marker clustering |
| Accounts | Supabase Auth and a student email domain check in the sign-up interface |
| Chat | Supabase database tables and real-time subscriptions |
| Reflection and quotes | Supabase function calls for daily prompts and quotes |

## Local development

With Node.js and npm installed, run the following commands from the repository root.

```sh
npm install
npm run dev
```

For a working deployment, configure your own Supabase project using `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. The app also depends on the database schema, authentication settings and backend functions for maps, quotes and reflections. Installing frontend packages alone will only start the development environment.

## Scope

This hackathon prototype demonstrates a way to encourage interaction. Its impact on student wellbeing has not been measured. A deployment would require review of moderation, location privacy, access controls and handling of personal reflections.

## Team

Darren Ang, Hanson Tan, Harihar Narayan, Harshini YP and Wayne Ong.
