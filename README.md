# Oyede Development Union

Community website for the Oyede Development Union, which connects people from Oyede around the world.

## What's inside

- Public pages for news, events and the photo gallery
- Admin tools for members, chapters, events, news and the gallery
- Separate dashboards for chapter admins

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, Supabase.

## Run it locally

You need Node.js 22.12 or later.

```bash
npm install
npm run dev
```

Open [localhost:8080](http://localhost:8080).

The Supabase project address is set in `src/integrations/supabase/client.ts`. Use your own project for development.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Check code style |

## Project structure

```text
src/pages/          Pages
src/components/     Page sections and admin tools
src/integrations/   Supabase client and types
supabase/           Supabase project files
```
