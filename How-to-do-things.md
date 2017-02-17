# How to:

Below are examples on how to do specific basic tasks on this website.

## Write a post

Each post should be located in the `_posts` directory and follow the [proper Jekyll naming convention](https://jekyllrb.com/docs/posts/#creating-post-files).

The post Front Matter should contain the following for all dependencies:

```
---
title: "PostTitle"
date: "2017-01-04 5:37"
dateModified: # "Will default to `date` if not specified"
comments: true # Turn on or off comments for post
image:
  default:
    url: /assets/img/2017/01/banner.jpg
    alt: Image Alt Text
    height: 400
    width: 700
published: true # Whether to publish or not
tag: "small project" # Tag used for Post Collating
meta: "Meta text used for SEO/JSON-LD"
---
```

`Image dimensions`,  `alt text`, `date`, and `dateModified` are used for the SEO tags and amp-jekyll generation. 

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

---

### To run all tests

`$ rake test`

or 

`$ rake` (which defaults to `$ rake test`)

>  `$ rake build` will build execute `bundle exec jekyll build` **twice**, because in a fresh deploy the images need to exist in the `_site` directory before `amp-jekyll` can use `Fastimage` to determine the image dimensions and generate the AMP webpages correctly. 

### To run specific tests

To run AMP Validator

`$ rake amp`

To run HTML Proofer

`$ rake html_proofer`

To run RuboCop

`$ rake rubocop`
