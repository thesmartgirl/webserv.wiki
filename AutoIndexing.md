I'll implement directory listing with autoindex. This requires:

1. Detecting when the target is a directory
2. Checking if autoindex is enabled
3. Generating an HTML directory listing 

✅ **Directory listing with autoindex implemented!**

The implementation includes:

1. **StaticFileService::listDirectory()** — generates an HTML directory listing with:
   - Case-insensitive alphabetical sorting
   - Parent directory link (..)
   - Directory and file differentiation in links
   - Clean HTML output

2. **serveFile() directory detection** — checks if the requested path is a directory using `S_ISDIR()`:
   - If `autoindex` is enabled in the location config → calls `listDirectory()`
   - Otherwise → returns 403 Forbidden

3. **GetHandler logic updated** — when accessing a directory (pathWithinLocation == "/"):
   - Try the first index file if available
   - Otherwise, if `autoindex` is enabled, pass the root directory for listing
   - Otherwise return 404

The `autoindex` config option is already parsed from the config file and defaults to `false`. Users can enable it with `autoindex on;` in their location blocks.
