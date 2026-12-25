# Travel Country Guide

A React and Vite project for exploring country data. It separates the work of fetching country information, filtering results and saving personal lists in the browser.

## Where to find each feature

The project is in development. The default branch shows the landing page and navigation. The features below are on separate branches and are not yet integrated into a single app.

| Branch | What to explore |
| --- | --- |
| [main](https://github.com/Iammar2005/TravelCountryGuide/tree/main) | Page structure and navigation layout |
| [feature/core-app](https://github.com/Iammar2005/TravelCountryGuide/tree/feature/core-app) | REST Countries API requests, country cards, search and loading states |
| [feature/favorites-wishlist](https://github.com/Iammar2005/TravelCountryGuide/tree/feature/favorites-wishlist) | Components and localStorage helpers for favourites and wishlists |

## Run the search version locally

Install Git, Node.js and npm, then run the following commands.

```sh
git clone --branch feature/core-app https://github.com/Iammar2005/TravelCountryGuide.git
cd TravelCountryGuide
npm install
npm run dev
```

Open the local URL printed by Vite. Country data requires an internet connection. The app requests a limited set of fields including name, capital, region, population and flag.

Run `npm run lint` to check the code or `npm run build` to create a production build.
