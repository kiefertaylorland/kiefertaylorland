# [![Kiefer Land · AI Assurance Engineer · San Diego, CA](./assets/profile.svg)](https://kieferland.dev/)

I’m an AI Assurance Engineer at TCWGlobal. I test whether an AI agent can be talked into doing something its user can’t do directly, like reading another customer’s data.

I turn those failures into regression tests, verify the fixes, and write the security checks AI features have to pass before release.

## A test you can read

In [Hacker News Japan](https://github.com/kiefertaylorland/hacker-news-japan), bookmarks are private. I use pgTAP to check that PostgreSQL enforces that rule even when a request skips the UI.

- [Read tests](https://github.com/kiefertaylorland/hacker-news-japan/blob/main/supabase/tests/database/003-bookmarks-rls-select.test.sql) check that signed-out visitors see no bookmarks and signed-in users see only their own.
- [Delete tests](https://github.com/kiefertaylorland/hacker-news-japan/blob/main/supabase/tests/database/005-bookmarks-rls-delete.test.sql) check that one user can’t delete another user’s bookmarks.

## Selected projects

`01` **[AI Security Workbench](https://learn.kieferland.dev/)**<br>
Learn to test AI systems in 24 free modules, each ending with a hands-on build.

`02` **[Kiefer Land Design System](https://github.com/kiefertaylorland/design-system)**<br>
The EVA UI components, typography, and color palette behind my sites and this profile’s banner.

## Field notes

- [Threat modeling agentic AI](https://blog.kieferland.dev/posts/threat-modeling-agentic-ai-systems/) — What controls help before, during, and after a failure?
- [Inspecting the full response](https://blog.kieferland.dev/posts/access-control-full-response/) — What did the server send that the page didn’t show?

---

[Website](https://kieferland.dev) · [Writing](https://blog.kieferland.dev) · [Résumé](https://resume.kieferland.dev) · [Consulting](https://kieferlandconsulting.com) · [LinkedIn](https://www.linkedin.com/in/kieferland/)
