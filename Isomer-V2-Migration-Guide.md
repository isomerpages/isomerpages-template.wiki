> *Sorry if this guide doesn't go into too much detail or misses out some parts - it was written in the last 3 hours of my time here as an intern. Feel free to expand this guide yourself as needed! - Yicheng*

To migrate a site to V2, make the following changes:

## Navigation bar config

https://isomer-isomergovsg-v2.netlify.com/configuration/navbar/config/

Under `data/navigation.yml`, place all the links under an object called `links`. Merge all the leftnav page links under the same collection into a `collection` key. Delete the resource room page links and replace it with `resource_room: true`. For any stuff where you still need to specify custom sublinks, rename `sub-links` to `sublinks`. Delete any `external: true` keys, and make sure their URL begins with `https://` or `http://`. Make sure internal site links are relative (does not start with `https://` or `http://`).

Together with the `links` key, copy the logo URL and paste it in `logo` key.

## Footer config

https://isomer-isomergovsg-v2.netlify.com/configuration/footer/config/

## Sitewide config

https://isomer-isomergovsg-v2.netlify.com/configuration/sitewide-config/

Copy `favicon`