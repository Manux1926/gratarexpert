# GrătarExpert

Site: https://gratarexpert.online — conținut în `site_gratarexpert.py` (ghiduri, calculator) și `site_gratarexpert_p.py` (produse, comparator, portada), generat automat de GitHub Actions (build.py din Manux1926/dronaagricola).

`og-image.jpg` (1200×630, imagine pentru rețele sociale) și `logo.png` (256×256, logo pentru Google) se copiază automat în site la build. Fotografiile oficiale de presă ale produselor (dicționarul `PRESS` din build.py) se descarcă și se micșorează la fiecare build.

Verificare Profitshare: etichetele `PS_META` în `<head>` și fișierele `<cod>.html` (`PS_CODES` din build.py) în rădăcina site-ului. Verificare Search Console: fișierul `googlef1d1c87efb761126.html`, generat tot de build.py.

Opțional, `site_<sid>_a.py` adaugă articole noi (`PAGES`), corecturi de produse (`PATCH`) și actualizări ale ghidurilor (câmpul `modified` pentru data actualizării).

Statistici: Cloudflare Web Analytics (gratuit, fără cookie-uri), un token pe domeniu în `CF_TOKENS` din build.py.
