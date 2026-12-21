# Creative Universe Legacy

Laravel API and the prebuilt Next.js frontend retained for the Creative Universe transition. KV Retail is available at `/kv-retail/` and uses `/api/v1/kv-retail`.

## Local pilot

- Use PHP 8.4 and install PHP dependencies from `composer.lock` with `composer install`. PHP 8.5 was observed emitting deprecation notices into API responses in the legacy configuration.
- Create a local `.env` from `.env.example`, generate a local app key and configure a disposable database. Check the database target before running migrations. Use local-only credentials for the pilot.
- Serve `public/` as the document root. Serve the exported HTML and `/_next/` assets directly, and route `/api/`, `/sanctum/`, and `/up` to Laravel.
- The smoke check used SQLite and synthetic users. It does not validate the historical MySQL database, Doran identity integration, or embedding in the new portal.

Live environment files, runtime logs, uploads, hosting copies, and operational data are not part of this repository.
