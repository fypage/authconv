# Deployment

This fork is deployed as a static single-file web tool on:

- https://gpt.aw180160.xyz/
- http://64.90.13.228/

Server path:

```text
/var/www/gpt-local-tool/index.html
```

Current deployment uses upstream `dist/index.html` from `ltxgit/authconv`.

Cloudflare DNS:

```text
A gpt.aw180160.xyz -> 64.90.13.228, proxied
```
