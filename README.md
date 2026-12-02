# Live Score assets

Competition logos for the [Live Score](https://github.com/dev-rodrigotavares/gnome-live-scores)
GNOME Shell extension. They are not shipped in the extension: it downloads
each one from a fixed commit of this repository the first time it is needed,
checks its SHA-256 and keeps it, so a file here must never change in place.
To change a logo, add a new commit and update the commit id and hashes in
the extension's `competitions.js`.

Each file is `competitions/<ESPN league id>.png`, 64 px, transparent,
padded to a square.

The logos are trademarks of their respective owners and are not covered by
any licence of this repository. This project is not affiliated with or
endorsed by them. To request the removal of a logo, open an issue.
