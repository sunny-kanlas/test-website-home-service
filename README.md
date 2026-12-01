# FixRight Home Services – test website (Home Service)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Home Service** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-home-service/
- Industry template: `Home_Services_SEO_Strategy_Bible.xlsx`
- Business schema type: `HomeAndConstructionBusiness`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Plumbing | `services/plumbing.html` | Services - Primary |
| Electrical | `services/electrical.html` | Services - Secondary |
| Projects | `projects.html` | Projects / Portfolio |
| Prices | `pricing.html` | Pricing / Estimates |
| Areas | `service-areas.html` | Service Areas |
| Book | `book-a-quote.html` | Book a Quote |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- `service-areas.html` links to `areas/velachery.html`, which does not exist (404).
- `pricing.html` has two H1 headings.
- `llms.txt` does not list the Projects page.
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
