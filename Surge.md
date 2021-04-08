🏡 <https://surge.sh/>\
🔗 [GitHub sintaxi/surge](https://github.com/sintaxi/surge)

It's one of the web services I like and use.

- **No sites and bandwidth limits**
- Simply deploy a static site with CLI commands. There is nothing extra\
(Surge administrator is separating the [🔗 Harp](http://harpjs.com/))
- Configure servers around the world. So-called CDN

[🎈 Surge（surge.sh）| ふうせん🎈 FU-SEN](https://balloon.asia/surge/) - 🗾 日本語情報

___

## Install

The Surge CLI is on `npm`. Therefore, first install [node.js](https://nodejs.org/):

```
npm i -g surge
```

Make sure the `surge` is installed:

```
surge --help
```
___

## How to use

The same `CNAME` as GitHub Pages is valid. Enter your domain name here.
You can deploy it right away:

```
surge DEPLOY-DIR
```

When using for the first time, enter your email address and password. Don't forget these!

If you want to deploy HTML files etc. that don't need to be built, In this case you can use `.`:

```
surge .
```

I use [🔗 Hugo](https://gohugo.io/), so this is what I always do.

```
hugo
surge public
```

I've been interested in [🔗 MkDocs](https://www.mkdocs.org/) lately:

```
mkdocs build
surge site
```

___

## SUbDOMAIN.surge.sh

[🔗 Google Search `site:surge.sh`](https://www.google.com/search?q=site%3Asurge.sh)

You should not use `NAME.surge.sh` for the public web. It does not appear in search results.
This is fixed in `ANYNAME.surge.sh/robots.txt`

```
User-agent: *
Disallow: /
```

Perhaps the Surge administrator has suffered a great deal of abuse in the past.
So you need to consider a custom domain.

___

## Surge+Cloudflare

One way to use Surge for free is via Cloudflare.

- Cloudflare has a name server function. It does not provide Surge.
- Cloudflare has more than 200 servers worldwide. If the Surge CDN is not nearby, cache it to the Cloudflare edge server.
- Cloudflare issues SSL/TLS certificates. It can be used as a substitute for Surge proffesional.
- Cloudflare can achieve 301/302 transfers with Page Rule. Instead of using Surge proffesional.\
If that's not enough, you can also consider Cloudflare Workers.

### Cache-control output by Surge

```
Cache-Control: public, max-age=31536000, no-cache
```

This will always refer to the Surge server. The response is poor, especially if the Surge server is not nearby.\
Cloudflare can override this. Set in **Page Rule**:

- example.net/*
- Edge Cache TTL\
2 hours - a month

Cloudflare does not cache `.htmL` or` sitemap.xml` by default.\
If you want to enable caching for these too, apply `Cache Everything`:

- example.net/*
- Cache Lebel\
Cache Everything

Note that this will not refer to the Surge server for a specified period of time. It has a negative effect when you update the file.\
You can solve this by doing a Purge cache on the Cloudflare side.
