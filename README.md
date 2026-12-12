# Livscykeln – produkters väg från råvara till återvinning

Livscykeln – produkters väg från råvara till återvinning is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://livscykeln.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/livscykeln

> Bygg kedjan från råvara och tillverkning via användning till avfall och återvinning – och hör vad varje steg betyder för miljön.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Bygg kedjan från råvara och tillverkning via användning till avfall och återvinning – och hör vad varje steg betyder för miljön.

![Livscykeln – produkters väg från råvara till återvinning](public/kort.png)

**Spela:** https://livscykeln.skolappar.org · **På Skolappar:** [skolappar.org/app/livscykeln](https://www.skolappar.org/app/livscykeln) · öppen källkod (MIT)

## Om appen

Livscykeln tränar produkters livscykler i kemi åk 7–9 (Lgr22 KE.7-9.1.8). Tolv produkter i tre nivåer: glasflaska, aluminiumburk, papperspåse och bomullst-shirt (nivå 1, från råvara till färdig sak), aluminiumburken, PET-flaskan, tidningen och matavfallet som blir nytt igen (nivå 2, efter användning), samt mobiltelefon, jeans, engångsmugg och glasburk (nivå 3, hela livscykeln med miljöpåverkan). Eleven trycker på ett steg i lådan och det hamnar i första tomma rutan; nästa ruta pulserar, och varje steg bär en fas – Råvara, Tillverkning, Användning, Insamling, Återvinning eller Avfall – så att livscykelns struktur syns medan kedjan byggs. Rätt ordning ger en stjärna och en förklaring om miljön (att återvinna aluminium sparar cirka 95 procent av energin, att bomull kräver ungefär 10 000 liter vatten per kilo). Fel kostar ingen stjärna: första felet ger en ledtråd, andra felet visar rätt bricka med puls. 94 förinspelade röstfiler, ingen talsyntes, inga konton, ingen reklam och inga länkar ut.

## Läroplanen

Livscykeln följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Några produkters livscykler och påverkan på miljön. (KE.7-9.1.8)

## Om Skolappar

Livscykeln är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Livscykeln körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Verktyg

```
python3 generate.py   # samlar appens repliker till stemmer.json
python3 mp3.py        # spelar in ljud/<hash>.mp3 + ljud/lines.js
python3 gor_ikon.py   # ikoner och favicon
node verify.cjs       # data, ordning, faser, rösttäckning, ingen talsyntes
```

Källor: Returpack (95 % aluminium), WWF (ca 10 000 l vatten per kg bomull),
Naturvårdsverket (avfallstrappan, matavfall), Svensk Plaståtervinning (PET).

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
