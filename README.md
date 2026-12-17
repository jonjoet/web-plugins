# Personal web plugins

- [JBrowse: Genome sequence search](jbrowse-sequence-search/README.md) — a
  JBrowse Web/Desktop 4.3.x plugin (v0.1.1) that searches every sequence of an
  assembly for a DNA sequence (both strands, overlapping matches, and optional IUPAC
  codes) and shows the matches as a clickable list with Previous/Next plus a
  results track. One versioned JavaScript file, served from the Pages site at
  `jbrowse-sequence-search/<version>/` or from your own server. Tested in
  JBrowse Web 4.3.0 and Desktop 4.3.0. See the
  [deployment guide](jbrowse-sequence-search/DEPLOYMENT.md).
- [Trello: Overdue Checklist Items](trello-check-date/README.md) — a read-only
  checklist table preview (v0.2.1) for selected-board or all-board scans, with
  active, dated, and overdue filters and current-tab or new-tab card navigation.
  Filters and current-tab navigation have been confirmed in live single-board
  use. Collection completeness and broader live acceptance remain pending.
  The Power-Up is privately registered in a workspace and does not appear
  in Trello's public directory. The hosted connector has Jonathan's API key
  built in. To use your own key, follow the [setup guide](trello-check-date/SETUP.md)
  to register the Power-Up in your workspace, deploy your own copy, and
  set its hosting origin as the allowed origin for your key.

Both plugins are published together on [GitHub Pages](https://jonjoet.github.io/web-plugins/)
by [Plugin site (GitHub Pages)](.github/workflows/pages.yml).
The same site can be served from your own machine with
[Docker Compose](site/README.md) (configurable host address and ports).
Each plugin also has a checks-only workflow for pull requests.

## License

[MIT](LICENSE)
