# _Modules_Unity_Site
Common Unity resources for Modules, Including Unity Install and Architecture Basics, Pivots and Hierarchy for Imports, New and Old Input Systems, Rigidbody/Trigger/Collision Matrix, and Unity IDE and Github Use

## Site

`site/` contains a lecture-only site with Lectures 01b, 02b, 03a, 03b, 04b and
05b. Serve that directory with a local HTTP server to preview the site; open
`index.html` through the server rather than directly as a file.

The lecture pages, their required images, and the shared CSS and JavaScript
were copied from [3DIMD Site](https://github.com/UOWpages/3DIMD_Site)
at commit `7426609322b7d842cc7741ac3dbb4e26c16f4d60`. The site shell and
navigation are specific to this repository, and the shell JavaScript uses this
site's title. Lecture 03a (Pivots and Animation) is the 3DIMD Lecture 10,
renamed here; it links back to 3DIMD for its related tutorials.
The source's Blender origins and pivots cheatsheet target currently returns
404 on 3DIMD; the link is retained for traceability.
Lecture 03b is labelled according
to its page title, "Input, Movement and Animation"; the source navigation
labels it "OOP in Unity". The copied pages retain their 3DIMD-specific wording
and external links.

The included Pages workflows publish `site/` on pushes to `main` or manual
dispatch. Configure GitHub Pages to use GitHub Actions before deploying.
