This repository is intended to be deployed as a single page app through a provider like CloudFlare Pages or GitHub Pages. Here's the information required to deploy:

* **Build command**: `npm run build`
* **Build output directory**: `/dist`
* **Root directory**: `/`

The following environment variables must be set:

* **VITE_AUTH0_AUDIENCE**: The `identifier` value from the Auth0 API configured to access the Auth0 Management API
* **VITE_AUTH0_CLIENT_ID**: The `Client ID` value from the Auth0 application
* **VITE_AUTH0_CLIENT_SECRET**: The `Client Secret` value from the Auth0 application
* **VITE_AUTH0_DOMAIN**: The `Domain` value from the Auth0 application

The following environment variables can be used to configure the behaviour of the deployed application:

* **VITE_AUTO_CLEAR_UPDATE_INTERVAL_MINUTES**: Time, in minutes, it takes for received flight plans to automatically clear their new or updated visual state

## Deploying via Docker

This repo can also be deployed via Docker using the published Docker image.