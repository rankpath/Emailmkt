# Emailmkt deployment preview

Not a public marketplace release. Existing main branch and Render deployment are unchanged.

## Railway staging

Create a new project, add MySQL, then add the GitHub service from deployment/multi-platform. Set DATABASE_URL to ${{MySQL.MYSQL_URL}} (adjust service name), configure independent Manus credentials and a unique JWT secret, and generate a domain. The railway.json config runs migrations before deployment and checks /api/health. Confirm the predeploy command runs successfully with private database networking. Health only verifies HTTP availability, not authentication or database readiness.

## Hostinger VPS staging

Use Docker Manager or SSH on a Docker-enabled VPS. Clone this branch, copy .env.example to .env and fill in fresh credentials. Use DATABASE_URL=mysql://emailmkt:URL_ENCODED_PASSWORD@db:3306/emailmkt (adjust user/database). Run docker compose config --quiet, then docker compose up -d --build. Use a TLS reverse proxy to localhost:3000; do not publish MySQL. Back up the volume and test restoration. Run migrations with one app instance only.

## Release gates

- Build, type check and application tests.
- Verify migrations on a fresh MySQL database, login, session security, storage and template editing.
- Replace or document Manus dependencies and validate customer-specific OAuth configuration and callback URLs.
- Confirm licensing and rights to distribute source/assets; package.json declares MIT but a standalone LICENSE was not found.
- Publish a versioned container image and an image-based Compose file before adding a public Hostinger deploy button.
- Test fresh Railway and Hostinger installations with isolated data and credentials.
- Do not claim bulk email sending, campaign scheduling or SMTP support without verifying implementation.
- Do not publish Railway marketplace template until approved. No production credentials or customer data in templates.
