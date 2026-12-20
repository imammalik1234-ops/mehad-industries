<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/brand/mil-dark.svg">
    <img src="media/brand/mil-light.svg" alt="Mehad Industries Limited — MIL" width="360">
  </picture>
</p>

<h1 align="center">MEHAD Industries</h1>

<p align="center">A corporate website for a diversified Nigerian business.<br>Custom visual identity, eight distinct pages and an adaptive cinematic experience.</p>

<p align="center"><strong>Frontend engineering · Visual design · Motion · Accessibility</strong><br>By Abdulmalik Abdullahi Muhammad</p>

![Homepage — industrial storytelling, clear typography and four business destinations](media/screenshots/home-1440.webp)

## The project

Mehad Industries Limited needed a cohesive digital presence across minerals, agriculture, logistics and recycling. The website gives each division its own visual character while connecting the company story, capabilities and business enquiries through a consistent MIL identity.

The work combines software engineering and visual design: a bespoke static rendering architecture, responsive layouts, Nigerian-inspired industrial imagery and carefully controlled motion.

## Cinematic experience

![Cinematic homepage — actual browser capture showing animated industry scenes](media/motion/cinematic-hero.gif)

*A silent, five-scene hero with camera movement, cross-dissolves and explicit playback controls.*

![Business showcase — photographic panels expand as the pointer moves across the four divisions](media/motion/business-interaction.gif)

*Four photographic destinations respond to pointer and keyboard focus.*

![Business navigation — the desktop division menu opens and closes](media/motion/business-navigation.gif)

*Direct access to each division through an accessible navigation menu.*

Industry images are original AI-generated illustrations. Films animate those stills; they do not depict recorded MIL operations.

## Eight pages, one identity

### About Us

Company purpose, vision and mission presented through an editorial layout.

![About Us — company introduction and engineering portrait](media/screenshots/about-1440.webp)

### Our Businesses

A shared portfolio connects four individually designed division experiences.

![Our Businesses — overview of the four industrial divisions](media/screenshots/businesses-1440.webp)

### Minerals & Mining

A cinematic quarry composition introduces mineral resources and services.

![Minerals and Mining — quarry hero with division navigation](media/screenshots/minerals-1440.webp)

### Agriculture & Agro-Allied

A split masthead pairs agricultural enterprise with a distinctive green palette.

![Agriculture and Agro-Allied — agricultural landscape and editorial masthead](media/screenshots/agriculture-1440.webp)

### Freight & Logistics

Bold typography and a terminal panorama establish the division's commercial focus.

![Freight and Logistics — terminal panorama and transport identity](media/screenshots/logistics-1440.webp)

### Recycling & Industrial Solutions

An asymmetric composition frames resource recovery and industrial value.

![Recycling and Industrial Solutions — resource recovery division](media/screenshots/recycling-1440.webp)

### Contact

A structured enquiry journey supports division selection, validation, review and download.

![Contact — business enquiry introduction and empty review form](media/screenshots/contact-1440.webp)

### Brand detail

Five company values remain visible in a composed grid with bespoke vector icons.

![Company values — integrity, innovation, sustainability, partnership and efficiency](media/screenshots/values-1440.webp)

![Photographic sector composition — four business divisions with direct navigation](media/screenshots/sectors-1440.webp)

*An interactive sector composition connects the four businesses.*

## Designed for smaller screens

Recomposed typography, stacked content and touch navigation retain the identity on mobile.

<table>
  <tr><th>Homepage</th><th>Agriculture</th><th>Contact</th></tr>
  <tr>
    <td width="33%"><img src="media/screenshots/home-390.webp" alt="Mobile homepage with MIL branding and four sector links" width="390"></td>
    <td width="33%"><img src="media/screenshots/agriculture-390.webp" alt="Mobile agriculture page with stacked hero and imagery" width="390"></td>
    <td width="33%"><img src="media/screenshots/contact-390.webp" alt="Mobile contact page with empty business enquiry form" width="390"></td>
  </tr>
</table>


<details>
<summary><strong>Explore five more mobile compositions</strong></summary>

