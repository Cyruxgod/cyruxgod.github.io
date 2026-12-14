# CYRUX Gaming Portfolio

A static export of the portfolio for GitHub Pages. Publish the contents of this directory as the site root. The existing ChatGPT Sites publication is unchanged.

- index.html: full portfolio, styles, interactions, game details, and public statistics display.
- intro-speed.mp4: five-second cinematic intro, local to the site.
- .nojekyll: allows direct static publishing.

The original Cloudflare Worker endpoint is not part of this static version. The site displays the dated fallback snapshot immediately, and attempts to update using DevStack's public browser-accessible Roblox statistics API. Its figures are sampled, not guaranteed live. If the provider is unavailable or does not return both experiences, the site retains the labeled snapshot.
