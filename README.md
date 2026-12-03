<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

</div>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <h3 align="center">Songchart</h3>

  <p align="center">
    Cloud-based choir repertoire (no more paper records).
    <br />
    <a href="https://github.com/teddycitrus/songchart"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://sacmchoir.vercel.app">View Live</a>
    &middot;
    <a href="https://github.com/teddycitrus/songchart/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/teddycitrus/songchart/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#architecture">Architecture</a></li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

Songchart is a web app built for the youth choir at Saint Alphonsa Cathedral Mississauga. It gives every member instant access to the full repertoire (song metadata, BPM, key, capo, and chord sheets or lyrics opened directly in the browser) from any device.

Key capabilities:
* **Song database**: name, key, capo, BPM, beat and part of the Mass stored in Convex, browsable from any phone, tablet or desktop with real-time sync across all connected clients
* **Inline document viewer**: chord sheets and lyrics are stored as PDF or `.docx` files in Convex file storage and open in the browser (PDFs in a frame, `.docx` rendered with `mammoth`), with no download required; a song can also link to an external page instead
* **Weighted setlist generator**: picks an entrance, communion and recessional song, favouring songs that have been used less often
* **Protected write access**: a shared password issues a signed session token, and every write to the database checks it

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

| layer | tools |
|---|---|
| frontend | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| backend | ![Convex](https://img.shields.io/badge/Convex-EE342F?style=flat-square&logo=convex&logoColor=white) |
| language | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| deployment | ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ARCHITECTURE -->
## Architecture

Songchart is a Next.js app with one server route of its own, `/api/checkAuth`. Everything else talks to Convex directly from the browser: a live query keeps the song table current, mutations carry the session token, and files go straight to Convex storage through short-lived upload URLs.

```mermaid
flowchart LR
  Member([Choir member])
  Links([External chord or lyric pages])
  subgraph Next["Next.js app"]
    Home["Home page /<br/><sub>song table, setlist, add and edit forms</sub>"]
    Viewer["/view/kind/songId<br/><sub>PDF frame or DOCX via mammoth</sub>"]
    Auth["/api/checkAuth<br/><sub>password check, issues token</sub>"]
  end
  subgraph Convex
    Fns["convex/songs.ts<br/><sub>queries, token-checked mutations</sub>"]
    DB[("songs table")]
    Files[("File storage<br/><sub>PDF and DOCX</sub>")]
  end

  Member --> Home
  Home -- "password" --> Auth
  Auth -- "signed 8 hour token" --> Home
  Home -- "songs.list, live" --> Fns
  Home -- "create, update, remove, incrementUsage + token" --> Fns
  Home -- "upload to short-lived URL" --> Files
  Fns --> DB
  Fns -- "serving URLs, deletes" --> Files
  Home -- "opens in new tab" --> Viewer
  Viewer -- "songs.getFileUrl" --> Fns
  Viewer -- "fetch file" --> Files
  Home -. "song with a link instead of a file" .-> Links
```

```mermaid
sequenceDiagram
  participant M as Choir member
  participant H as Home page
  participant A as /api/checkAuth
  participant F as convex/songs.ts
  participant S as File storage
  participant D as songs table

  M->>H: Add song with a chord sheet
  H->>A: POST password
  A-->>H: token, kept in sessionStorage
  H->>F: generateUploadUrl(token)
  F-->>H: short-lived upload URL
  H->>S: POST file
  S-->>H: storageId
  H->>F: create(token, song fields, chordsStorageId)
  F->>F: check HMAC and expiry
  F->>D: insert song
  F-->>H: songs.list pushes the new row to every open client
  Note over M,D: The song shows up in every open table without a reload
```

The app always applies these rules:

1. Reads are open. `songs.list` and `songs.getFileUrl` need no token; every other mutation the UI calls (`create`, `update`, `remove`, `incrementUsage`, `generateUploadUrl`) first verifies the token inside Convex.
2. A token is `expiresAt.hmac`, signed with `SESSION_SECRET` or, if that is unset, `AUTH_PASS`. Next.js signs it with Node `crypto`; Convex verifies it with Web Crypto, so the secret has to be set in both places.
3. Replacing a song's file deletes the old storage object, and removing a song deletes both of its files before the row.
4. The viewer asks `songs.getFileUrl` for a fresh URL on every open instead of reusing the one from the list, because Convex storage URLs expire.
5. The setlist draws one song each from the entrance, communion and recessional pools, weighted by `1 / (1 + usage_counter)`. Confirming a lineup increments `usage_counter` for those three songs, so they come up less often next time.

Limits that matter:

- Password attempts are limited to 8 per IP per 10 minutes. The counter is in memory, so it resets when a server instance restarts.
- A token lasts 8 hours and lives in `sessionStorage`, so closing the tab signs the member out.
- `songs.migrateInsert` and `songs.attachStorageId` exist only for the one-off MongoDB and Backblaze B2 migration scripts in `scripts/`. `migrateInsert` is not token-checked.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* Node.js 18+
* A Convex account (free tier works)

```sh
npm install npm@latest -g
```

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/teddycitrus/songchart.git
   cd songchart
   ```

2. Install dependencies
   ```sh
   npm install
   ```

3. Initialise Convex. This prompts a GitHub login, creates a project, and writes `NEXT_PUBLIC_CONVEX_URL` to `.env.local` automatically
   ```sh
   npx convex dev
   ```

4. Add the shared password to `.env.local`
   ```env
   NEXT_PUBLIC_CONVEX_URL="https://your-deployment.convex.cloud"

   AUTH_PASS="the-shared-password"
   # optional, signs tokens instead of AUTH_PASS
   SESSION_SECRET="a-long-random-secret"
   ```

5. Set the same values in the Convex environment, which verifies tokens on its own
   ```sh
   npx convex env set AUTH_PASS "the-shared-password"
   npx convex env set SESSION_SECRET "a-long-random-secret"
   ```

6. Start the development server in a second terminal
   ```sh
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) to see the app.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE -->
## Usage

