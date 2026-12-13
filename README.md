# status.dig.net (GitHub Pages deploy)

Built output of the status.dig.net site. Source lives in
`dig_ecosystem/modules/services/status.dig.net` (repo DIG-Network/status.dig.net).

To update: `node scripts/build.js` in the source repo, then copy `dist/`
here (keep CNAME, .nojekyll, README.md) and push. Note: status.json /
history.json / health.json here are the snapshots from `public/` at build time;
the AWS probe job that refreshed them is not running against this deploy.
