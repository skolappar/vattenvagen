# Vattenvägen – vatten som lösningsmedel och transportör

Vattenvägen – vatten som lösningsmedel och transportör is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vattenvagen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vattenvagen

> Kemi åk 7–9: hur vatten löser ämnen och bär dem genom mark, växter och kropp. Tre nivåer, 15 uppgifter, scenen ritas i kod.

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

Kemi åk 7–9: hur vatten löser ämnen och bär dem genom mark, växter och kropp. Tre nivåer, 15 uppgifter, scenen ritas i kod.

![Vattenvägen – vatten som lösningsmedel och transportör](public/kort.png)

**Spela:** https://vattenvagen.skolappar.org · **På Skolappar:** [skolappar.org/app/vattenvagen](https://www.skolappar.org/app/vattenvagen) · öppen källkod (MIT)

## Om appen

Vattenvägen tränar hur vatten löser ämnen och hur det bär dem genom mark, växter och kropp – ett kunskapskrav i kemi åk 7–9 som ofta bara finns i läroboken.

Appen har tre nivåer med fem uppgifter var. Varje uppgift är en fråga, tre stora kort och ett tryck, och scenen ovanför frågan ritas i kod och byter karaktär per nivå: ett glas där en sockerbit löses upp medan partiklarna sprids i vattnet (med sand på botten och olja ovanpå), en växt med rötter i marken där färgat vatten stiger i stjälken och droppar avdunstar från bladen, och en kropp med hjärta, blodkärl, njurar och svettdroppar.

Nivå 1 handlar om att lösa upp: socker och salt försvinner därför att partiklarna sprids i hela vattnet, sand sjunker och löses inte, olja och vatten stöter bort varandra, och varmt vatten löser snabbare. Nivå 2 handlar om marken och växten: rötterna tar upp vatten med lösta mineraler, vattnet dras uppåt i stjälken, avdunstningen från bladen driver transporten och utan vatten tappar bladen spänsten. Nivå 3 handlar om kroppen: blodet består mest av vatten och bär syre och näring, njurarna renar blodet och bildar urin, svett avdunstar och kyler, och ungefär 60 procent av en vuxen kropp är vatten.

Rätt svar ger en stjärna och en förklaring som säger varför. Ett fel kostar ingen stjärna – eleven får en ledtråd och en ny chans, och efter två fel pulserar rätt kort. Alla repliker är förinspelade (54 mp3, rösten omni, attribution i appen) och frågan står också skriven, så appen fungerar med ljudet avstängt. Ingen talsyntes används.

Källor: Lgr22 centralt innehåll i kemi åk 7–9 (KE.7-9.1.3) samt grundläggande kemi om löslighet, diffusion, transpiration och njurarnas funktion; kunskapskraven är citerade ordagrant i appen.

## Läroplanen

Vattenvägen följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Vatten som lösningsmedel och transportör av ämnen, till exempel i mark, växter och människokroppen. (KE.7-9.1.3)

## Om Skolappar

Vattenvägen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Vattenvägen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
