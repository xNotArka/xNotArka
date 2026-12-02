<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/masthead-light.svg" />
  <img src="./assets/masthead-light.svg" alt="xNotArka (@ziakholder) Profile Masthead" width="100%" />
</picture>

<p>
  <a href="#about">About (ID / EN)</a>
  &nbsp;&middot;&nbsp;
  <a href="#flagship">Leaves-Guardian</a>
  &nbsp;&middot;&nbsp;
  <a href="#milestones">Pencapaian / Milestones</a>
  &nbsp;&middot;&nbsp;
  <a href="#languages">Bahasa &amp; Statistik</a>
  &nbsp;&middot;&nbsp;
  <a href="#stack">Stack &amp; Icons</a>
  &nbsp;&middot;&nbsp;
  <a href="https://leavesguardian.enginelabs.my.id/">Docs</a>
</p>

<a id="about"></a>

## Tentang Saya / About

<table>
<tr>
<td width="50%" valign="top">

**Bahasa Indonesia**

Saya **xNotArka** (`@ziakholder`), developer di Indonesia yang mengerjakan infrastruktur bot WhatsApp dan aplikasi web.

Pekerjaan utama saya saat ini adalah [Leaves-Guardian](https://github.com/ziakholder/Leaves-Guardian), sebuah wrapper library Node.js di atas `@whiskeysockets/baileys`. Fokusnya ada pada hal-hal teknis yang sering merepotkan saat menjalankan bot: pemulihan sesi, autentikasi pairing code, pengelompokan pesan masuk yang aman, serta log terminal yang menyamarkan nomor telepon.

Di luar bot, saya membangun aplikasi web menggunakan JavaScript, HTML/CSS, serta PHP dan Laravel.

</td>
<td width="50%" valign="top">

**English**

I am **xNotArka** (`@ziakholder`), a developer based in Indonesia working on WhatsApp bot infrastructure and web applications.

My primary open-source project is [Leaves-Guardian](https://github.com/ziakholder/Leaves-Guardian), a Node.js wrapper built on top of `@whiskeysockets/baileys`. It focuses on the operational details of running bots reliably: session recovery, pairing-code login, defensive inbound message unwrapping, and terminal logging with automatic phone-number masking.

Alongside automation tooling, I build web backends and frontends with JavaScript, HTML/CSS, and PHP/Laravel.

</td>
</tr>
</table>

---

<a id="flagship"></a>

## Flagship Project: Leaves-Guardian

**Bahasa Indonesia:** Wrapper modular ESM (`Node.js >= 18`) untuk mengelola siklus koneksi WhatsApp (`OPEN` vs `READY`), backoff reconnect deterministik, dan pipeline pesan terstandarisasi. Dokumentasi lengkap tersedia di [leavesguardian.enginelabs.my.id](https://leavesguardian.enginelabs.my.id/).

**English:** Modular ESM wrapper (`Node.js >= 18`) separating socket connection from client readiness, deterministic reconnect backoff, and a normalized message pipeline. Full documentation lives at [leavesguardian.enginelabs.my.id](https://leavesguardian.enginelabs.my.id/).

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/leaves-arch-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/leaves-arch-light.svg" />
  <img src="./assets/leaves-arch-light.svg" alt="Leaves-Guardian modular wrapper architecture" width="100%" />
</picture>

<p>
  <a href="https://github.com/ziakholder/Leaves-Guardian">Browse Leaves-Guardian source</a>
  &nbsp;&middot;&nbsp;
  <a href="https://leavesguardian.enginelabs.my.id/">Read documentation</a>
</p>

---

<a id="milestones"></a>

## Pencapaian &amp; Fokus / Milestones &amp; Focus

| Periode / Scope | Pencapaian (ID) | Milestone (EN) |
| :--- | :--- | :--- |
| `Leaves-Guardian v0.4.1` | Merilis wrapper library WhatsApp ESM di atas Baileys v7 lengkap dengan test suite (`node --test`), sistem pairing code 8 karakter, dan dokumentasi web terpisah. | Shipped ESM WhatsApp wrapper library on Baileys v7 with `node --test` coverage, custom 8-char pairing code support, and hosted documentation. |
| `Leaves-Guardian-libs` | Memecah modul pendukung ke repositori tersendiri agar arsitektur inti tetap ringan dan modular. | Split supporting modules into a dedicated repository to keep the core wrapper focused and modular. |
| `Web & Backend` | Membangun aplikasi web dengan PHP/Laravel, sistem QR, dan antarmuka HTML/CSS/JavaScript. | Built web applications with PHP/Laravel, QR workflows, and responsive HTML/CSS/JavaScript frontends. |
| `2021 - Sekarang` | Aktif mengembangkan dan memelihara proyek open-source di GitHub sejak Oktober 2021 (`11` repository publik, `10` karya orisinal). | Active on GitHub since October 2021 (`11` public repositories, `10` original projects). |

---

<a id="languages"></a>

## Rata-rata Bahasa &amp; Statistik / Languages &amp; Metrics

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg" />
  <img src="./assets/metrics-light.svg" alt="ziakholder Public Language Breakdown and GitHub Snapshot" width="100%" />
</picture>

---

<a id="repositories"></a>

## Repositories Lainnya / Other Repositories

| Repository | Deskripsi (ID) | Description (EN) | Stack |
| :--- | :--- | :--- | :--- |
| [Leaves-Guardian-libs](https://github.com/ziakholder/Leaves-Guardian-libs) | Modul dan pustaka pendukung untuk ekosistem Leaves-Guardian. | Supporting libraries and modules for the Leaves-Guardian ecosystem. | `Node.js` `JavaScript` |
| [Spike](https://github.com/ziakholder/Spike) | Workspace cloud dan eksperimen otomasi berbasis JavaScript dan Nix. | Cloud workspace and automation project built with JavaScript and Nix. | `JavaScript` `Nix` |
| [plus-home.github.io](https://github.com/ziakholder/plus-home.github.io) | Halaman web statis dengan tata letak HTML dan CSS. | Static web page built with HTML and CSS. | `HTML` `CSS` |

---

<a id="stack"></a>

## Bahasa &amp; Teknologi yang Dikuasai / Tech Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=js,nodejs,php,laravel,html,css,git,nix&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=js,nodejs,php,laravel,html,css,git,nix&theme=light" />
    <img src="https://skillicons.dev/icons?i=js,nodejs,php,laravel,html,css,git,nix&theme=light" alt="JavaScript, Node.js, PHP, Laravel, HTML, CSS, Git, Nix" height="44" />
  </picture>
</p>

| Runtime &amp; Languages | Web &amp; Frameworks | Tooling &amp; Environment |
| :--- | :--- | :--- |
| `JavaScript` (ESM / Browser) | `Laravel` (Backend &amp; APIs) | `Git` &amp; GitHub |
| `Node.js` (`>= 18`) | `HTML5` &amp; `CSS3` | `Nix` (Reproducible Env) |
| `PHP` (`8.3+`) | `@whiskeysockets/baileys` | `node --test` |

---

<sub>xNotArka (`@ziakholder`) &middot; <a href="https://github.com/ziakholder?tab=repositories">Lihat semua repository / View all repositories</a></sub>
