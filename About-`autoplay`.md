## autoplay

Start playback automatically with the `autoplay` attribute: 

  `<audio autoplay src="chapter.mp3">`

However, autoplay will be denied if the browser determines the page does not have permission. The browser usually determines this by whether the user interacted with the page first or not. 

In our case, the user can be going from chapter to chapter and the playback should be continuous. So after they start playback on one page, the desired behavior is that playback continues automatically as the pages advance, without requiring the user to first interact with the page. 

### Autoplay examples

1. [Server permissions policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy/autoplay), autoplay specified on element: [incandescent-naiad](https://incandescent-naiad-5ad8e1.netlify.app/)
2. With no permissions policy, autoplay specified on element: [unique pie](https://unique-pie-e76531.netlify.app/)
3. No permissions policy, set autoplay with scripting: [grand raindrop](https://grand-raindrop-d1a27d.netlify.app)
4. Automatically load the next page: [splendid mooncake](https://splendid-mooncake-52bafc.netlify.app)

In the case of using a permissions policy, this [_headers](https://docs.netlify.com/routing/headers/#syntax-for-the-headers-file) file was used: 

      /*
        Permissions-Policy: autoplay=*

However, the permissions policy was found to make no difference.

What made a difference was going into each browser's settings and specifically enabling autoplay for each site. After that, every browser tested (Chrome [128](https://chromereleases.googleblog.com/2024/08/stable-channel-update-for-desktop_28.html), Firefox [129](https://www.mozilla.org/en-US/firefox/129.0.2/releasenotes/), and Safari [17.6](https://developer.apple.com/documentation/safari-release-notes/safari-17_6-release-notes)) works with all the examples given here. It is also worth noting that permissions are granted by the browsers on the root domain level, not per-resource.