<table>
  <tr><th>About Us</th><th>Our Businesses</th></tr>
  <tr>
    <td width="50%"><img src="media/screenshots/about-390.webp" alt="About Us mobile layout with company introduction" width="390"></td>
    <td width="50%"><img src="media/screenshots/businesses-390.webp" alt="Our Businesses mobile layout and division navigation" width="390"></td>
  </tr>
  <tr><th>Minerals &amp; Mining</th><th>Freight &amp; Logistics</th></tr>
  <tr>
    <td width="50%"><img src="media/screenshots/minerals-390.webp" alt="Minerals and Mining mobile quarry hero" width="390"></td>
    <td width="50%"><img src="media/screenshots/logistics-390.webp" alt="Freight and Logistics mobile typography and terminal panorama" width="390"></td>
  </tr>
  <tr><th colspan="2">Recycling &amp; Industrial Solutions</th></tr>
  <tr><td colspan="2" align="center"><img src="media/screenshots/recycling-390.webp" alt="Recycling and Industrial Solutions mobile composition" width="390"></td></tr>
</table>

</details>

## Features and engineering

- **Eight bespoke pages:** shared branding, reusable components and distinct division compositions.
- **Custom static generation:** Node.js ES modules separate content, configuration and templates; no application framework or runtime package dependency.
- **Lightweight interface:** semantic HTML, responsive CSS and **15.0 KiB** of uncompressed runtime JavaScript.
- **Responsive media:** eleven generated originals, 33 WebP variants, self-hosted fonts and scalable MIL artwork.
- **Adaptive films:** deferred desktop playback, a **426 KiB** small-screen hero source, poster fallbacks and playback suspended offscreen or behind menus.
- **Accessible interactions:** keyboard menus, focus management, visible focus, reduced-motion support and content available without JavaScript.
- **Business enquiries:** division context, safe text review, downloadable copies and a delivery adapter awaiting a live service.

## Architecture

![High-level architecture — shared content and responsive media feed a custom static generator; static pages deliver accessible browser interactions, with build and browser verification](media/architecture.svg)

Content, configuration and reusable templates produce static pages. Responsive media supports the visual experience; small browser modules handle navigation, motion and enquiry review. Build checks and automated browser tests verify the resulting pages.

## Technology stack

| Layer | Technology |
| --- | --- |
| Rendering | Node.js · custom ES module templates |
| Interface | HTML5 · CSS3 · vanilla JavaScript |
| Media | Sharp · responsive WebP · SVG · H.264 MP4 |
| Typography | Self-hosted Manrope variable font |
| Verification | Playwright · Chrome · Edge · axe-core |

## Verified quality

| Check | Recorded result |
| --- | --- |
| Chrome regression suite | **47/47 passed** |
| Edge selected checks | **12/12 passed** |
| Build and static validation | **Passed** · 10 HTML pages · 538 local references |
| Automated accessibility | **No axe violations** in the configured scanned states |
| Responsive layout | Checked from **320px to 1920px** |

These results describe the website implementation, verified before this showcase was assembled. Chrome and build verification: 20 December 2026; selected Edge checks: 19 December. Automated scans cover tested states and do not establish full accessibility conformance.

Homepage laboratory LCP medians: **1.664 s desktop** at 10 Mbps / 40 ms and **2.264 s phone** at 1.6 Mbps / 150 ms. Each uses three cold runs with 4× CPU throttling, measured 18 December 2026; these are laboratory observations rather than field performance.

## Project status

**Website milestone: v0.9.0 · Client review.** Production launch and live enquiry delivery remain pending. This independent repository presents the design and engineering work.

## Author and rights

**Abdulmalik Abdullahi Muhammad** — software engineering, frontend development and visual design.

Presented for professional evaluation and portfolio purposes. No permission is granted to use, reproduce, modify or redistribute the website, its source code or protected presentation assets without appropriate written authorisation. Company identity, branding and supplied materials remain subject to the company's rights; third-party materials retain their applicable rights. No open-source licence is granted.

The Manrope font embedded in the logo files retains its [SIL Open Font License notice](media/brand/Manrope-OFL.txt). This third-party notice grants no licence to the website or company branding.
