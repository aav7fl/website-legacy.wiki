# How to:

Below are examples on how to do specific basic tasks on this website.

## Write a post

Each post should be located in the `_posts` directory and follow the [proper Jekyll naming convention](https://jekyllrb.com/docs/posts/#creating-post-files).

The post Front Matter should contain the following for all dependencies:

```
---
title: "PostTitle"
date: "2017-01-04 5:37" 
comments: true # Turn on or off comments for post
image:
  path: /assets/img/2017/01/banner.jpg
  height: 400
  width: 700
alt: Image Alt Text 
tag: "small project" # Tag used for Post Collating
description: "Meta text used for SEO/JSON-LD"
---
```

`Image dimensions` and `date` are used for the SEO tags and amp-jekyll generation. 

`alt` (image alt) tags are not a valid JSON-LD attribute; It is placed outside of the image object or else it interferes with JSON-LD SEO image object generation.

## Travis-CI

[Travis-CI](https://travis-ci.org/)

Travis-CI pulls code from the main branch (`source`), builds the website, runs tests, [and if it passed] it pushes the generated `_site` directory to `master` for GH-Pages.

Travis-CI setup was completed largely following a blog post from [Savas Labs](http://savaslabs.com/2016/10/25/deploy-jekyll-with-travis.html).

- Looks for changes in the `source branch`
- Builds the website
- Runs all tests
- If all tests pass
  - it will deploy `_site` contents to the `master branch` (Which is my GH-PAGES branch).
- Else
  - it will fail the build, notify me, and not update the website/master branch.

Travis-CI will check if all of my PRs will build before I am allowed to merge them with the `source branch`.

Travis-CI build script `_scripts/build.sh`
Travis-CI test script `_scripts/run-tests.sh`

## Test

Website testing uses Ruby/Rake (which executes a node.js package for the amp-validatior test).

Testing features:
- [RuboCop](https://github.com/bbatsov/rubocop): A Ruby static code analyzer, based on the community Ruby style guide. 
- [HTML Proofer](https://github.com/gjtorikian/html-proofer): Test your rendered HTML files to make sure they're accurate.
- [AMP Validator](https://www.npmjs.com/package/amp-validator): A command line tool for validating AMP HTML pages.
- [Google Structured Data Testing Tool](https://search.google.com/structured-data/testing-tool/u/0/): A service used to validate the SEO JSON-LD found on each valid webpage using RSpec.

---

### To run all tests

`$ rake test`

or 

`$ rake` (which defaults to `$ rake test`)

>  `$ rake build` will build execute the build **twice**, because in a fresh deploy the images need to exist in the `_site` directory before `amp-jekyll` can use `Fastimage` to determine the image dimensions and generate the AMP webpages correctly. The output is suppressed on the first build to keep the console clean, and turned back on for the second build.

### To run specific tests

To run AMP Validator

`$ rake amp`

To run HTML Proofer

`$ rake html_proofer`

To run RuboCop

`$ rake rubocop`

To run Google Structured Data Testing Tool

`$ rake json`

## Favicons

Favicon sets (like Apple-Touch-Icon) were added using [RealFaviconGenerator](https://realfavicongenerator.net/)