# Issues

- `gulp` won't always regenerate the CSS on all pages with the `--incremental` flag being used because of the way Jekyll looks for changes in files while not testing for `{% include %}`. 
- FastImage doesn't know about the images on my webpage during the first build because they don't exist yet, and the SEO tags don't know the full AMP layout on until the second build (or so it seems). Therefor, the website must be built twice after a clean install. This is handled with `rake build` and the Travis-CI build script.
- `Deprecation: posts.each should be changed to posts.docs.each.` during build process. This is because `jekyll-sitemap` is using an older version of `jekyll-last-modified-at` (0.3.4). `jekyll-last-modified-at` needs to update its `jekyll` version dependency to `3.3.0` before `jekyll-sitemap` can update its dependency requirement (and remove this warning). 
