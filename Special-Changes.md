# Special changes made to the website

Here are some special or unusual changes made to the website to satisfy certain needs, such as faster delivery, better search engine optimization, or special webpage implementation.

## Cloudflare

My website is currently set up to run through Cloudflare, which allows me a fast webpage delivery, secure connection over HTTPS, minimized/gzip content, and other small web improvements. These improvements allow me to score highly on [Google's PageSpeed Tool](https://developers.google.com/speed/pagespeed/insights/?hl=en&url=https%3A%2F%2Fwww.kyleniewiada.org%2F)

A [setup guide](https://blog.cloudflare.com/secure-and-fast-github-pages-with-cloudflare/) can be found on Cloudflare's blog.

## Plugins

At the time of this writing, the Jekyll SEO Tag and Sitemap generator did not work well with the AMP version of my website. I had to implement changes that would ignore certain paths for the sitemap generator, and include more metadata in the JSON-LD SEO Tag. These pull requests are being reviewed. For the time being, I am running modified versions of these plug-ins locally that include my changes.

## Video filter, amp filter

# title tag filter seo

# CSS Preload/script

## Testing

