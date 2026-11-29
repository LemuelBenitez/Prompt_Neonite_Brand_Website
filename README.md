# Neonite website notes

Built November 15, 2026 from `Neonite_brand.md` and the recommended images and alt text in `images/image_prompts.md`.

## Sections in order

| Section | Image used once | Headline / name | Choices |
| --- | --- | --- | --- |
| 1. Header | `images/logo.png` | Neonite | Logo image plus visible brand name; Shirts, About, Sign up links lead to sections on this page. |
| 2. Hero | `images/hero.png` | One T-shirt. More days. | Five-word headline; one supporting sentence; See the shirts button. Text sits beside the person on desktop and above the image on phones. |
| 3. The shirts | `images/tee_1.png`, `images/tee_2.png`, `images/tee_3.png` | Find your fit. | Room Tee ($38), Near Tee ($36), Turn Tee ($48); each has a description, intended fit, cotton fabric, and proposed weight. Three columns on desktop, one column on phones. |
| 4. Why Neonite | `images/fabric.png` | Less fuss. More wear. | Three points on fit, cotton fabric, and planned reinforced seams; no untested lifespan claim. Image beside points on desktop and above them on phones. |
| 5. Early access | None | Keep in touch. | Disabled email input with exact notice directly below: “Demo only. This form does not collect email addresses.” There is no form submission, script, storage, analytics, or backend. |
| 6. Footer | None | Neonite | Fictional copyright line and exact wording “Class project. Not a real store.” |

## Visual choices and checks

- Bone white background (#E9E3D7), soft black text (#292B29), sage green links and button (#4E6253), plain sans-serif type, and generous space.
- All six original alt descriptions are preserved exactly. Every selected image appears once; alternates and research photos are excluded.
- Main text contrast is approximately 11.17:1; sage on bone (and bone on sage) is approximately 5.14:1, exceeding 4.5:1.
- Checked in Chrome at desktop width and in responsive mode at 400 CSS pixels wide. Header, hero, stacked product layout, early-access notice, and footer were visually reviewed.
- Source checks confirmed six unique image uses, working anchor targets, correct section order, three complete product descriptions, disabled input, and exact demo/footer notices.
- Images illustrate proposed garments; the page says so. No reviews, customer claims, press logos, purchase controls, or checkout are included.

## Preview and sharing now

1. In Finder, open the Neonite Brand folder and double-click `Neonite_site.html` (or right-click it and choose Open With → Google Chrome).
2. Scroll or use Shirts, About, and Sign up. Narrow the window to see the phone layout.
3. To share the working class project now, send the single `Neonite_site.html` file. All six images are embedded; the recipient can open it in a browser without the project folder or a server.
4. A `file:///` address works only on your own computer; do not send it as a website link.

## Sites publishing status

A private Sites project was registered as **Neonite — One T-shirt, more days**, project ID `appgprj_6afa3059d85481919d930da0e311e34e`. Its source and deployment manifest are in `site/neonite`.

**Not published:** the source synchronization failed because the environment could not resolve `git.chatgpt-team.site`. A local HTTP preview server was also blocked, so the browser preview uses the self-contained HTML file instead. No live Sites URL is being presented as a working page.

To resume publication in this chat once the Sites source connection is available, say: “Publish the existing Neonite site in site/neonite; reuse its project ID.” The remaining steps are to refresh its repository credential, push and package this source, deploy the saved version privately, and return the confirmed live URL. To share a web link with classmates afterward, explicitly request that Sites grant the intended audience access, then copy the confirmed deployed URL. A private owner-only URL alone does not grant them access.

The requested fallback is `Neonite_site.html`; it is complete and locally previewable now. Desktop and phone preview screenshots are in `site/qa`.


## November 28, 2026 update

- Centered contrasting NEONITE wordmarks on all three shirt styles and their alternate views.
- Both cotton close-ups now show the printed wordmark.
- Two New York lifestyle photographs include diverse adult men and women wearing the collection. Main hero and secondary lifestyle photograph are 896 × 504 (16:9).
- Warm beige background (#E4D2B9), live HTML hero text over a dark gradient, updated New York copy.
- Alternate product views open using native details controls; all twelve image assets are included.
- Updated dist source, images directory, brand guide, and standalone Neonite_site.html.
- Static validation passed for images, alt labels, anchor targets, and 16:9 dimensions. Browser verification unavailable: browser runtime reported missing usable CODEX_CLI_PATH.
- Publication retry blocked: source helper could not resolve git.chatgpt-team.site. Existing Site ID preserved; no deployment occurred.
