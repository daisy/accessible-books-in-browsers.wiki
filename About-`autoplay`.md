## autoplay

Start playback automatically with the `autoplay` attribute: 

  `<audio autoplay src="chapter.mp3">`

However, autoplay will be denied if the browser determines the page does not have permission. The browser usually determines this by whether the user interacted with the page first or not. 

In our case, the user can be going from chapter to chapter and the playback should be continuous. So after they start playback on one page, it should continue automatically as the pages advance, without requiring them to first interact with the page. 

In theory, this is set on the server with via a Permissions Policy. In practice, browsers don't (yet?) factor that in.

### Experiments using Netlify hosting with Chrome and Firefox

#### With permissions policy

See the site: [incandescent-naiad](https://incandescent-naiad-5ad8e1.netlify.app/)

The server is configured to serve the page with autoplay permissions. This [_headers](https://docs.netlify.com/routing/headers/#syntax-for-the-headers-file) file was used: 

      /*
        Permissions-Policy: autoplay=*

| Browser | Version | Autoplay |
|---------|---------|----------|
| Chrome | [128](https://chromereleases.googleblog.com/2024/08/stable-channel-update-for-desktop_28.html) | No | 
| Chrome with sound=allowed [1] for this site | [128](https://chromereleases.googleblog.com/2024/08/stable-channel-update-for-desktop_28.html) | Yes |
| Firefox | [129](https://www.mozilla.org/en-US/firefox/129.0.2/releasenotes/) | Reports that autoplay is restricted <br> "```Autoplay is only allowed when approved by the user, the site is activated by the user, or media is muted.```"

1. Paste this URL to go to the site's settings, Github won't allow it as a link.  
```chrome://settings/content/siteDetails?site=https%3A%2F%2Fincandescent-naiad-5ad8e1.netlify.app)```

#### With no permissions policy

See the site: [unique pie](https://unique-pie-e76531.netlify.app/)

No `_headers` file was uploaded to the server so no permissions policies are being set/requested.

| Browser | Version | Autoplay |
|---------|---------|----------|
| Chrome | [128](https://chromereleases.googleblog.com/2024/08/stable-channel-update-for-desktop_28.html) | No | 
| Chrome with sound=allowed[2] for this site | [128](https://chromereleases.googleblog.com/2024/08/stable-channel-update-for-desktop_28.html) | Yes |
| Firefox | [129](https://www.mozilla.org/en-US/firefox/129.0.2/releasenotes/) | Reports that autoplay is restricted <br> "```Autoplay is only allowed when approved by the user, the site is activated by the user, or media is muted.```"

2. ```chrome://settings/content/siteDetails?site=https%3A%2F%2Funique-pie-e76531.netlify.app```

### Setting dynamically

`autoplay` can be set dynamically after the page loads, as shown here: [grand raindrop](https://grand-raindrop-d1a27d.netlify.app/). 

The page will start audio playback automatically if the user has changed their site settings to allow it via `chrome://settings/content/siteDetails?site=https%3A%2F%2Fgrand-raindrop-d1a27d.netlify.app`. 

The above site does not use any custom headers on the server because, as shown above, those don't seem to have an impact. 