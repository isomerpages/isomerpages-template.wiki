# Checklist for Isomer websites

## Netlify Performance

Remember to enable asset optimization. This allows Netlify to minify and compress our JS and CSS files, as well as images.

## Netlify Security

Ensure that there is a `netlify.toml` file in the root folder of the GitHub repository with the following HTTP security header configuration:
```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-XSS-Protection = "1; mode=block"
    Referrer-Policy = "no-referrer"
    X-Content-Type-Options = "nosniff"
    X-Frame-Options = "deny"
    Content-Security-Policy = "default-src 'self'; script-src 'self' https://assets.dcube.cloud https://*.wogaa.sg https://assets.adobedtm.com https://www.google-analytics.com https://cdnjs.cloudflare.com https://va.ecitizen.gov.sg https://*.cloudfront.net https://printjs-4de6.kxcdn.com https://unpkg.com https://wogadobeanalytics.sc.omtrdc.net 'unsafe-eval'; object-src 'self'; style-src 'self' https://fonts.googleapis.com/ https://*.cloudfront.net https://va.ecitizen.gov.sg https://*.wogaa.sg https://cdnjs.cloudflare.com https://datagovsg.github.io 'unsafe-inline'; img-src *; media-src *; frame-src https://wogaa.demdex.net/ https://*.youtube.com https://*.youtube-nocookie.com https://*.vimeo.com; frame-ancestors 'none'; font-src * data:; connect-src 'self' https://dpm.demdex.net https://www.google-analytics.com https://stats.g.doubleclick.net https://*.wogaa.sg https://va.ecitizen.gov.sg https://ifaqs.flexanswer.com https://*.cloudfront.net https://fonts.googleapis.com https://cdnjs.cloudflare.com https://wogadobeanalytics.sc.omtrdc.net;"
```

**How to test**

Test the HTTP security configuration here: https://securityheaders.com/

---

## KeyCDN - Zone

### Enforce HTTPS
To ensure that users are served our site pages over HTTPS only, set the following configuration on the KeyCDN console:

```
Force SSL: Enabled
```

### Custom SSL
To ensure that users are served our site pages over HTTPS only, set the following configuration on the KeyCDN console. Additionally, add the correct `Custom SSL Private Key` and `Custom SSL Certificate` into the console.

```
SSL: Custom
```

### Query String
To prevent query string caching behavior on the netlify site (this disrupts our search), set the following configuration on the KeyCDN console:

```
Ignore Query String: Disabled
```

### Canonical Header
To prevent an attacker from discovering the Netlify origin server, set the following configuration on the KeyCDN console:
```
Canonical Header: Disabled
```

**How to test**

Test it by checking that the link rel canonical <origin> header is not present among the HTTP headers

E.g.
```
> curl -I https://www.tech.gov.sg
```

### Max Expiry

To make KeyCDN cache the page content for at most 5 mins. This ensures that website contents are updated within 5-10 mins of deployment.

Max Expiry controls the duration of time that KeyCDN caches a piece of content before it goes back to the origin server to retrieve that content.

```
Max Expiry: 5
```

---

## KeyCDN - Zonealias

KeyCDN requires a `Zone` to be set up, as well as a `Zonealias` record. Remember to set up the Zonealias to allow KeyCDN to display the website to users.

**How to test**

Test it by setting your local DNS to the to-be-used domain and verify that you can view the site on your browser.

