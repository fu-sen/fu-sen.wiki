🏡 https://domcloud.io/ - English\
🏡 https://domcloud.id/ - bahasa Indonesia\
Note: The 2 domains differ by only 1 character!

🔗 https://github.com/domcloud

Why I'm introducing this server:

- You can build many environments for free. Node.js, PHP, Ruby, Python.
- You can use MySQL or PostgreSQL. This is also free.
- This server is located in Digital Ocean Singapore and New York.

New York was added in April 2021! Administrators have begun to support hosting outside Indonesia.

[🎈🔗 DOM Cloud Hosting | ふうせん🎈 FU-SEN](https://balloon.asia/dom-cloud-hosting/) - 日本語情報

___

## Plan

🔗 <https://domcloud.io/price>

There are paid plans, but they don't have a means of payment abroad.\
Unless you can use Indonesian payment methods, we should think that we can only use the free plan at the moment.

- Free Domain (Custom domain is not available)
- 256 MB Storage
- 15 GB Bandwidth (year, Therefore 1.25GB per month)
- 1 Database

**This plan is per host (domain).** Not per account.\
I've confirmed that the free plan allows you to create up to 5 hosts.

___

## Server Location

Starting April 2021, we have a choice of servers:

|Server Location|Domain|
|---------------|------|
|nyc - New York |SUBDOMAIN.domcloud.io|
|sga - Singapore|SUBDOMAIN.dom.my.id  |

You should pay attention to the ccTLD search results.\
However, Google treats `.io` the same as gTLDs. (As you know that GitHub Pages is `NAME.github.io`)\
Therefore, If you're worried about this option, New York is a safe option.

Singapore can be an option when you are in Asia or Australia.

___

## Templates

🔗 <https://github.com/domcloud/dom-templates>

This is a feature of this server. You can extract from Git or .zip files instead of using ssh or FTP.

See also here for Nginx settings:

🔗 <https://github.com/domcloud/dom-nginx>

**Running the template will completely delete the contents of `public_html`!**\
You can back up in advance with ssh or FTP.\
When running the template, `public_html` is the current directory.

You are free to run commands, for example: You can use DOM Cloud Hosting to build and deploy web publishing to other web services.

### Simple HTML

It is recommended to add `root` as the value of` root` will be maintained in future deployments.

```
root: public_html
```

### Hugo

For `Hugo 0.82.0`, You can build with the desired Hugo and version:

```
root: public_html/public
commands:
- git submodule update --init --recursive
- curl -L https://github.com/gohugoio/hugo/releases/download/v0.82.0/hugo_0.82.0_Linux-64bit.tar.gz -o hugo.tar.gz
- tar zxvf hugo.tar.gz
- ./hugo
```

More detailed description:\
🔗 <https://github.com/domcloud/domcloud-io/discussions/5>

### MkDocs

I have published a project for this:

🎈🔗 <https://github.com/fu-sen/DOMCloud-MkDocs>

```
root: public_html/site
commands:
- pip install --user -r requirements.txt
- mkdocs build
```

Include the pip packages needed for your build in `requirements.txt`, For example:

```
mkdocs
mkdocs-bootswatch
mkdocs-minify-plugin
```

More detailed description:\
🔗 <https://github.com/domcloud/domcloud-io/discussions/3>

___

## Manual

🔗 <https://panduan.domcloud.id/id/>

Although only in Indonesian, we now have an easy translation feature.\
There is information that can be obtained only here.

🔗 <https://github.com/domcloud/dom-manual>

___

## SSL

Of course, DOM Cloud supports SSL (TLS).\
Here are the certificates that can be issued for free, but you can also choose a custom certificate. (for the free plan, too)

### Let's Encrypt

DOM Cloud will automatically publish and update Let's Encrypt if the template has the following settings:

```
features:
- ssl
```

If you have problems browsing https:

1. Select the relevant host and select **Login**
2. Select **Buka Portal** in `Webmin`
3. When the login screen appears, enter your user name and password, which can be confirmed on the previous screen.
4. Select **Server Configration - SSL Certificate** in the left sidebar **Virtualmin**
5. Select the tag **Let's Encrypt**
6. Select **Request Certificate** and wait for a while

It's the information written here, but in Indonesian:

🔗 <https://panduan.domcloud.id/id/install-ssl.html>

By default, both https and http are enabled. If you want to force https:

```
nginx:
  ssl: enforce
```

### ZeroSSL

🔗 https://zerossl.domcloud.io/

**With the freedom of DOM Cloud, you can even use ZeroSSL!**\
This advantage is significant as there are still few hosting and web services that can use ZeroSSL.

1. If you have never used ZeroSSL, select **Get Free SSL** from the [🔗 ZeroSSL](https://zerossl.com/) and register for an account. This email address is required to issue ZeroSSL.
2. Create a host in [🔗 DOM Cloud](https://portal.domcloud.id/id/login). Of course, you can also use the host you have already created.
3. Log in to ssh and use [🔗 acme.sh](https://github.com/acmesh-official/acme.sh) to issue ZeroSSL.
4. Log in to Webmin and apply the issued ZeroSSL. and add an automatic update command to cron.
5. If you use a template, remove the following:
```
features:
- ssl
```

More detailed description:\
🔗 <https://github.com/domcloud/domcloud-io/discussions/6>