**Browse the repertoire**

The home page lists all songs with their key, capo, BPM, beat and part of the Mass. The count cards above the table filter by part. Open a song's chords or lyrics to view the stored file in a new tab, or to follow its link. The list updates in real time across all connected clients.

**Setlist generator**

Open the lineup to get an entrance, communion and recessional song. Lock any slot to keep its song and respin the rest. Songs that have been used less often are more likely to be picked; confirming the lineup records the use.

**Add or remove songs**

Signed-in members can add, edit and delete songs. Each song needs chords and lyrics as either a link or an uploaded PDF or `.docx` file. A stored song looks like this:

```json
{
  "name": "10,000 Reasons",
  "key": "G Major",
  "capo": "none",
  "bpm": "77",
  "beat": "4/4",
  "type": ["communion"],
  "chords": "",
  "chordsStorageId": "<convex storage id>",
  "lyrics": "https://example.com/10000-reasons-lyrics",
  "usage_counter": 3
}
```

**Backend functions**

All data operations are Convex functions in `convex/songs.ts`:

| function | type | description |
|---|---|---|
| `songs.list` | query | All songs with serving URLs for their files, reactive |
| `songs.getFileUrl` | query | A fresh serving URL for one song's chords or lyrics file |
| `songs.create` | mutation | Create a song |
| `songs.update` | mutation | Replace a song, deleting any file it no longer uses |
| `songs.remove` | mutation | Delete a song and its stored files |
| `songs.incrementUsage` | mutation | Count a confirmed lineup against its songs |
| `songs.generateUploadUrl` | mutation | Get a short-lived URL for a file upload |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Song database with full metadata and an inline PDF and `.docx` viewer powered by Convex file storage and `mammoth`
- [x] Weighted setlist generator for randomised rehearsal and performance sets
- [x] Full CRUD; update and delete operations exposed in the UI for authorised members
- [ ] Multiple repertoire support for managing separate song lists across special masses and performances

See the [open issues](https://github.com/teddycitrus/songchart/issues) for a full list of proposed features and known bugs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. If you have a suggestion, please fork the repo and open a pull request, or file an issue with the `enhancement` label.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a pull request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Project Link: [https://github.com/teddycitrus/songchart](https://github.com/teddycitrus/songchart)

Live App: [https://sacmchoir.vercel.app](https://sacmchoir.vercel.app)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & BADGES -->
[contributors-shield]: https://img.shields.io/github/contributors/teddycitrus/songchart.svg?style=for-the-badge
[contributors-url]: https://github.com/teddycitrus/songchart/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/teddycitrus/songchart.svg?style=for-the-badge
[forks-url]: https://github.com/teddycitrus/songchart/network/members
[stars-shield]: https://img.shields.io/github/stars/teddycitrus/songchart.svg?style=for-the-badge
[stars-url]: https://github.com/teddycitrus/songchart/stargazers
[issues-shield]: https://img.shields.io/github/issues/teddycitrus/songchart.svg?style=for-the-badge
[issues-url]: https://github.com/teddycitrus/songchart/issues
[license-shield]: https://img.shields.io/github/license/teddycitrus/songchart.svg?style=for-the-badge
[license-url]: https://github.com/teddycitrus/songchart/blob/main/LICENSE
