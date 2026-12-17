# Personal web plugins

Static browser plugins, published together on
[GitHub Pages](https://jonjoet.github.io/web-plugins/).

## JBrowse: genome sequence search

A JBrowse Web and Desktop 4.3.x plugin (v0.1.1) that searches every sequence of
an assembly for a DNA sequence, on both strands and including overlapping
matches, with optional IUPAC codes. Matches appear in a clickable list with
**Previous** and **Next**, and as a results track. It's one versioned JavaScript
file, loaded from the Pages site or your own server, and has been tested in
JBrowse Web 4.3.0 and Desktop 4.3.0.

See the [plugin README](jbrowse-sequence-search/README.md) to install and use it.

## Trello: overdue checklist items

A read-only Power-Up (v0.2.1) that lists checklist items from one board or from
all open boards, with active, dated, and overdue filters, and opens cards in
the current tab or a new one. Filtering and current-tab navigation have been
confirmed in live use on a single board. Whether all-board scans collect every
item hasn't been confirmed live yet.

The Power-Up isn't listed in Trello's public directory. You register it
privately in your own workspace. The hosted copy is built with this
repository's API key, so using it with your own key means deploying your own
copy and allowing its origin for that key. The
[setup guide](trello-check-date/SETUP.md) covers registration, deployment, and
the allowed origin, and the [Trello README](trello-check-date/README.md)
describes the Power-Up in detail.

## Hosting

Both plugins are deployed by the
[Pages workflow](.github/workflows/pages.yml). The same site can be served
locally with [Docker Compose](site/README.md), with a configurable host address
and ports. Each plugin also has a checks-only workflow for pull requests.

## License

[MIT](LICENSE)
