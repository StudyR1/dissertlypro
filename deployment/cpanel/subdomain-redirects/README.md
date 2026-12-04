# Regional subdomain redirects for cPanel

The main `public/.htaccess` already redirects regional subdomains when they share the main site's document root. Live checks showed that the current `us`, `uk`, `au`, and `ca` hosts are not all reaching that rule, so each separate subdomain document root needs its own redirect rules.

1. In cPanel, confirm the document root for each subdomain.
2. Back up any existing `.htaccess` in that document root.
3. Merge the matching file from this folder at the top of the existing `.htaccess`; do not remove the other site's caching or security rules.
4. Test the regional root, a known content URL, and a query-string URL. Each should redirect once to `https://dissertlypro.com/` or the matching `/us`, `/uk`, `/au`, or `/ca` landing page.

The `uk` file also maps its legacy `/dissertation-services-uk` page to `/uk`. Keep that mapping only if `/uk` remains the intended replacement.