# civra_landing

Static landing page for Civra Tech.

## GitHub Pages

This repository is ready to publish from the repository root:

1. Push `index.html` and `CNAME` to `main`.
2. In GitHub, open `fahimkm/civra_landing` -> Settings -> Pages.
3. Set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Set the custom domain to `civra.co.in` and enable HTTPS after GitHub finishes checking DNS.

## DNS for civra.co.in

At your DNS provider, point the apex/root domain to GitHub Pages:

```text
Type   Name   Value
A      @      185.199.108.153
A      @      185.199.109.153
A      @      185.199.110.153
A      @      185.199.111.153
AAAA   @      2606:50c0:8000::153
AAAA   @      2606:50c0:8001::153
AAAA   @      2606:50c0:8002::153
AAAA   @      2606:50c0:8003::153
CNAME  www    fahimkm.github.io
```

Remove any default parked-domain A/CNAME records for `@` or `www` if your DNS provider added them.
