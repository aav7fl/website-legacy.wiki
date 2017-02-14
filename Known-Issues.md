# Issues

- `gulp` won't always regenerate the CSS on all pages with the `--incremental` flag being used because of the way Jekyll looks for changes in files while not testing for `{% include %}`. 