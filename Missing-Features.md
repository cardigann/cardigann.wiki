An incomplete list of missing features compared to Jackett:

- No support for the `type` field
- No support for the `encoding` field
- No support for the `certificates` field
- `caps/categorymappings` syntax is not supported (no support for 1:1 mapping of tracker categories to newznab categories)
- No support for torznab search by imdbid (.Query.IMDBID/.Query.IMDBIDShort variables)
- No auto solving of "simplecaptchas"
- ~~No support for ReCAPTCHA~~ (loophole closed, no longer supported by jackett either)
- No support for login/submitpath
- No support for login/captcha
- No support for login/selectors
- No support for login/selectorinputs
- No support for login/getselectorinputs
- No support for search/paths
- No support for search/keywordsfilters
- No support for search/error
- No support for search/filters (andmatch filter)
- No support for non-direct downloads (`download` block)
- No support for optional selector blocks
