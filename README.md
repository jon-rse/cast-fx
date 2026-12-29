# Cast FX

Cast FX is a web page that shows the connections between the people who make movies.
Search for a movie or an actor. Then select people and see the films that they share.

The app gets its data from [Wikidata](https://www.wikidata.org/) with the
[Wikidata Query Service](https://query.wikidata.org/). There is no key and no server.

## Features

- Search for a movie or a person.
- See the cast and the crew of a movie: cast, director, writer, producer and
  cinematographer.
- Select up to 8 people. Each person gets a color.
- Timeline view: one lane for each person, with the years on the horizontal axis.
  A film that two or more people share joins their lanes.
- Network view: the people and their films as a graph that you can move and zoom.
- Shared films panel: a list of the films that two or more selected people worked on.
- Filters: only shared films, hide the current film, and films only (no TV).
- Click a film to open it in the left panel. Hold Cmd (macOS) or Ctrl and click to open
  the film on IMDb.
- Light theme and dark theme, from the setting of your operating system.

## How to use it

1. Open the page.
2. Type a movie title or a person name in the search field. For example `Heat` or
   `Al Pacino`.
3. Select a result.
4. Select one or more people in the left panel.
5. Select `Timeline` or `Network` above the chart.

## How to run it on your computer

The page is one HTML file. All dependencies come from a CDN.

Start a local web server in the directory of the repository:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

Note: Open the page with a web server. If you open the file with the `file://` scheme,
the requests to Wikidata can fail.

## How to deploy it

The workflow in `.github/workflows/pages.yml` deploys the repository to GitHub Pages.
The workflow starts for each push to the `main` branch.

To make the deployment possible, do these steps one time:

1. Open the repository on GitHub.
2. Select `Settings`, then `Pages`.
3. In `Build and deployment`, set `Source` to `GitHub Actions`.

## Structure

- `index.html` — the full application: the markup, the CSS and the JavaScript.
- `.github/workflows/pages.yml` — the deployment to GitHub Pages.
- `.nojekyll` — tells GitHub Pages to serve the files without Jekyll.
- `CLAUDE.md` — notes for AI coding agents.

## Licence

MIT. See [LICENSE](LICENSE).

## Data and limits

- The data is only as complete as Wikidata. Some films and some credits are absent.
- The query service limits the number of parallel requests. The app sends a maximum of
  four queries at the same time.
- The links to IMDb use the IMDb ID (property P345) from Wikidata. If an item has no
  IMDb ID, the app shows no link.

## Credits

- Data: [Wikidata](https://www.wikidata.org/), available with the
  [CC0 licence](https://creativecommons.org/publicdomain/zero/1.0/).
- Charts: [D3](https://d3js.org/).
