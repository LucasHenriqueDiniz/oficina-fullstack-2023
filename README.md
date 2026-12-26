# Full stack workshop, 2023

<img src=".github/shelf.webp" alt="The bookshelf: five example books with their covers, and a card to add another" width="100%" />

A bookshelf built during the basic full stack workshop of [Engenharia do Futuro](https://www.linkedin.com/company/engenharia-do-futuro/), in August 2023. The page lists the books and adds new ones, and the API also edits and removes them.

[Lucas Silva Ennes](https://github.com/Schukuratsu) made the backend and I made the frontend. The repository is archived: it stays as it was at the end of the workshop.

## Running it

The API needs Python 3.10 or newer and [Poetry](https://python-poetry.org). The example books are already in its SQLite file.

```bash
cd server
poetry install
poetry run task db-upgrade
poetry run task dev        # http://localhost:5000
```

The page, in another terminal, needs Node:

```bash
cd web-client
npm install
npm run dev
```

## How it was made

- **`server/`**: Flask with Flask-RESTX and SQLAlchemy. The routes are in `app/controller`, the rules in `app/service` and the table in `app/model`.
- **`web-client/`**: React and TypeScript with Vite and Ant Design.

## License

[MIT](LICENSE)
