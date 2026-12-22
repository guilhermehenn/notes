# Notes

Note-taking web app built with Node.js, Express, Handlebars and MongoDB: create, read, edit and delete notes. Back-end study project from August 2024.

## Built with

- Node.js 22 and Express 4
- Handlebars views (express-handlebars)
- MongoDB, through the official Node.js driver
- Bootstrap 5.3, loaded from a CDN
- nodemon, to restart the server on every change

## What it does

| Route | Action |
| --- | --- |
| `GET /` | Home page with the list of notes |
| `GET /notes` | Form to create a note |
| `GET /notes/:id` | Shows one note |
| `GET /notes/edit/:id` | Form to edit a note |
| `POST /notes` | Creates a note |
| `POST /notes/update` | Saves the changes to a note |
| `POST /notes/delete` | Deletes a note |

## Run locally

1. Install Node.js 22. With [nvm](https://github.com/nvm-sh/nvm):

   ```bash
   nvm install 22
   ```

2. Install MongoDB Community Server by following the [official guide](https://www.mongodb.com/docs/manual/installation/) for your system, and start it:

   ```bash
   sudo systemctl start mongod
   ```

3. Clone the project and install the dependencies:

   ```bash
   git clone https://github.com/guilhermehenn/notes.git
   cd notes
   npm install
   ```

4. Start the app:

   ```bash
   npm run notes
   ```

5. Open <http://localhost:8000> in your browser.

The app connects to `mongodb://localhost:27017/notesDb`, set in `db/connection.js`.

## License

[MIT](LICENSE)
