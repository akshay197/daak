# Daak — website

Daak is een digital design agency die ondernemers helpt met websites en branding op maat. Dit is de website van Daak.

## Status

- `index.html` is de groene landingspagina: één bestand, met de foto's en alle CSS/JS erin.
- GitHub-repo: https://github.com/akshay197/daak (was nog leeg; `index.html` moet er nog in).
- Hosting: Cloudflare Pages, nog niet gekoppeld. Doel: een werkende `*.pages.dev`-URL.
- Supabase-project `tjhiwjajbriuwldkhoxd` staat klaar voor data die later komt. Nog niets aan gekoppeld.

## Volgende stappen

1. Repo koppelen: `git init`, remote `https://github.com/akshay197/daak.git`, `index.html` committen en pushen naar `main`.
2. Cloudflare Pages: Workers & Pages → Create → Pages → Connect to Git → `akshay197/daak`. Framework preset: None. Build command: leeg. Output directory: `/`.
3. Controleren of de pages.dev-URL de site toont.
4. Later: de site opsplitsen in losse bestanden (`css/`, `js/`, `img/`) en de foto's als echte bestanden in plaats van data-URI's.

## Werkafspraken

- Begeleid stap voor stap, één instelling tegelijk, en wacht op bevestiging.
- Vraag nooit om wachtwoorden, service-role keys, betaalkeys of andere secrets. Zet nooit secrets in de repo.
- Verander geen billing, DNS, security policies of productie-instellingen zonder expliciete bevestiging.
- Alle teksten op de site zijn Nederlands.

## Huisstijl (groene variant)

| Rol | Kleur |
| --- | --- |
| Achtergrond | `#000E01` |
| Kaarten | `#16191D` |
| Accent (neongroen) | `#00FF0D` |
| Lijnkaders (amber) | `#7F5301` |
| Tekst | `#C9D1CA`, koppen `#EEF2EE` |
| Gedempte tekst | `#8F9A91` |

- Woordmerk "Daak" (hoofdletter D): **Syne** 800.
- Koppen en lopende tekst: **Plus Jakarta Sans**.
- Er is ook een violette variant: achtergrond `#0E0716`, accent `#C4A8FF`, lijnen goud `#8A6A3A`.
- Stijl: donker, veel contrast, amberkleurige afgeronde kaders, 3D-golf van groene lijnen in de hero, subtiele 3D-effecten.

## Nog in te vullen

Teksten tussen [haken] in `index.html`: klantnamen bij de projecten, e-mailadres, plaats en KvK-nummer.
