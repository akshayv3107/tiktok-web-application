
# TikTok-like Web Application

A social video feed clone prototype built using TypeScript and modern web frameworks, focused on performance, media rendering, and state management.

## Features
- Infinite video feed with lazy loading  
- Like/dislike, share UI interactions  
- Responsive layout optimized for web  
- Modular component architecture  

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React / Next.js / TypeScript | UI & routing |
| Styling | CSS Modules / Tailwind / Styled Components | Presentation |
| State Management | React Context / Zustand / Redux | Data flow |
| Media Handling | Video tag, lazy-load, intersection observers | Efficient video rendering |
| API / Backend | Express / Node.js / Mock services | Video metadata & upload APIs |
| Authentication | JWT / session | User login & state |
| Tooling / Build | Vite / Webpack / tsconfig | Build & bundling |
| Deployment | (Your host or cloud) | Web hosting |

## Insights & Learnings
- Managed video streaming and rendering optimization  
- Architected modular components for reusability  
- Balanced state updates and UI performance  
- Handled asynchronous data fetching & caching

## Run Locally

```bash
git clone <repo-url>
cd tiktok-web-application
pnpm install
pnpm dev
