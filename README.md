# Matteo Piselli

Full stack web and mobile developer, based in Paris.

I build with MongoDB, Express, React and Node.js. For mobile, I use React Native and Expo.

<img src="icons/main-stack.svg" width="180" alt="MongoDB, Express, React and Node.js logos">

## 🚀 Projects

### 🎮 SummonerFinder.gg (2026)

Private web app to follow League of Legends player profiles. Access is by invitation, with a Discord account.

- Search for a player on the EUW server by Riot ID: rank, most played champions and recent matches, with details on all ten players
- REST API in Express, called only by the Next.js server
- Riot responses stored in MongoDB, with a queue that respects the API key's rate limits
- Esports schedule and results read from Leaguepedia

Stack: Next.js, TypeScript, Tailwind CSS, Auth.js, Express, MongoDB, Zod, Jest

[Demo video][summonerfinder-demo] · [Frontend code](https://github.com/MatteoPiselli/leagueoflegends-api-frontend) · [Backend code](https://github.com/MatteoPiselli/leagueoflegends-api-backend) · [Site, by invitation](https://leagueoflegends-api-frontend.vercel.app/)

### 📚 Kollek (2026)

Mobile app to manage a manga collection. The code is private.

- Add volumes by searching for a series or scanning the ISBN barcode, and track what you have read
- Share your collection with friends by username or QR code
- REST API in Express, with a nightly update run by GitHub Actions

Stack: React Native, Expo, TypeScript, NativeWind, Express, MongoDB, Vitest

[Demo video][kollek-demo]

### ♿ Unimap+ (2025)

Collaborative mobile app about the accessibility of public places. Agile project by a team of four developers.

- Interface in React Native with Expo, Google Maps map
- REST API in Express, JWT authentication

Stack: React Native, Expo, Redux, Express, MongoDB, Google Maps API

[Demo video][unimap-demo] · [Frontend code](https://github.com/Myl-W/Unimap-frontend) · [Backend code](https://github.com/Myl-W/Unimap-backend)

### 🌐 Portfolio (2025)

My website, with a light and a dark theme.

Stack: Next.js, TypeScript, Tailwind CSS, Formspree, Jest

[Site](https://matteopiselli.dev) · [Code](https://github.com/MatteoPiselli/portfolio)

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Interface | <img src="icons/interface.svg" width="153" alt=""><br>React, Next.js, TypeScript, Tailwind CSS, React Native, Expo |
| Server and data | <img src="icons/server.svg" width="114" alt=""><br>Node.js, Express, MongoDB, Zod |
| Testing and tooling | <img src="icons/tooling.svg" width="232" alt=""><br>Jest, Supertest, GitHub Actions, Git/GitHub, Vercel, Figma, Claude Code |

## 💼 Experience

- Partenaires Particuliers, web developer intern (February – March 2023): redesign of the company website
- Transgourmet France, web developer intern (June – July 2022): first JavaScript scripts

[summonerfinder-demo]: https://res.cloudinary.com/da72rixci/video/upload/f_auto,q_auto/v1798318272/summonerfinder-demo-en_scwb0g.mp4
[kollek-demo]: https://res.cloudinary.com/da72rixci/video/upload/f_auto,q_auto/v1798318194/kollek-demo-en_desbf4.mp4
[unimap-demo]: https://res.cloudinary.com/da72rixci/video/upload/f_auto,q_auto/v1798318236/unimap-demo-en_aecy07.mp4
