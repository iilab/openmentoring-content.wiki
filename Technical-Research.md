# Background

## Mobile Tor Browser Capabilities

### Orweb

JS is disabled by default.  When enabled, the following HTML5/modern browser features definitely don't work:

* pointer events
* web notifications
* WebRTC (or anything peer-to-peer)
* Drag and drop
* Clipboard access
* Web Cryptography API
* CSP 1.1 (1.0 is understood)
* Seamless iframes
* Any video other than H.264 or WebM with VP8
* Web Audio API
* HTML5 picture/srcset
* Service workers
* Content & Scheme handlers
* **Local Storage** (Session storage works, and IndexedDB appears to be understood)

CSS3 Selectors appear to be fully supported, as are Media Queries. Background/element clipping appear to have some issues, but otherwise styling appears to be fully-capable as tested by loading the [Bootstrap 3](http://www.getbootstrap.com) page and browsing the documentation. 

### Orfox

**Javascript**

**Linked Assets**

**State Saving**

## Desktop Tor Browser Capabilities

### Tor Browser

JS is enabled by default, although NoScript is easy to enable and often used.  When JS is enabled, the following HTML5/modern browser features definitely don't work:

* pointer events
* WebRTC (or anything peer-to-peer)
* Drag and drop
* CSP 1.1 (1.0 is understood)
* Seamless iframes
* Any video other than H.264, WebM, or Ogg Theora
* Service workers
* **LocalStorage persists across windows and tabs, but resets on browser restart**

CSS3 Selectors appear to be fully supported, as are Media Queries. Styling appears to be fully-capable as tested by loading the [Bootstrap 3](http://www.getbootstrap.com) page and browsing the documentation. 

# Potential App Capabilities

## Content Search

### Client-side Options

* [Lunr](http://lunrjs.com/) - Javascript-based search
* [Fuse](http://kiro.me/projects/fuse.html) - An alternative js option
* [CSS3-based search](http://www.redotheweb.com/2013/05/15/client-side-full-text-search-in-css.html)

## Saving Site Browsing History

## Notifications/Alerts

## Content Module Formats

## Content Sharing

## Content Editing