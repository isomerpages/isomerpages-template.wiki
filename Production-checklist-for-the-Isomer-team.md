# Checklist for Isomer websites

## Netlify Performance

Remember to enable asset optimization. This allows Netlify to minify and compress our JS and CSS files, as well as images.

## Netlify Cache Purge

Add the following outgoing webhook to the Netlify production site. This allows Netlify to inform and purge the KeyCDN cache when the production site has been deployed successfully.

`https://<KEYCDN_API_KEY>@api.keycdn.com/zones/purge/<KEYCDN_ZONE_ID>.json`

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
    Content-Security-Policy = "default-src 'self'; script-src 'self' https://assets.dcube.cloud https://*.wogaa.sg https://assets.adobedtm.com https://www.google-analytics.com https://cdnjs.cloudflare.com https://va.ecitizen.gov.sg https://*.cloudfront.net https://printjs-4de6.kxcdn.com https://unpkg.com https://wogadobeanalytics.sc.omtrdc.net 'unsafe-eval'; object-src 'self'; style-src 'self' https://fonts.googleapis.com/ https://*.cloudfront.net https://va.ecitizen.gov.sg https://*.wogaa.sg https://cdnjs.cloudflare.com https://datagovsg.github.io 'unsafe-inline'; img-src *; media-src *; frame-src https://wogaa.demdex.net/ https://*.youtube.com https://*.youtube-nocookie.com https://*.vimeo.com; frame-ancestors 'none'; font-src * data:; connect-src 'self' https://dpm.demdex.net https://www.google-analytics.com https://stats.g.doubleclick.net https://*.wogaa.sg https://va.ecitizen.gov.sg https://ifaqs.flexanswer.com https://*.cloudfront.net https://fonts.googleapis.com https://cdnjs.cloudflare.com https://wogadobeanalytics.sc.omtrdc.net; report-uri https://www.infocommsociety.com/~yicheng/csp-report/"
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


---

## KeyCDN - Zonealias

KeyCDN requires a `Zone` to be set up, as well as a `Zonealias` record. Remember to set up the Zonealias to allow KeyCDN to display the website to users.

**How to test**

Test it by setting your local DNS to the to-be-used domain and verify that you can view the site on your browser.

