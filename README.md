# Travel Guide

A simple travel guide website built with Next.js, React, and Tailwind CSS. It demonstrates App Router navigation, dynamic routes, layouts, parallel routes, client-side navigation, and locally optimized images.

## Features

- Fixed navigation bar with active-route styling
- Home, destinations, and contact pages
- Dynamic destination pages for Paris, Tokyo, and New York
- Destination-specific images served with `next/image`
- Parallel route content on city pages
- Poppins font loaded through `next/font`
- Responsive utility-based styling with Tailwind CSS

## Routes

| Route | Description |
| --- | --- |
| `/` | Travel guide welcome page |
| `/destinations` | Destination selection page |
| `/destinations/Paris` | Paris city details and image |
| `/destinations/Tokyo` | Tokyo city details and image |
| `/destinations/NewYork` | New York city details and image |
| `/contact` | Contact page placeholder |

## Tech Stack

- [Next.js 15](https://nextjs.org/) - React framework and App Router
- [React 19](https://react.dev/) - UI library
- [Tailwind CSS 4](https://tailwindcss.com/) - Utility-first styling
- [Poppins](https://fonts.google.com/specimen/Poppins) - Google Font
- [ESLint 9](https://eslint.org/) - Code quality checks

## Project Structure

```text
practice-project1/
├── public/                    # Public static files
├── src/
│   ├── app/
│   │   ├── contact/
│   │   │   └── page.jsx       # Contact page
│   │   ├── destinations/
│   │   │   ├── [city]/
│   │   │   │   ├── @info/
│   │   │   │   │   └── page.jsx
│   │   │   │   ├── layout.js  # Displays the city page and info slot
│   │   │   │   └── page.jsx   # Dynamic city page
│   │   │   └── page.jsx       # Destination list
│   │   ├── globals.css        # Tailwind CSS entry
│   │   ├── layout.js          # Root layout, navigation, and font
│   │   └── page.js            # Home page
│   ├── assets/                # Destination images
│   └── components/
│       └── Nav.jsx            # Navigation component
├── jsconfig.json              # Alias configuration
├── next.config.mjs            # Next.js configuration
└── package.json               # Scripts and dependencies
```

The `@/*` import alias maps to `src/*`, allowing imports such as `@/components/Nav`.

## Prerequisites

- Node.js 18.18 or later
- npm, pnpm, yarn, or Bun

## Installation

Clone the repository, enter the project directory, and install the dependencies:

```bash
npm install
```

## Running Locally

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

The development server supports Fast Refresh, so changes in `src/app` are reflected immediately.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Next.js development server with Turbopack |
| `npm run build` | Creates an optimized production build with Turbopack |
| `npm run start` | Runs the production build |
| `npm run lint` | Runs ESLint |

## Production Build

Create and start an optimized production build:

```bash
npm run build
npm run start
```

## Next.js Concepts Demonstrated

### App Router

Pages are organized by folders under `src/app`. Folder names become URL segments, while `page.js` or `page.jsx` defines the page rendered for a route.

### Dynamic Routes

The `[city]` folder creates a dynamic route for `/destinations/:city`. `useParams()` reads the city segment on the client.

### Parallel Routes

The `@info` folder declares a parallel route slot. The city layout receives both `children` and `info` and renders them side by side.

### Client Navigation

The destination page uses `useRouter()` for programmatic navigation, while the navigation bar uses `Link` components and `usePathname()` to highlight the active route.

### Images and Fonts

Destination images are imported from `src/assets` and rendered through `next/image`. The Poppins font is loaded through `next/font/google` in the root layout.

## Deployment

This project can be deployed to any platform that supports Next.js. For a hosted deployment:

1. Push the project to a Git provider.
2. Import the repository in your hosting platform.
3. Use the standard Next.js build command.
4. Configure the project root as `practice-project1` if it is stored inside a larger repository.

Vercel is the simplest option because it is built and maintained by the Next.js team.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js App Router](https://nextjs.org/docs/app)
- [Next.js Dynamic Routes](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes)
- [Parallel Routes](https://nextjs.org/docs/app/building-your-application/routing/parallel-routes)
- [React Documentation](https://react.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
