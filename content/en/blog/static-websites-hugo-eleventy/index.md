---
title: "Static Websites: My Blog Doesn't Need a Backend"
date: 2026-11-05
draft: false
translationKey: "static-websites-hugo-eleventy"
description: "From WordPress and PHP servers to Hugo and Eleventy: why I use Markdown, Git and static hosting for my blog, project websites and documentation."
tags:
  ["Hugo", "Eleventy", "Web Development", "Markdown", "GitHub", "Cloudflare"]
categories: ["Development"]
images: ["static-websites-hugo-eleventy-featured.jpg"]
---

I spent years putting databases behind websites. WordPress, Drupal, Joomla, custom sites with Symfony or CakePHP. These days, for my blog and the websites around my software, I build static websites: Markdown and templates turned into HTML before anyone visits.

My Rust and Go applications run on the user's machine. But they still need websites: a few screenshots, a download link, some documentation. Why would I set up a server and a database just to publish that?

## My Default Used to Be PHP and a Database

For a long time, building a website meant setting up a LAMP stack. Linux, Apache, MySQL, PHP. Sometimes for a client, sometimes for myself. Pick a CMS, install a theme, add plugins, write whatever the plugins couldn't do.

It worked. It also came with a permanent little maintenance job: PHP versions, CMS updates, plugin compatibility, database backups. Hosting was affordable while traffic stayed modest. Beyond that, there were caches to configure and capacity to think about.

WordPress, Drupal and Joomla gave me an editorial interface. Symfony and CakePHP gave me the pieces to build something custom. Different tools, but in those projects the deployment usually ended up in the same place: application code running on a server, with a database behind it.

I eventually went deeper into backend development. Fewer websites, more applications. There, the machinery earned its place. Users, permissions, persistent state, business rules: the server had actual work to do.

But I kept carrying that architecture into projects whose entire purpose was to display a few pages of text.

## I Still Want Business Logic in the Backend

I've tried React and Vue, and the frameworks around them, including Next.js and Nuxt. I never really became comfortable with that world.

My preference is fairly stubborn: business rules belong in the backend. The frontend handles presentation, interaction and animation. It shouldn't be a second place where I have to reconstruct the application's truth.

Server-side rendering and server functions address parts of that. I know. I still don't particularly enjoy writing JavaScript, including on a server. TypeScript gives it useful checks, but it doesn't turn it into the language I want to spend my evenings in. Personal taste, fully admitted. I wrote about the contracts I prefer in [my post on strict types]({{< ref "/blog/closer-to-the-machine-strict-types/" >}}).

Then I started building more desktop software in Rust and Go. The application runs on the user's machine; its computation no longer means a server I have to provision. There can still be external APIs involved, but the program itself is installed locally.

And then I need a website to show the thing.

A description. Screenshots. A download link. Some documentation. Perhaps a blog post announcing a release.

My old reflex would have been to install WordPress. A hosted backend or a service like Firebase could also take care of much of the infrastructure. But I would still be introducing storage, permissions and application behavior for content that only changes when I edit it.

I'm one person maintaining these projects. I have enough applications already.

## Markdown Is Enough of an Editor for Me

I like Markdown because the source is still something I can read.

Headings look like headings. Lists look like lists. Links are visible. Code sits in code blocks. Much lighter than LaTeX for the kind of writing I do, and well suited to articles that will end up on the web.

I don't need a rich-text editor between me and the paragraph. I need a file, a preview and somewhere to put the images.

For this blog, an article is a directory containing an `index.md` and its assets. At the top of the file, a little front matter describes it:

```yaml
---
title: "A Website for My Software"
date: 2026-11-05
description: "What the application does and how to get started."
tags: ["Development", "Open Source"]
---
```

Below that, the article. The generator combines the content and metadata with templates to produce the page and its place in the rest of the site.

And because the source is text, Git can show me exactly what I changed. A paragraph, a link, a title. Reviewing a content change works much like reviewing code.

That suits me. Someone who publishes through a visual editor all day may reasonably want a different authoring tool.

