# Developing Locally

Launch Dev environment (Jekyll Server/Browser-Sync/Website) with `gulp`. Right now, `gulp` is really only used for BrowserSync on the local development. It isn't used for the final build until I see a better reason to use it.

## BrowserSync

This site uses [BrowserSync](https://browsersync.io/) for developing.

- It keeps the browsers in sync so I can code in my VM and sync across to my physical machine/mobile devices for the results.
- It syncs any changes immediately (usually..) to all devices and refreshes the webpage when a change is detected.
