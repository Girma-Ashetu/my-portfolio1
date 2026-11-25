# Girma Ashetu — Portfolio prototype

An earlier React and Vite portfolio with an Express API and MySQL storage. For the newer codebase and its setup guide, see [my-portfolio](https://github.com/Girma-Ashetu/my-portfolio).

## Run locally

1. Install Node.js 18 or later and MySQL.
2. Run `npm ci` from the repository root. The root install script also installs and builds the client.
3. Create a local database and apply [schema.sql](schema.sql). Set `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and `JWT_SECRET` in your local environment.
4. Run `npm start` for the Express server. Use `npm run dev` to run the API and Vite development servers together.

The client source is under [client](client). The API entry point is [server.js](server.js).
