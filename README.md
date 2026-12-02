# 🌐 Put Your Website Behind Cloudflare — DNS, SSL, Redirects, Cache

Step by step: move a domain to Cloudflare (free plan), keep mail working, get HTTPS right,
redirect `www` and `http`, set caching and basic security.

*Written December 2026, current dashboard labels.*

More Cloudflare guides: [gde-cloudflare-info](https://github.com/zimindev/gde-cloudflare-info)

---

## ✅ Before you start

* Access to your **domain registrar** (where you change nameservers).
* A list of your current DNS records — export them or take screenshots, especially **MX / TXT (SPF, DKIM, DMARC)** for mail.
* **DNSSEC on at the registrar? Turn it off first** — changing nameservers with DNSSEC on can make the domain unreachable.
  Re-enable it through Cloudflare when the domain is active.

---

## 1️⃣ Onboard the domain

1. [dash.cloudflare.com](https://dash.cloudflare.com) → **Domains** → **Onboard a domain**.
2. Enter the root domain (`example.com`, not `www`) → **Continue** → choose the **Free** plan.
3. **Review DNS records.** The quick scan can miss records — compare with your list:
   * `A` / `AAAA` for `@` and `www` → your server IP
   * `MX`, `TXT` (SPF, DKIM, DMARC) for mail
   * any subdomains (`shop`, `mail`, `api`, `cpanel`…)
4. **Continue** → Cloudflare shows **two nameservers**, e.g.:

   ```
   lily.ns.cloudflare.com
   woz.ns.cloudflare.com
   ```

5. At the registrar replace **all** old nameservers with these two and save.
6. Back in Cloudflare start the nameserver check. Activation usually takes minutes, up to 24 h.
   You get an e-mail when the domain is **Active**.

```bash
dig NS example.com +short          # shows the Cloudflare nameservers when done
```

> Partial (CNAME) setup — keeping your old DNS provider — is Business/Enterprise only.

---

## 2️⃣ DNS: orange vs grey cloud

In **DNS → Records** every `A`, `AAAA` and `CNAME` has a **Proxy status**:

| | **Proxied** 🟠 | **DNS only** ⚪ |
| --- | --- | --- |
| Visitors see | Cloudflare IPs | your server IP |
| CDN, SSL, DDoS, WAF, Rules | ✅ | ❌ |
| Use for | website (`@`, `www`, app subdomains) | mail servers, FTP, SSH, game servers, verification CNAMEs |

* `MX`, `TXT` and other types are **always DNS only**.
* ⚠️ A hostname used by mail (`mail.example.com`) must be **DNS only** — mail protocols don't go through the proxy.
* Proxied HTTP(S) works only on standard web ports (80/443 and a few others) — not on e.g. `:3000`.
* Proxied records have TTL **Auto** (5 min). Changes apply within minutes.
* A `CNAME` at the root (`@`) is allowed — Cloudflare **flattens** it.

Typical website:

| Type | Name | Content | Proxy |
| --- | --- | --- | --- |
| A | `@` | `203.0.113.10` | 🟠 |
| CNAME | `www` | `example.com` | 🟠 |
| A | `mail` | `203.0.113.10` | ⚪ |
| MX | `@` | `mail.example.com` (priority 10) | — |
| TXT | `@` | `v=spf1 a mx ~all` | — |

---

## 3️⃣ SSL/TLS — get this right

**SSL/TLS → Overview → SSL/TLS encryption mode.**

```
Visitor ──HTTPS──▶ Cloudflare ──(mode)──▶ Your server
```

| Mode | Cloudflare → server | Use when |
| --- | --- | --- |
| Off | no HTTPS at all | never |
| **Flexible** | HTTP (unencrypted) | server has no certificate at all — avoid |
| **Full** | HTTPS, certificate **not** checked | server has a self-signed certificate |
| **Full (strict)** ✅ | HTTPS, valid certificate required | server has Let's Encrypt or a **Cloudflare Origin CA** cert |
| Strict (SSL-only origin pull) | HTTPS always | Enterprise-style setups |

New zones may show **Automatic SSL/TLS (default)** — Cloudflare scans your server and picks the safest working mode.
You can switch to **Custom** and choose yourself.

⚠️ **"Too many redirects" (ERR_TOO_MANY_REDIRECTS)?** Almost always **Flexible** + a server that redirects HTTP → HTTPS
(WordPress, cPanel, nginx). Switch to **Full (strict)**.

### Certificate on your server

Option A — keep **Let's Encrypt** on the server (works with Full (strict)).
If HTTP-01 renewals fail behind the proxy, use DNS-01 or the Origin CA cert.

Option B — **Cloudflare Origin CA** (trusted only by Cloudflare, long validity, no renewals to worry about):

1. **SSL/TLS → Origin Server → Create Certificate** → hostnames `example.com, *.example.com` → choose validity.
2. Copy **Origin Certificate** and **Private Key** to the server (e.g. `/etc/ssl/cf-origin.pem`, `/etc/ssl/cf-origin.key`).
3. Point nginx / Apache / your panel to these files, set mode **Full (strict)**.
4. Only for **proxied** records. Cloudflare does **not** e-mail you before it expires — note the date.

### Edge certificate options

**SSL/TLS → Edge Certificates**:

* **Always Use HTTPS** — on (redirects every `http://` request)
* **Minimum TLS Version** — TLS 1.2
* **Automatic HTTPS Rewrites** — on (fixes mixed content)
* **HSTS** — only when everything works on HTTPS; hard to undo (browsers remember it)

---

## 4️⃣ Redirects (`www` → root) — Redirect Rules

**Page Rules are legacy** — existing ones keep working, new setups use **Rules**.

**Rules → Overview → Create rule → Redirect Rule**:

| Field | Value |
| --- | --- |
| Rule name | `www to root` |
| When incoming requests match | **Wildcard pattern** |
| Request URL | `https://www.example.com/*` |
| Target URL | `https://example.com/${1}` |
| Status code | **301** |
| Preserve query string | ✅ |

**Deploy.** The `www` record must exist and be **proxied** 🟠.
Root → www: swap the hostnames. HTTP → HTTPS is simpler with **Always Use HTTPS**.

Many old URLs → new ones: **Bulk Redirects** (upload a CSV list).

---

## 5️⃣ Cache

* Static files (images, CSS, JS, fonts) are cached automatically. HTML is **not** cached by default.
* **Caching → Configuration → Purge Cache → Purge Everything** after a big site update.
* **Cache Rules** (Rules → Overview → Create rule → Cache Rule): e.g. *Bypass cache* for `/wp-admin*`, `/cart*`,
  `/checkout*`, `/my-account*`; *Eligible for cache* + Edge TTL for a static HTML site. Free plan: 10 cache rules.
* **Development Mode** — temporarily bypasses cache while you work on the site.
* WordPress: **APO** ($5 / mo on Free) caches whole pages correctly; or a page-cache plugin on the server.

---

## 6️⃣ Basic security (free)

* **Security → Settings / WAF**: Free Managed Ruleset is on; add a **custom rule**, e.g. block or challenge
  `/wp-login.php` and `/xmlrpc.php` for countries you don't serve, or allow only your IP for `/wp-admin`.
* **Bot Fight Mode** — blocks simple bots (test your site after enabling; it can break APIs and webhooks).
* **Under Attack Mode** — only during a DDoS: every visitor gets a check first.
* **Turnstile** — free CAPTCHA for forms.

### Real visitor IP on your server

Behind the proxy your server sees Cloudflare IPs. Cloudflare sends the real IP in **`CF-Connecting-IP`**.
Set it up in your web server (nginx `real_ip_header CF-Connecting-IP;` + Cloudflare IP ranges, Apache `mod_remoteip`),
otherwise fail2ban, logs and "limit login" plugins block Cloudflare instead of the attacker.

---

## 7️⃣ Mail with Cloudflare DNS

* Keep your existing `MX`, SPF, DKIM, DMARC records — **DNS only**.
* No mailbox? **Email Routing** (free, now part of **Email Service**): **Compute → Email Service → Email Routing** → add a destination address (verify it) →
  create `info@example.com` → forwards to your Gmail. Cloudflare adds the needed MX/TXT records.
* Add **DMARC**: `TXT _dmarc  v=DMARC1; p=quarantine; rua=mailto:you@example.com`

---

## ✅ Checklist after the switch

```bash
dig NS example.com +short                    # Cloudflare nameservers
dig A example.com +short                     # Cloudflare IPs (proxied) 
curl -sI https://example.com | grep -i -E 'server|cf-ray'    # server: cloudflare
curl -sI http://example.com  | grep -i location               # → https://
curl -sI https://www.example.com | grep -i location           # → https://example.com/
dig MX example.com +short                    # mail still points to the right server
```

* Site opens on `https://` without warnings, no redirect loop
* Contact form and mail work (send a test, check SPF/DKIM pass)
* Admin login works, real IPs in logs

---

## 🧩 Troubleshooting

| Problem | Fix |
| --- | --- |
| `ERR_TOO_MANY_REDIRECTS` | SSL mode **Full (strict)** instead of Flexible |
| Error **521** | server down or firewall blocks Cloudflare IPs |
| Error **522** | connection timed out — server overloaded or port 443/80 closed |
| Error **525 / 526** | SSL handshake / invalid certificate on the server — fix cert or use Origin CA |
| Mail stopped | `MX` / `mail` record missing or proxied — set **DNS only** |
| Old content after update | **Purge Everything** or Development Mode |
| Let's Encrypt renew fails on server | use DNS-01 challenge, or Origin CA certificate |

---

## 📚 More info

* Onboard a domain: [developers.cloudflare.com/fundamentals/manage-domains/add-site](https://developers.cloudflare.com/fundamentals/manage-domains/add-site/)
* Proxy status: [developers.cloudflare.com/dns/proxy-status](https://developers.cloudflare.com/dns/proxy-status/)
* SSL modes: [developers.cloudflare.com/ssl/origin-configuration/ssl-modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)
* Origin CA: [developers.cloudflare.com/ssl/origin-configuration/origin-ca](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/)
* Redirect Rules: [developers.cloudflare.com/rules/url-forwarding/single-redirects](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/)
* Page Rules migration: [developers.cloudflare.com/rules/reference/page-rules-migration](https://developers.cloudflare.com/rules/reference/page-rules-migration/)
* Cache Rules: [developers.cloudflare.com/cache/how-to/cache-rules](https://developers.cloudflare.com/cache/how-to/cache-rules/)
