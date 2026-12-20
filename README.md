# Dare 2B Fit Gym OS

A static, responsive gym management prototype for Vercel. The dashboard includes owner-focused charts for revenue vs expenses, lead pipeline, weekly attendance, revenue mix, plus collections, member renewals, class occupancy and daily attention items.

## Deploy

1. Extract this ZIP.
2. Import the extracted folder into a Vercel project (or deploy the folder with the Vercel CLI).
3. Use the project root as the static site root. No build command or environment variables are needed.

`index.html` is the site entry point. `vercel.json` supplies static hosting configuration.

## Demo and data

The application is a front-end prototype. Sample records and totals are fictional and labeled in the interface. New records save to browser local storage and CSV export downloads the currently selected module's records. Data is local to one browser and is not shared across devices or users. There is no server authentication, database, payment processing, messaging, or Instagram connection. Replace sample values and connect an appropriate backend before using it for live gym operations.

Business identity and contact details can be updated in the page source; plan and tax examples are placeholders and should be configured for the gym.
