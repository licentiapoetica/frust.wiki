# f0ckm wiki

f0ckm is a self-hostable imageboard with extensive tagging, searching and filtering. Most features can be switched on or off in the config file.

## Reference

- [[Configuration]]: every option in `config.yaml`, environment variables, and the site settings stored in the database.
- [[Chat clients (bots)|Chat-Clients]]: the IRC, Telegram, Matrix and Discord bots: setup, upload triggers, commands, account linking, permissions.
- [[Scaling]]: going from one server to several: what scales already, what has to change first, in which order.
- [[Decisions]]: how f0ckm is built and changed: pull requests and checks, dependency updates, database migrations, test data.
- [[API]]: authentication, CSRF, errors and conventions shared by all endpoints.
  - [[Items, tags and uploads|API-Content]]
  - [[Account and settings|API-Account-and-Settings]]
  - [[Comments, chat and messaging|API-Social]]
  - [[Admin and moderation|API-Admin-and-Moderation]]

## Getting started

Setup instructions for production (Docker) and local development are in the [README](https://github.com/licentiapoetica/f0ckm#readme).
