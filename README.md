# redbun.xyz

The public redbun website, served by GitHub Pages at https://redbun.xyz.

| Path | What |
|---|---|
| `/` (`index.html`) | Home page, lists the apps |
| `/mindsqueezer/privacy/` | MindSqueezer privacy policy, the URL given to both stores |
| `/app-ads.txt` | Authorised ad sellers, crawled by AdMob |
| `mindsqueezer/store-privacy.md` | Answers for the App Store privacy labels and the Play Data safety form |

Everything here is public. Never commit keys, signing files or private notes.

## app-ads.txt

AdMob reads `https://redbun.xyz/app-ads.txt`. It only finds it if the developer
website in both store listings is `https://redbun.xyz` (Play Console: Store settings >
Store listing contact details > Website; App Store Connect: Marketing URL). Paste the
line AdMob gives you (Apps > app-ads.txt) unchanged. Verification takes up to 24 hours.

## Hosting setup (one time)

1. Repository settings > Pages: deploy from branch `main`, folder `/`. The `CNAME`
   file sets the custom domain to `redbun.xyz`.
2. At the domain registrar, for `redbun.xyz`:
   - `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `www` as a `CNAME` to `redbun-xyz.github.io`
3. Organization settings > Pages > Add a verified domain: add `redbun.xyz` and create
   the TXT record it shows. That stops anyone else claiming the domain on GitHub Pages.
4. Back in repository settings > Pages, tick **Enforce HTTPS** once the certificate is
   issued (it can take up to an hour after DNS resolves).
