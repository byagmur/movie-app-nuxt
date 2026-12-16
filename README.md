# Movie App

A movie and TV show discovery app built with Nuxt 3 and the [TMDB](https://www.themoviedb.org/) API.

## Features

### Browse popular and top-rated titles

Carousels of popular and top-rated movies and TV shows, with the rating on each poster.

![Home](docs/screenshots/home.jpg)

### Search

Search movies from a modal, with paginated results.

![Search](docs/screenshots/search.jpg)

### Details

Overview, rating, release year, runtime and trailer for every title.

![Details](docs/screenshots/detail.jpg)

### Also

- Switch between Movies and TV
- Light / dark theme

## Tech Stack

- [Nuxt 3](https://nuxt.com/) / Vue 3
- [Nuxt UI](https://ui.nuxt.com/)
- [Pinia](https://pinia.vuejs.org/)
- [Swiper](https://swiperjs.com/)

## Getting Started

Install dependencies:

```bash
pnpm install
```

Create a `.env` file in the project root with your TMDB credentials (the **API Read Access Token** from your [TMDB API settings](https://www.themoviedb.org/settings/api)):

```env
NUXT_TMDB_API_KEY=<api-key>
NUXT_TMDB_TOKEN=<api-read-access-token>
```

Start the dev server at `http://localhost:3000`:

```bash
pnpm dev
```

Other scripts:

```bash
pnpm build     # production build
pnpm preview   # preview the production build
pnpm lint      # run eslint
```
