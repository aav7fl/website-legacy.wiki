# Special changes made to the website

Here are some special or unusual changes made to the website to satisfy certain needs, such as faster delivery, better search engine optimization, or special webpage implementation.

## Cloudflare

My website is currently set up to run through Cloudflare, which allows me a fast webpage delivery, secure connection over HTTPS, minimized/gzip content, and other small web improvements. These improvements allow me to score highly on [Google's PageSpeed Tool](https://developers.google.com/speed/pagespeed/insights/?hl=en&url=https%3A%2F%2Fwww.kyleniewiada.org%2F)

A [setup guide](https://blog.cloudflare.com/secure-and-fast-github-pages-with-cloudflare/) can be found on Cloudflare's blog.

## AMP

I implement AMP ([Accelerated Mobile Pages](https://www.ampproject.org/)) into the website blog pages using [amp-jekyll](https://github.com/juusaw/amp-jekyll) to make the website more mobile friendly. It also requires a special layout, and special CSS to make everything fit within the official guidelines.

## Plugins

At the time of this writing, the Jekyll SEO Tag and Sitemap generator did not work well with the AMP version of my website. I had to implement changes that would ignore certain paths for the sitemap generator, and include more metadata in the JSON-LD SEO Tag. These pull requests are being reviewed. For the time being, I am running modified versions of these plug-ins locally that include my changes.

## Video include/amp-check include

I've implemented two special `includes` to handle situations that would interfere with the AMP layout.

### Videos

The first is handling videos in blog posts. This was a quick and dirty method that I created to handle my use cases. 

AMP has a special way to embed videos as opposed to a normal HTML5 implementation. In order to insert a video into a blog post and have a correctly generated for both website layouts, perform the following.

On the blog post frontmatter, if there is a YouTube video include:

```
amp:
  - YouTube
```

If there in an embedded video file, include: 

```
amp:
  - Video
```

This information is used to build the `<head>` in the `AMP Page` whether to include the special JS files needed to play videos.

To insert a video into the post, use one of the following excerpts.

For a YouTube video:
```
{% include video.html
  type="YouTube"
  src="https://www.youtube.com/embed/dQw4w9WgXcQ"
%}
```

For an embedded video file:
```
{% include video.html
  src="/assets/files/2016/03/bug_example.mp4"
  poster="/assets/files/2016/03/bug_example_poster.png"
  controls="loop"
%}
```

If special control options are known for the embedded video player, they can be used in the `controls=` option above.

### Regular AMP Checks

`_includes/amp-check.html` was intended to be a file that handled other minor needs for the AMP layout. Currently, it handles an issue with `Jekyll SEO Tag`. The `<title>` tag is already used in the `amp.html` layout, or used in a different way in other places on the website, so this removes the duplicate `title` tag found in the generated `SEO Tag`. 

>  i.e. Adding the page number with paginator onto the title tag, the `SEO Tag` will create a duplicate `<title>` tag that not desired. 

This include will remove the `<title>` tag (or any specified tag inside of this file) listed inside of the generated `SEO Tag`.

## CSS Preload/script

Someday, `<link rel="preload">` might be used to call the noncritical.css stylesheet in all web browsers. For now, [not enough browsers](http://caniuse.com/#feat=link-rel-preload) support it. So there is a JavaScript implementation in the footer to load it asynchronously as a fallback. 

## Testing

Most of the testing is done with Ruby, but the only official command line testing tool to validate AMP is a [node.js package](https://www.npmjs.com/package/amphtml-validator). To stay within Ruby, a shell command is launched that runs the node package on the AMP directory and propagates a failure if the test fails.