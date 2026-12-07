## Fresh

React Native and TypeScript starter app for iOS and Android, with tests and a project health check.

- Project page: https://sairohitp.github.io/fresh/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- React Native app for iOS and Android
- Jest test setup
- Health check report in HEALTH_CHECK.md

### Tech stack

React Native and TypeScript.

### Run locally

| Task | Command |
|---|---|
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `App.tsx` | File |
| `Gemfile` | File |
| `Gemfile.lock` | File |
| `HEALTH_CHECK.md` | File |
| `LICENSE` | License |
| `__tests__` | Folder |
| `android` | Folder |
| `app.json` | File |
| `babel.config.js` | File |
| `index.js` | File |
| `ios` | Folder |
| `jest.config.js` | File |
| `metro.config.js` | File |
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `readme.md` | File |
| `tsconfig.json` | File |

### Notes

Mobile apps do not run on GitHub Pages. Run it with `npm install`, then `npm run ios` or `npm run android`.

### License

See [LICENSE](LICENSE).