You can make your testing process in this step easier by using the [`local-cname`](https://github.com/hjacobs/local-cname) package.

---
## Creating a Certificate Signing Request (CSR)

Before a government agency user can purchase an SSL certificate, the Isomer team needs to generate a CSR and a private key.

To do so, we use OpenSSL. First, download OpenSSL (for Mac) using the following command:
```
brew install openssl
```

Next, generate the CSR and private key:
```
openssl req -new -newkey rsa:2048 -nodes -keyout <site.gov.sg>.key -out <site.gov.sg>.csr -sha256
```

Finally, save the CSR and private key into the `Isomer Admin` Vault of 1Password. Send the CSR to the government agency user.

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

Upload the relevant `<site.gov.sg>.crt` and `<site.gov.sg>.key` files into the AWS Elastic File Storage of the redirection server, and modify the `/etc/nginx/nginx.conf` file to include the new SSL block for the `<site.gov.sg>`.

```
server {
      listen         443 ssl http2;
      server_name   <site.gov.sg>;
      ssl_certificate /home/ec2-user/efs/<site.gov.sg>.crt; 
      ssl_certificate_key /home/ec2-user/efs/<site.gov.sg>.key;
      return         301 https://www.<site.gov.sg>$request_uri;
}
```

### SSL redirection from http://other-site.gov.sg to https://www.site.gov.sg

Occasionally, we have received requests from Government agencies to redirect users from `other_site.gov.sg` to `www.site.gov.sg`. We are able to do this via the redirection server - but with one caveat: this redirection cannot be done using HTTPS.

To perform such a redirection, add the following NGINX configuration block in the `domain_redirects.conf` file:

```
if ($host ~ "(other-site.gov.sg)|(www.other-site.sg)") {
	return 301 https://www.site.gov.sg/;
}
```

### Updating NGINX config

After editing the relevant configuration files, run `sudo service nginx reload` to update the NGINX configuration.

**How to test**

Test it by setting your local DNS to the relevant domain and navigate to the domain using the browser. Open the `Network` inspector tools to verify that the browser has indeed received the `301` redirect header and navigates to the expected domain.

---

## Travis Tests

We have set up some tests on Travis - specifically, the Isomer Checker tests and Lighthouse tests for accessibility.

### Initial Setup

In order for the script to work, the package [`@isomerpages/isomerpages-travisci-scripts`](https://www.npmjs.com/package/@isomerpages/isomerpages-travisci-scripts) must be installed from `npm` first. In the root directory of the repo, run:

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
const travisBranch = process.env.TRAVIS_BRANCH;

if(travisBranch == "master") {
  travisScript.runAll();
}
else {
  travisScript.testsOnly();
}
```

## Travis Console Configuration
Go to the specific repo settings in Travis. Set the following Travis environmental variables.

* `KEYCDN_API_KEY` - obtained from 1Password's isomer admin vault. **Hide** this value in the Travis logs
* `KEYCDN_ZONE_ID` - obtained from KeyCDN's Zone ID. **Display** this value in the Travis logs
* `NETLIFY_ACCESS_TOKEN` - obtained from 1Password's isomer admin vault. **Hide** this value in the Travis logs
* `NETLIFY_SITE_ID` - obtained from Netlify's site information >> API ID. **Display** this value in the Travis logs
* `SLACK_URI` - the Slack webhook URL for error messages, obtained from <https://api.slack.com/>. **Hide** this value in the Travis logs
* `SLACK_ALERT_URI` - same process as `SLACK_URI`, but for the `#alerts` channel. **Hide** this value in the Travis logs
* `PROD_URL` - the full URL of the production site, e.g. `https://www.isomer.gov.sg/`. This will the target of the Lighthouse tests. **Display** this value in the Travis logs
* `STAGING_URL` - the full URL of the staging site, e.g. `https://isomer-techgovsg-staging.netlify.com/`. This will be the target of the Lighthouse tests. **Display** this value in the Travis logs

Set up cron jobs for Travis to run a build for the `master` and `staging` branches automatically weekly (the setting can be found below the environmental variables section). Set `Options` to `Always run`.

---

## Isomer Accessibility

Check that the color contrast in the website (foreground: #FFFFFF, background: all the colors on the site) is greater than 4.5. This is to ensure that isomer fulfills the WCAG AA standard for color contrast. 

**How to test**

Test it by checking that all color combinations in the `custom.scss` file pass the min. color contrast here: https://webaim.org/resources/contrastchecker/

---

## Site Configuration

In `_config.yml` in the root directory, make sure the following configuration are set to their proper values:

* `url` - set this to the base url of the website, e.g. `https://www.site.gov.sg`
* `resources_name` - set this to the name of the resource room folder
* `feedback_form_url` - set this to the [form.sg](https://form.gov.sg/) feedback from URL
* `exclude: [travis-script.js, .travis.yml, README.md, package.json, package-lock.json, node_modules, vendor/bundle/, vendor/cache/, vendor/gems/, vendor/ruby/, Gemfile, Gemfile.lock]` -  this ensures that files that are used for the build do not appear on the live site. Unfortunately, child sites do not inherit this configuration from our parent theme
* `title`, `title-abbreviated`, `email`, `description` - self explanatory, consult the agency for the details if needed

In `homepage.yml` under the `_data` folder, make sure the following configuration are set:

* `favicon` - relative path to the favicon image file in `.ico` format
* `shareicon` - relative path to the image to appear on all pages when shared via WhatsApp, Facebook, etc. This image must be in `.png` format and of size 600px by 600px
* `agency-logo` - relative path to the agency logo to be placed at the navbar
* `show-reach` - set to `true` if the agency wants a link to [REACH](https://www.reach.gov.sg/) at the footer in compliance with DSS. Omit this option or set to `false` to remove the link

---

## Final Cleanups

* Remember to update the production URL on the GitHub repository description
* Create a Slack channel for the site. Even if the agency is not using Slack, it can be a good idea to create a channel for the site so that we are alerted when issues arise
* Remember to enable branch protection for `master`
