# shaheenks.github.io

The home page at https://www.shaheenks.co.in, published with GitHub Pages from `main`.

| Path | Purpose |
|---|---|
| `index.html` | The page, with its own styles |
| `dashboard/index.html` | Sends the old `/dashboard/` address to https://dashboard.shaheenks.co.in |
| `CNAME` | The custom domain. `shaheenks.github.io` redirects to it |

- **To add a link,** copy one of the cards.
- **The System status card** shows a chip for each server, green when it answers its status agent's public `/ping` and red when it doesn't. The agents are listed at the bottom of the page, and only accept requests from `shaheenks.co.in`, its subdomains and `localhost:8080`.
- **To preview,** run `python3 -m http.server 8080` and open http://localhost:8080.

The profile page at `/about/` is published from [its own repo](https://github.com/shaheenks/about).
