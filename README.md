# Domain-Driven Design in Node.js

An unfinished sketch of a user account service, written to explore domain-driven design with Koa, Mongoose and Awilix.

**It does not run.** Several files it imports were never added, including the logger, auth and error-handling modules. Read it for the structure.

## Structure

| Folder | Layer |
| --- | --- |
| `src/domain/` | Entities and their rules, with no framework code |
| `src/app/` | Use cases such as creating a user, and event listeners |
| `src/infra/` | MongoDB connection, Mongoose models and a repository |
| `src/interfaces/http/` | Koa server, routes and controllers |
| `src/container.js` | Wires the layers together with dependency injection |

## Ideas explored

- **Dependencies are injected** through Awilix, so use cases don't import the database.
- **A repository wraps Mongoose**, which keeps queries out of the use cases.
- **Use cases emit events:** `CreateUser` emits `USER_CREATED`, so side effects stay in listeners.
