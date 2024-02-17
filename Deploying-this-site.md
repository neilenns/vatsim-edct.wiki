This repository is intended to be deployed as a single page app through a provider like CloudFlare Pages or GitHub Pages. Here's the information required to deploy:

| Setting | Value |
| - | - |
| Build command | `npm run build` |
| Build output directory | `/dist` |
| Root directory | `/` |

The following environment variables must be set:

| Variable | Description |
| - | - |
| VITE_AUTH0_AUDIENCE | The `identifier` value from the Auth0 API configured to access the Auth0 Management API |
| VITE_AUTH0_CLIENT_ID | The `Client ID` value from the Auth0 application |
| VITE_AUTH0_CLIENT_SECRET | The `Client Secret` value from the Auth0 application |
| VITE_AUTH0_DOMAIN | The `Domain` value from the Auth0 application |
| VITE_SERVER_URL | The URL to the backend service (deployed from [vatsim-plan-verifier](https://github.com/neilenns/vatsim-plan-verifier)) that provides the VATSIM data |

The following environment variables can be used to configure the behaviour of the deployed application:

| Variable | Description | Default | 
| - | - | - |
| VITE_AUTO_CLEAR_UPDATE_INTERVAL_MINUTES | Time, in minutes, it takes for received flight plans to automatically clear their new or updated visual state | 5 |