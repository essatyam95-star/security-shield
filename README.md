# 🛡️ Security Shield Universal v1.0

**Kisi bhi website/project ke liye legal defensive shield.**
Attack roko, saboot rakho, alert pao, report karo.
By Satyam Prajapati — MIT License (free use, share, sell bhi sakte ho,
bas copyright notice rakho).

> Attacker ke system me ghusna, uski jaankari/photo public karna —
> ye isme **bilkul nahi hai**. Wo illegal hai, isliye banaya hi nahi.
> Aur sach ye hai: **100% anti-hackable koi system nahi hota.**
> Ye shield aam attacker, scanner aur AI-assisted probing ko rokta
> hai aur saboot deta hai. AI attacker ho ya insaan — behaviour
> block hota hai, pehchan nahi.

## Ye kya karta hai
- **Static mode:** tumhari site/game files serve karta hai
- **Proxy mode:** kisi bhi app (Node, Python, PHP, WordPress…) ke
  aage khada ho jata hai — app `localhost:3000` par, shield bahar
- **WAF:** SQL injection, XSS, `../` traversal, command injection → **403**
- **Honeypot:** `/admin`, `/wp-login.php`, `/phpmyadmin` nakli darwaze.
  Jo jayega, log me IP/time/path milega (saboot). Password collect
  **nahi** hota — form kahin kuch bhejta hi nahi
- **Secret deflection (main key protection):** `/.env`, `/.git`,
  `/config`, `*.key`, `*.pem`, `*.sql`, `/backup` par **asli secret
  kabhi nahi** — nakli/decoy jawab milta hai, aur ye bhi pata nahi
  chalta ki asli file hai ya nahi
- **Response scrubbing:** jawab me galti se API key/secret chala jaye
  to bhejne se pehle `[REDACTED-BY-SHIELD]` ho jata hai + alert
- **Chhote-hisso wala attacker:** har chhoti harkat par risk score —
  honeypot, WAF hit, secret probe, bahut saare alag 404 path scan
  karna, scanner user-agent. Dheere-dheere, tukdo me kare to bhi
  score jama hota hai → throttle (slow) → block → repeat par lamba
  block. Score time ke saath ghata hai, aur state file me save
  rehta hai (restart se attacker saaf nahi hota)
- **Rate limiting** (429), **security headers**, JSON log + alert log
- **Evidence report:** `python3 report.py` → cybercrime.gov.in ke liye

## 5-minute setup
Kuch install nahi karna — sirf Python 3 chahiye.

### (a) Static site
Apni site ki files `public/` me rakho (ya config me `root` badlo):
```bash
python3 shield.py
# Browser: http://localhost:8080
```

### (b) Koi bhi app — reverse proxy
Apna app pehle chalao (maan lo port 3000 par), phir:
```bash
MODE=proxy UPSTREAM=http://127.0.0.1:3000 PORT=8080 python3 shield.py
```
Ab visitor shield (8080) par aayega, shield app (3000) se jawab
layega. App ko bahar se seedha band rakho (sirf localhost par suno),
warna attacker shield ko bypass kar lega.

### (c) Netlify / Cloudflare (bina server ke)
`netlify-pack/` ki files apne Netlify deploy me copy karo — security
headers + honeypot redirects milenge. Domain ho to Cloudflare free
plan lagao, `netlify-pack/CLOUDFLARE-GUIDE.md` me exact steps hain.
Note: Netlify static par IP log/alert nahi mil sakta; uske liye
shield.py apne server/VPS par chalao ya Cloudflare ke events dekho.

## Config (`shield.config.json`)
| Setting | Matlab |
|---|---|
| `site_name` | Report/log me dikhne wala naam |
| `mode` | `static` ya `proxy` |
| `root` / `upstream` | Files ka folder / asli app ka URL |
| `port` | Shield kis port par sunega |
| `rate_limit` / `rate_window` | Kitni request kitne second me |
| `throttle_score` / `block_score` | Score threshold: slow / block |
| `block_seconds` / `long_block_seconds` | Pehla / repeat block |
| `score_decay_seconds` | Score aadha hone ka time |
| `allowlist` | Ye IP block nahi honge (tum khud) — log phir bhi hoga |
| `honeypot_paths` / `protected_patterns` | Apne nakli darwaze / secret path |
| `secret_env_names` | In env vars ki value kabhi bahar na jaye |

Environment variable config ko override karte hain:
`PORT=9000 MODE=proxy UPSTREAM=http://127.0.0.1:5000 python3 shield.py`

## 🔑 Secret / main key ke niyam (sabse zaroori)
1. **Key code me kabhi mat likho.** Environment variable ya `.env`
   file me rakho — `.env` web root ke **baahar**, aur `.gitignore`
   me pehle se hai. `.env.example` sirf nakli example hai.
2. **Frontend (browser) code me key chhup hi nahi sakti.** Jo browser
   ko gaya, wo sabko gaya. Key hamesha server-side rakho.
3. **Key kabhi leak ho jaye to turant rotate (badal) do** — purani
   key band karo, nayi banao. Shield leak rokta hai, par leak ho
   chuki key ko zinda nahi kar sakta.
4. Shield tumhare secret values ko response me pehchan kar redact
   kar deta hai, aur `/.env` jaise path par decoy deta hai — par
   ye seat-belt hai, laparwahi ka license nahi.

## Khud test karo
Server chalu rakho, dusre terminal me:
```bash
curl -i http://localhost:8080/                                   # 200 normal
curl -i "http://localhost:8080/?id=1%20UNION%20SELECT%20x%20FROM%20y"  # 403 SQLi
curl -i "http://localhost:8080/?q=<script>alert(1)</script>"     # 403 XSS
curl -i http://localhost:8080/admin                              # honeypot + log
curl -i http://localhost:8080/.env                               # decoy, asli nahi
for i in $(seq 1 15); do curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/scan$i; done                             # 404 scan -> score/block
cat logs/alerts.log && python3 report.py && cat logs/evidence-report.md
```
Note: localhost allowlist me hai, isliye tum khud block nahi hoge
(log/score phir bhi dikhega). Block dekhna ho to test ke liye
`ALLOWLIST= python3 shield.py` chalao.

## Attack ho jaye to complaint
1. `python3 report.py` → `logs/evidence-report.md`
2. https://cybercrime.gov.in → "Report Other Cyber Crime"
3. Report attach karo, original `logs/security.jsonl` sambhal rakho
4. Paise ka nuksan ho to turant **1930** par call karo

## Honest limits
- 100% guarantee nahi. Bada DDoS is chhote shield se nahi rukega —
  uske liye Cloudflare jaisa bada network chahiye (free plan kaafi hai)
- Shield ke peeche wala app khud kamzor ho (purana WordPress plugin,
  kamzor password) to shield har cheez nahi bacha sakta — app update
  rakho, strong password + 2FA lagao
- Cloudflare ke peeche chalao to asli visitor IP ke liye
  CF-Connecting-IP support chahiye hoga; abhi seedha connection IP
  log hota hai (jo jhootha nahi ho sakta)
- Logs me visitor IP hote hain — logs kabhi public share mat karo

## Files
- `shield.py` — main shield (commented, seekhne ke liye)
- `shield.config.json` — config
- `report.py` — evidence report generator
- `.env.example` / `.gitignore` — secret suraksha
- `public/index.html` — demo page
- `netlify-pack/` — Netlify headers/redirects + Cloudflare guide
- `LICENSE` — MIT, Satyam Prajapati