You can make your testing process in this step easier by using the [`local-cname`](https://github.com/hjacobs/local-cname) package.

---

## NGINX Redirection Server

[Note: this will be changed as we are going to store the SSL certs in AWS S3 instead of AWS EFS]

For each government website, we want to allow users who navigate to both `www.site.gov.sg` and `site.gov.sg` to access our site content. 

However, due to Government DNS constraints, our DNS is unable to perform CNAME flattening or have URL records for the root domain, `site.gov.sg`. As a result, we had to implement a workaround - an NGINX redirection server on AWS - to perform the redirection for the root domain. 

By default, our redirection server performs HTTP redirection for `http://site.gov.sg` to `https://www.site.gov.sg`. And additionally, our CDN enforces HTTPS, which redirects `http://www.site.gov.sg` to `https://www.site.gov.sg`.

However, this fails when a user navigates to `https://site.gov.sg` as there is no SSL certificate install by default. Hence, we need to insert the SSL cert and update the redirection server configuration. These steps are detailed below.

### Getting access to the redirection server

The redirection server is in the Isomer AWS account (Asia-Pacific, Singapore). You can gain access to it via the EC2 console. First, download the SSH key from 1Password titled `ec2-preston.pem` (will rename this).

Select the `isomer-redirect-master` instance and click on the `Connect` button. Follow the instructions provided to SSH into the instance.

There are 2 key directories in the instance:
1. `/etc/nginx` - this is where the NGINX configurations live
2. `/home/user/efs` - this is where the SSL certificates and keys live. EFS is an external storage device.

### SSL redirection from https://site.gov.sg to https://www.site.gov.sg

Upload the relevant `<site>.crt` and `<site>.key` files into the AWS Elastic File Storage of the redirection server, and modify the `/etc/nginx/nginx.conf` file to include the new SSL block for the `<site>`.

```
server {
      listen         *:443 ssl;
      server_name   <site_domain_without_www>;
      ssl_certificate /home/ec2-user/efs/<site>.crt; 
      ssl_certificate_key /home/ec2-user/efs/<site>.key;
      return         301 https://www.<site_domain_without_www>$request_uri;
}
```

### SSL redirection from http://other-site.gov.sg to https://www.site.gov.sg

Occasionally, we have received requests from Government agencies to redirect users from `other_site.gov.sg` to `www.site.gov.sg`. We are able to do this via the redirection server.

To perform such a redirection, add the following NGINX configuration block in the `domain_redirects.conf` file:

```
server {
	server_name	other-site.gov.sg *.other-site.gov.sg
        return 301 https://www.site.gov.sg;
}
```

### Updating NGINX config

After editing the relevant configuration files, run `sudo service nginx reload` to update the NGINX configuration.

**How to test**

Test it by setting your local DNS to the relevant domain and navigate to the domain using the browser. Open the `Network` inspector tools to verify that the browser has indeed received the `301` redirect header and navigates to the expected domain.

---

## Isomer Checker

Isomer Checker is a node script meant to run on TravisCI to check the user's Markdown and YAML files.

In order for the script to work, the package [`@isomerpages/isomerpages-travisci-scripts`](https://www.npmjs.com/package/@isomerpages/isomerpages-travisci-scripts) must be installed from `npm` first. (Note: at the time of writing the V2 version of the checker has not been uploaded on npm yet)

If the script has yet to be installed by `generate_site`, run these terminal commands in the root directory of the repo:

```sh
npm init
npm install @isomerpages/isomerpages-travisci-scripts
```

### .travis.yml
Add the following `.travis.yml` file into the site repo

```yml
#.travis.yml
git:
  depth: 3

matrix:
  include:
    - language: ruby
      dist: trusty
      script:
        - bundle exec jekyll build
      cache: bundler

    - language: node_js
      dist: trusty
      node_js: "node"
      script: node travis-script.js
      cache: npm
      addons:
        chrome: stable
```

### travis-script.js

Add the following `travis-script.js` file into the root folder of the repo:

```js
//travis-script.js
const travisScript = require("@isomerpages/isomerpages-travisci-scripts");
travisScript.runAll();
```

## Travis Console Configuration
Go to the specific repo settings in Travis. Set the following Travis environmental variables.

* `SLACK_URI` - the Slack webhook URL for error messages, obtained from <https://api.slack.com/>. **Hide** this value in the Travis logs
* `SLACK_ALERT_URI` - same process as `SLACK_URI`, but for the `#alerts` channel. **Hide** this value in the Travis logs
* `PROD_URL` - the full URL of the production site, e.g. `https://www.isomer.gov.sg/`. This will the target of the Lighthouse tests. **Display** this value in the Travis logs
* `STAGING_URL` - the full URL of the staging site, e.g. `https://isomer-techgovsg-staging.netlify.com/`. This will be the target of the Lighthouse tests. **Display** this value in the Travis logs

Set up cron jobs for Travis to run a build for the `master` and `staging` branches automatically weekly (the setting can be found below the environmental variables section). Set `Options` to `Always run`.

## Travis-KeyCDN Cache Purge

To allow automatic cache purging upon deployment to Netlify, head to the production site on Netlify. Under Site Settings > Build & Deploy > Deploy Notifications, click on "Add notification" and select "Outgoing webhook". Configure the settings as shown below:

```
Event to listen for: Deploy succeeded
URL to notify: https://<KEYCDN API KEY>@api.keycdn.com/zones/purge/<KEYCDN ZONE ID>.json
JWS secret token (optional): (blank)
```

## Netlify Failed Deploy notifications

Netlify has support for Slack messages upon build (including upon build failures). It should be used to provide an additional notification to users that their deploy has failed. 

Head to the production site on Netlify. Under Site Settings > Build & Deploy > Deploy Notifications, click on "Add notification" and select "Slack integration". Configure the settings as shown below:

```
Event to listen for: Deploy failed
Slack Incoming Webhook URL: <SLACK Webhook URL - see SLACK_URI under Isomer Checker>
Channel (optional): (blank, or name of Slack channel if you prefer - it makes no difference)
```
---

## Isomer Accessibility

Check that the color contrast in the website (foreground: #FFFFFF, background: all the colors on the site) is greater than 4.5. This is to ensure that isomer fulfills the WCAG AA standard for color contrast. 

**How to test**

Test it by checking that all color combinations in the `custom.scss` file pass the min. color contrast here: https://webaim.org/resources/contrastchecker/

---

## Site Configuration

Unless the site specifically has a different setup, make sure that these lines are present at the end of `_config.yml`:

```yml
##################################################################################################################
# Everything below this line is Isomer-specific configuration. There should not be a need to edit these settings #
##################################################################################################################
permalink: none
baseurl: ""
exclude: [travis-script.js, .travis.yml, README.md, package.json, package-lock.json, node_modules, vendor/bundle/, vendor/cache/, vendor/gems/, vendor/ruby/, Gemfile, Gemfile.lock]
include: [_redirects]
defaults:
  - scope:
      path: ""
    values:
      layout: "page"
# Custom CSS file path
custom_css_path: "/misc/custom.css"
custom_print_css_path: "/assets/css/print.css"
paginate: 12
remote_theme: isomerpages/isomerpages-template@next-gen
safe: false
plugins:
  - jekyll-feed
  - jekyll-assets
  - jekyll-paginate
  - jekyll-sitemap
description: test test
```

In addition, make sure the following values are configured:

* `url` - set this to the base url of the website, e.g. https://www.site.gov.sg
* `resources_name` - set this to the name of the resource room folder (if applicable)

---

## Final Cleanups

* Remember to update the production URL on the GitHub repository description
* Create a Slack channel for the site. Even if the agency is not using Slack, it can be a good idea to create a channel for the site so that we are alerted when issues arise
* Remember to enable branch protection for `master`
