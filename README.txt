Accur8 website - deploy notes

Upload the whole folder to the root of accur8.in (keep the folder structure).
Files: index.html, style.css, script.js, assets/, favicon.ico, site.webmanifest, sitemap.xml, robots.txt, llms.txt

1. Demo form: open script.js and set DEMO_ENDPOINT to a URL that accepts a JSON POST (Formspree, Google Apps Script, or your server). Without it, the form falls back to opening an email to payroll@pastelframes.com.
2. All SEO / AEO data (meta tags, Open Graph, JSON-LD for Organization, WebSite, WebPage, SoftwareApplication, FAQPage and HowTo) is static in index.html. seo-meta.js is no longer used.
3. After going live: submit https://accur8.in/sitemap.xml in Google Search Console and Bing Webmaster Tools, then test the page in Google's Rich Results Test and the Facebook/LinkedIn share debuggers.
4. If the FAQ text on the page changes, update the FAQPage block in index.html to match it.

5. Favicon: favicon.ico (16/32/48) + assets/favicon-32.png, favicon-48.png, icon-192.png, apple-touch-icon.png. Google shows the favicon in search results only after it re-crawls the page; request indexing in Search Console.
6. Meta keywords (incl. 'petpooja payroll' / 'payroll petpooja') are in the head of index.html. Google ignores the keywords tag; it is kept for other engines and internal tagging.
7. FAQ now has 11 questions. If you change FAQ text on the page, update the FAQPage block in index.html and the FAQ list in llms.txt to match.

8. Loader (v37): brand intro. The flowing 8 appears large on a gold glow, glides into place and unspools the "accur" wordmark, a shine passes, then the screen opens like an iris from the 8. Markup is right after <body> (#ld), the gate script and image preloads are at the end of <head>, styles at the end of style.css, logic at the end of script.js. Plays once per session, skipped for reduced-motion and #hash links, click or Esc skips. Overlay only: all page content stays in the HTML for crawlers. To replay: clear sessionStorage key a8ld or open a new tab.

9. Back-to-top shift clock (v38): fixed round button bottom-right (#sc). Appears after scrolling past the hero. The gold ring fills with scroll, the centre clock runs 9:00 to 6:00 over the page, at the end it shows "Out" and a "Punched out" pill. Hover shows "Top"; click scrolls up and the clock runs backward. Markup is before script.js in index.html, styles and logic at the end of style.css and script.js.

10. Hanging pocket-watch clock (v49): the shift clock now hangs from the nav bar on a thread (#scw wrapper around #sc). It drops in after the hero, sways gently, swings with scroll speed, tugs on click and retracts at the top. Position follows the nav pill (set in script.js nh()). Styles at the end of style.css, logic in the shift-clock block of script.js. Sway is disabled for reduced-motion.

11. (v49) On screens 1280px and wider the pocket watch hangs from the top-right edge of the screen on a longer thread. Below 1280px (tablet and mobile) it still hangs from the nav bar. Change the breakpoint at the end of style.css (@media(min-width:1280px){.scw{...}}).

12. (v49) Big screens: the watch is centered horizontally between the nav bar's right end and the screen's right edge (--cx set in script.js nh()), and hangs so its centre sits at 33% of the screen height (--pt in style.css). New entrance: lowers slowly and settles with a damped swing; exit: reels quickly up under the top edge.

13. (v49) Favicons (favicon.ico, assets/favicon-32/48, icon-192/512, apple-touch-icon) are now the gold 8 alone on a transparent background, generated from assets/wordmark-8-flow.webp. The "Book a demo" button in the end section is the ghost style with the 2px gold border of the accur8 badge. Browsers cache favicons; hard refresh or re-crawl to see the change.
