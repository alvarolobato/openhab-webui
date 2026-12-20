# Basic UI

The Basic UI is a web interface based on Material Design Lite from Google.

## Features

- Responsive layout suitable for various screen sizes
- AJAX navigation
- Live update

## Configuration

```
org.openhab.basicui:defaultSitemap=demo
# Icons can be disabled
org.openhab.basicui:enableIcons=true
# Icons can be shown as PNG or SVG images
# Default: PNG
org.openhab.basicui:iconType=svg
```

## Webview with automatic height

By default a `Webview` widget has the fixed height set by `height=` in the sitemap. A page shown in it can opt in to follow its own content height by adding this to its `<head>`:

```html
<meta name="openhab-webview-height" content="auto">
```

The sitemap `height=` stays as the initial/reserve height. Without the meta nothing changes.

- Same-origin pages are observed directly and the frame grows and shrinks with the page.
- When the mode is active Basic UI sets `data-openhab-webview-height="auto"` on `<html>` and dispatches a `openhab-webview-height` event on the page's `window`, so the page knows it must not stretch to fill the frame.
- Pages from another origin can use `postMessage` to `window.parent`: `{type: "openhab-webview-height", height: <css px>}`. Basic UI asks with `{type: "openhab-webview-height-request"}` after every load and answers once per document with `{type: "openhab-webview-height-ack"}`; the page may re-send its height until it gets the ack.
- The height is capped at the larger of 4 screen heights and the sitemap height and frozen (with a console warning) if the page grows along with its frame, for example with `height: 100vh`, or if the height oscillates.

## Accessing Sitemaps

The Basic UI has a default layout showing all things and their corresponding items. You may create your own sitemaps and access them through the basic UI in 2 ways.

1. Set the default sitemap via the UI via Settings -> Basic UI -> Configure, and set the Default Sitemap name.

2. Passing the "sitemap" parameter to the URL used to access the server.

Examples:

1. http://hostname:8080/basicui/app is a valid URL to load your default sitemap or to get a page listing all defined sitemaps when no default sitemap is configured.
2. http://hostname:8080/basicui/app?sitemap=sitemapname is a valid URL to load a particular sitemap.
3. http://hostname:8080/basicui/app/ is an invalid URL due to trailing slash.
4. http://hostname:8080/basicui/app?sitemap=sitemapname/ is an invalid URL due to trailing slash.

## Screenshots:

[![Screenshot 1](doc/screenshot-1.png)](doc/screenshot-1-full.png)
[![Screenshot 2](doc/screenshot-2.png)](doc/screenshot-2-full.png)

