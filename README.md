# Matteo Piselli

Full stack web and mobile developer, based in Paris.

I build with MongoDB, Express, React and Node.js. For mobile, I use React Native and Expo.

[Portfolio (in French)](https://matteopiselli.dev) · [LinkedIn](https://www.linkedin.com/in/matteo-piselli/) · [Email](mailto:pro.matteo.piselli@gmail.com)

## Projects

### SummonerFinder.gg (2026)

[<img src="https://raw.githubusercontent.com/MatteoPiselli/portfolio/main/public/projets/summoner-finder.png" width="480" alt="SummonerFinder.gg logo, links to the demo video">][summonerfinder-demo]

Private web app to follow League of Legends player profiles. Access is by invitation, with a Discord account.

- Search for a player on the EUW server by Riot ID: rank, most played champions and recent matches, with details on all ten players
- REST API in Express, called only by the Next.js server
- Riot responses stored in MongoDB, with a queue that respects the API key's rate limits
- Esports schedule and results read from Leaguepedia

Stack: Next.js, TypeScript, Tailwind CSS, Auth.js, Express, MongoDB, Zod, Jest

[Demo video][summonerfinder-demo] · [Frontend code](https://github.com/MatteoPiselli/leagueoflegends-api-frontend) · [Backend code](https://github.com/MatteoPiselli/leagueoflegends-api-backend) · [Site, by invitation](https://leagueoflegends-api-frontend.vercel.app/)

### Kollek (2026)

[<img src="https://raw.githubusercontent.com/MatteoPiselli/portfolio/main/public/projets/kollek.png" width="480" alt="Kollek logo, links to the demo video">][kollek-demo]

Mobile app to manage a manga collection. The code is private.

- Add volumes by searching for a series or scanning the ISBN barcode, and track what you have read
- Share your collection with friends by username or QR code
- REST API in Express, with a nightly update run by GitHub Actions

Stack: React Native, Expo, TypeScript, NativeWind, Express, MongoDB, Vitest

[Demo video][kollek-demo]

### Unimap+ (2025)

[<img src="https://raw.githubusercontent.com/MatteoPiselli/portfolio/main/public/projets/unimap.png" width="480" alt="Unimap+ logo, links to the demo video">][unimap-demo]

Collaborative mobile app about the accessibility of public places. Agile project by a team of four developers.

- Interface in React Native with Expo, Google Maps map
- REST API in Express, JWT authentication

Stack: React Native, Expo, Redux, Express, MongoDB, Google Maps API

[Demo video][unimap-demo] · [Frontend code](https://github.com/Myl-W/Unimap-frontend) · [Backend code](https://github.com/Myl-W/Unimap-backend)

### Portfolio (2025)

<p>
<a href="https://matteopiselli.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MatteoPiselli/portfolio/main/public/projets/portfolio-black.png">
    <img src="https://raw.githubusercontent.com/MatteoPiselli/portfolio/main/public/projets/portfolio-white.png" width="480" alt="Portfolio home page, links to the site">
  </picture>
</a>
</p>

My website, with a light and a dark theme.

Stack: Next.js, TypeScript, Tailwind CSS, Formspree, Jest

[Site](https://matteopiselli.dev) · [Code](https://github.com/MatteoPiselli/portfolio)

## Tech stack

| Layer | Tools |
|---|---|
| Interface | React, Next.js, TypeScript, Tailwind CSS, React Native, Expo |
| Server and data | Node.js, Express, MongoDB, Zod |
| Testing and tooling | Jest, Supertest, GitHub Actions, Git/GitHub, Vercel, Figma, Claude Code |

## Experience

- Partenaires Particuliers, web developer intern (February – March 2023): redesign of the [company website](https://www.partenaires-particuliers.fr/)
- Transgourmet France, web developer intern (June – July 2022): first JavaScript scripts

[summonerfinder-demo]: https://res.cloudinary.com/da72rixci/video/upload/f_auto,q_auto/v1798308455/summonerfinder-demo_lkkrt9.mp4
[kollek-demo]: https://res.cloudinary.com/da72rixci/video/upload/f_auto,q_auto/v1797865655/kollek-demo_kpjzio.mp4
[unimap-demo]: https://res.cloudinary.com/da72rixci/video/upload/f_auto,q_auto/v1797872917/unimap-demo_c7fn3c.mp4
