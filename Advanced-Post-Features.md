## Videos 

AMP has a special way to embed videos as opposed to a normal HTML5 implementation. In order to insert a video into a blog post, it must be correctly generated for both website layouts.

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

## Images

Images that are immediately followed by an em tag will be considered captions and shown as such with CSS.

**Example:**

`![Image alt text](/assets/img/2016/03/comparison.jpg)*This is a caption*`

**Result:**

![Example](https://cloud.githubusercontent.com/assets/3487107/22947387/cb4124d0-f2c8-11e6-9edb-30f63c64bce7.png)

## Post Frontmatter Tags

### SEO

### AMP

```
amp:
  - Video
  - Youtube
```