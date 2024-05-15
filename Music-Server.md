# tl;dr summary
- [Navidrome](https://www.navidrome.org/) is a music server that can be used with any Subsonic compatible client. We'll use this to listen to our music collection.
- [Caddy](https://caddyserver.com/) will be used as a reverse proxy in front of Navidrome, to add HTTPS.
- [beets](https://beets.io/) is a Python package that we'll use to obsessively organize our music collection. It will import files, fix metadata, and do a ton of other things.
- We'll run a bash script every hour that backs up our server to the cloud.