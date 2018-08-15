# Broken Access Control

## Challenge "Access the administration section of the store"
- With the Juice Shop open, go to the Sources tab of the Developer tools in your browser.
- Go to the `dist/juice-shop.min.js` resource in the source tree.
- Notice how the file has been minified and is hard to read.
- Use the ["Pretty print"/code formatting feature](http://blittle.github.io/chrome-dev-tools/sources/pretty-print.html) to make it more readable.
- Scroll down a bit to find the route configuration (try searching within the file view for "routeprovider" if you can't find it).
- This section shows some of the logical contents of the site, not all of which are accessible via the navigation.
- Notice how there's a route that looks particularly interesting called "/administration".
- Try entering "/administration" after the hash sign (#) in the address bar of your browser.

## Questions
- What security measures seems to have been used to protect the Administration section from unintended use?