## GitHub Holds the Content, Hugo Builds the Site

That led to a question: could GitHub do the job I was keeping a CMS around for?

For my workflow, mostly yes. The repository holds the content, templates and configuration. Git records the history. A push triggers the build and deployment. There's no content API for the browser to query; visitors receive the generated files.

This blog uses **[Hugo](https://gohugo.io/about/features/)**. It takes Markdown, metadata and templates, then builds the articles, navigation, archives and feeds. Its multilingual support also fits this site's English and French content.

The simplified path is:

```text
Markdown + templates + configuration
                  |
                build
                  |
         HTML, CSS and assets
                  |
            static hosting
                  |
               browser
```

The important change is **when the rendering happens**. Hugo runs when I publish. It doesn't need to run when someone reads.

Locally, I preview with `hugo server -D`. For production, `hugo --minify` writes the generated site into `public/`. The repository's CI builds it and checks the output; Cloudflare Pages handles the hosting and deployment workflow.

Templates still contain logic. Archives need sorting, translations need links, navigation needs building. That work happens before deployment. Once the files exist, the generator has finished its job.

## Hosting Static Websites with Cloudflare Workers and Wrangler

**[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)** can host a static site directly from a repository, including public repositories on GitHub Free. This blog uses Cloudflare Pages. For some of the project websites, including Slint Kit and YotoMediaManager, I use **Cloudflare Workers with Static Assets**, deployed through Wrangler.

The name Workers might suggest that I've put an application server back into the picture. What I'm deploying is still a directory of generated files, with a small amount of request-handling code where I need it.

### Build Locally, Upload with Wrangler

Eleventy produces an `_site/` directory containing the finished HTML, CSS, JavaScript and images. [Wrangler](https://developers.cloudflare.com/workers/wrangler/configuration/) is Cloudflare's command-line tool: its configuration tells it which directory to upload and which Worker script goes with it.

A simplified `wrangler.toml`, with illustrative names, looks like this:

```toml
name = "example-static-site"
main = "worker.js"
compatibility_date = "2026-11-05"

[assets]
directory = "./_site"
binding = "ASSETS"
run_worker_first = true
```

Underneath the project-specific scripts, publishing comes down to:

```bash
npm run build
npx wrangler deploy
```

The build creates the pages. Wrangler uploads the assets and Worker code together. Cloudflare handles [serving and caching those files across its network](https://developers.cloudflare.com/workers/static-assets/). The same commands can run in CI after the checks pass. For a local preview of the Cloudflare setup, there's `npx wrangler dev`.

The `ASSETS` binding gives the Worker access to the uploaded files. In my setups, a small handler can redirect a request to the canonical URL or adjust response headers, then hand off to `env.ASSETS.fetch(request)`. It doesn't read Markdown or render a template. The page already exists.

The [`run_worker_first` setting](https://developers.cloudflare.com/workers/static-assets/binding/#run_worker_first) makes that handler run before the assets are served. Without it, matching files are served directly by default. There is code executing on Cloudflare's side in my Worker setups, but its job is web delivery. There's no CMS process, database connection or Node server for me to keep running.

### What Is Actually Free

As of November 2026, Cloudflare documents [free, unlimited requests to Workers static assets](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/). **Worker script invocations have separate quotas and pricing.** Routing a request through a handler, as in the example above, uses that compute allowance even if the handler ultimately returns a static file. It's worth knowing which path a request takes before calling the whole thing free.

Pages has a similar distinction between [static asset requests and Functions](https://developers.cloudflare.com/pages/functions/pricing/), plus its own [build and file limits](https://developers.cloudflare.com/pages/platform/limits/). The appealing part for a small content site is how little infrastructure it needs, and how much of that fits within the included allowances.

R2 has a different job: **object storage**, for larger files I might want to serve separately. Its [Standard storage free tier](https://developers.cloudflare.com/r2/pricing/) includes storage and operation allowances, and direct egress is free. Storage and requests beyond those allowances are billable. Workers Static Assets and Pages can host the website's files themselves; a bucket is an optional addition.

The performance argument follows the same logic. Serving a prepared HTML file removes the need to execute application code or query a database to construct that page for a visitor.

A well-cached WordPress site can also serve cached HTML. The difference for me is what remains behind that cache: I no longer need to operate the CMS and database at all.

I still have to care about image sizes, CSS, scripts and the quality of the page. A static generator won't rescue a landing page carrying twenty megabytes of screenshots. What it removes is a whole category of server work that my content never needed.

## Korben Kept WordPress and Changed the Delivery

[Korben](https://korben.info/comment-jai-nettoye-repare-et-migre-17-000-articles-de-blog-wordpress.html) is a useful example at a very different scale. It's a French tech blog I've followed since its early days. In his October 2024 migration write-up, he describes working through an archive of 17,000 articles while keeping WordPress for the back office and using Hugo for the public pages.

That is the distinction I like: the tool used to **write** a site doesn't have to be the tool that **serves** it.

His editorial workflow justified keeping WordPress. Mine fits in Markdown and Git. Both approaches can end with generated HTML for the reader.

A large archive doesn't automatically require generating pages on demand. It does mean paying attention to build and deployment time. Reader traffic and publishing frequency become separate concerns: more visitors don't trigger more Hugo builds; publishing a change does.

## Eleventy for the Websites Around My Software

For the other projects, I use **[Eleventy, also called 11ty](https://www.11ty.dev/)**. Same general idea: templates and content go in, static files come out.

Hugo gives this blog a structure I like. With Eleventy, I can start with a few HTML templates and data files, then add the pages the project needs. Both tools can build blogs or documentation; these are simply the uses I've settled on.

The repositories show three variations:

- **[Slint Kit](https://slint-kit.dev/)** has guides and a component reference. Its documentation build combines Markdown, structured component data and generated examples, including interactive previews. Generating the documentation ahead of time doesn't prevent it from demonstrating a UI library.
- **[YotoMediaManager]({{< ref "/blog/yoto-media-manager/" >}})** has a product page and a user guide. Shared templates and language data produce the English and French pages; Markdown holds the documentation. The browser gets pages it can display directly.
- **[Soufflé]({{< ref "/blog/souffle-local-transcription-macos/" >}})** uses shared templates and translation files for its bilingual product website. The Rust application does the transcription. The website explains it and points people to the download.

Eleventy uses Node.js during the build. What I deploy is its static output: HTML, CSS, images and whatever browser-side JavaScript the site needs. Neither Eleventy nor a Node.js server is needed to serve those pages.

I'm comfortable with JavaScript doing that job. The build runs, produces files and exits. Visitors receive the finished pages; they don't need a client-side framework to render the content.

The finished pages can still have JavaScript: a mobile menu, search, animations, an interactive example. Static describes how the pages are produced and served. It doesn't mean every element has to sit there motionless.

## What I Still Have to Maintain

There are still generator and dependency updates, templates, CI configuration, domains and the content itself. I've reduced the maintenance job; I haven't abolished it.

I also give up immediate database-backed publishing. An edit needs a successful build and deployment before it appears. Scheduled posts need a build at the right time. Comments, contact forms and account features need an additional service or backend if I decide to offer them.

Those are real tradeoffs. For a team that needs editorial approvals, media management and a familiar visual editor, a CMS can earn its place. Korben's setup shows that it can also sit behind a static public site.

For my blog, publishing several articles a day would still mean a handful of content changes followed by builds. It wouldn't, by itself, create a need for a database at request time.

What would change the decision is behavior: private accounts, shared mutable data, transactions, personalized pages. At that point I'd design the application backend those requirements deserve. My [planning poker app]({{< ref "/blog/planning-poker-app/" >}}), for example, has live rooms and shared state. A folder of HTML cannot coordinate everyone's votes.

But an article stays the same while you read it. A download page can point at an existing release. A guide can explain how a button works without calling an API first.

I used to start those projects by choosing a backend. Now I start with the content. For quite a few of them, Markdown, a build command and HTML are the whole answer.
