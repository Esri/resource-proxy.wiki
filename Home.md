# Resources for proxy _users_

* This repo :)
* https://developers.arcgis.com/javascript/latest/guide/proxies/index.html
* https://developers.arcgis.com/javascript/3/jshelp/ags_proxy.html

# Resources for proxy _developers_

* https://www.mnot.net/blog/2011/07/11/what_proxies_must_do
* https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
* https://tools.ietf.org/html/rfc2616#section-8.1.3

# Resources for contributors

### Steps for tagging a release

1. bump the version number (2 locations in each of the 3 proxies) and update the CHANGELOG to describe what has been fixed/added
2. either commit the changes above directly to `master` or create a PR for review
3. in [/releases](https://github.com/Esri/resource-proxy/releases), click <kbd>Draft a new release</kbd>
4. copy in the info from the CHANGELOG and use `v` as a prefix for the tag version, but _not_ the release title

```
Tag version:
v1.0.0
Release title:
1.0.0
Release description:
### Fixed

- (DotNet) fixed a _really_ bad bug [#1](https://github.com/Esri/resource-proxy/issues/1)
``` 
