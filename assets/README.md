# Supplied assets

All website photographs now come from the customer-supplied `Website design` and `Re__Files_` folders. No AI-generated images, portrait illustrations or invented logo assets are used. The supplied originals are unchanged; JPEG copies were oriented using their embedded orientation and resized to a maximum of 2000 pixels, without altering the image content. Original photographer watermarks are retained.

| Website file | Supplied source | Used for |
| --- | --- | --- |
| `images/alexandra-performance.jpg` | About Alexandra / Photos / IMG_7901.JPG | Creative Work |
| `images/alexandra-dance.jpg` | About Alexandra / Photos / IMG_7902.JPG | Home, About and creative work |
| `images/alexandra-portrait.jpg` | About Alexandra / Photos / IMG_7909.JPG | Home and About |
| `images/childrens-dance.jpg` | fuu-j-r2nJPbEYuSQ-unsplash.jpg | Retained for future use |
| `images/ballet-ensemble.jpg` | hulki-okan-tabak-E9FpIlGZXmQ-unsplash.jpg | Retained for future use; the children’s photography section was removed |
| `images/contact-movement.jpg` | milo-weiler-G1CoG40MV8Q-unsplash.jpg | Contact section |
| `images/adult-dance.jpg` | ahmad-odeh-JhqhGfX_Wd8-unsplash.jpg | Adult Dance and Home |
| `images/ocean-motion.jpg` | dave-hoefler-qxnGyJFtCMs-unsplash.jpg | Home ocean section |
| `images/ocean-light.jpg` | jordan-steranka-VmEsydI5oEo-unsplash.jpg | About |
| `images/ocean-depth.jpg` | yoo-soosang-cJJscpsiZ8E-unsplash.jpg | Home hero |
| `images/womens-stillness.jpg` | caroline-veronez-v_XGfp6SnA0-unsplash.jpg | Retained for future use |
| `images/womens-movement.jpg` | ethan-hu-QRAV42GEtHo-unsplash.jpg | Retained for future use |
| `images/womens-nature.jpg` | sonia-dauer-SBZ0bK2gkAs-unsplash.jpg | Retained for future use |
| `images/adult-outdoor-dance.jpg` | Re__Files_ / F1493651-71B0-460B-BB84-1824650424BB.JPG | Creative Work only |
| `images/childrens-ballet-window.jpg` | Re__Files_ / IMG_7830.jpeg | Children’s Dance and Home |
| `images/classical-ballet-stage.jpg` | Re__Files_ / IMG_7899.jpeg | About and Creative Work |
| `images/contemporary-blue-stage.jpg` | Re__Files_ / IMG_7900.jpeg | Creative Work |
| `images/contemporary-ensemble.jpg` | Re__Files_ / IMG_7903.jpeg | Adult Dance and Creative Work |
| `images/elemental-rock-movement.jpg` | Re__Files_ / IMG_7907.jpeg | Women’s Movement, Home and Creative Work |
| `images/elemental-stone-movement.jpg` | Re__Files_ / IMG_7910.jpeg | Women’s Movement and Creative Work |

Unsplash-sourced images have photographer captions and are not described as photographs of Alexandra’s classes. The three photographs supplied under About Alexandra are used without inventing event names, dates or photographer credits. `source-map.json` records exact relative source paths, dimensions and alt text.

## Documents

- `downloads/adult-ballet-classes.png` is an unchanged copy of `Re__Files_/New contemporary classes!.png`. Despite its filename, the flyer is headed “Adults Ballet Classes”. It gives Tuesday 5:40–7:00 pm, a five-week block starting 7 October, $80 for the block or $20 per session, at Kotinga Hall. No year is shown, so none is inferred.
- `downloads/dance-and-movement-classes.png` is an unchanged copy of the supplied class flyer.
- `downloads/term-4-2026-childrens-dance-enrolment.pdf` is an unchanged copy of the supplied two-page form. It is a printable PDF with no interactive form fields. The website does not collect enrolments or process payments.

## Copy provenance

- The biography is taken from `About Alexandra/Biography/my bio.docx`. `my bio copy.docx` has identical paragraph text.
- Adult Dance uses all paragraphs from `Re__Files_/ballet and contemporary dance copy.docx`. Women’s Movement uses all paragraphs from `Re__Files_/women’s intuitive movement blurb copy.docx`, including the fortnightly moon rhythm, 1.5-hour duration and $20–30 session price. These descriptions replace the previous biography excerpts on those two pages.
- Home and Creative Work retain relevant biography excerpts. Home offering summaries follow the updated adult and women’s pages. The old women’s weekly Wednesday time is removed because the new description specifies fortnightly sessions without a day/time.
- Only an obvious spacing error was corrected: `StefanaSerafinaand` → `Stefana Serafina and`. Wording is otherwise retained, with trailing whitespace removed and normal HTML escaping.
- Classes, days, times, venue, teacher and `connect@depthofmotion.nz` come from the class flyer.
- Fees, the nine-week term, sibling discount and enrolment information come from the Term 4 2026 form.
- Brand name, tagline, featured quote, Mohua / Golden Bay location and `alive@depthofmotion.nz` are retained from the original user brief.
- No content was available in the supplied logo folders, so the header uses a text wordmark. No fake project titles, sample events or generated descriptions remain.

## Source discrepancy

The flyer says Intermediate & Senior Ballet is for ages 9–15; the term-specific form says Intermediate Ballet, ages 9–14. The website currently follows the form and flags the discrepancy beside the timetable. Confirm the range before removing the note. The flyer calls the contemporary class “Choreographic Lab”; the form calls it “Choreographic Contemporary”. The website preserves the flyer name in the timetable and the form name in the fee table.

## Fonts

Self-hosted Cormorant Garamond and EB Garamond remain in `fonts/`. The main “Depth of Motion” heading uses Cormorant Infant at weight 600, with italic lettering for “of Motion”, following the customer’s request for a slightly bolder, more artistic heading. All three font families include their SIL Open Font Licences. `fonts/fonts.css` maps local files to their family, style and weight. There are no external font requests.

## Link flourishes and colour accents

The small link arrows are decorative inline SVG spirals with directional tips. They are hidden from assistive technology; the existing link text supplies the accessible name. Downward and upward variants identify scrolling/download and back-to-top links. Their shared size and colours are controlled by `.spiral-arrow` in the stylesheet.

The home hero button uses a darker red (`#571818`), bolder 13px lettering and no border. Blood red (`#6B1E1E`) accents small details. Decorative number badges have been removed from the offering cards. Adult Dance uses dusky pink and Women’s Movement uses blood red. Spiral links use blood red on light surfaces and gold on dark surfaces.

The footer includes accessible Instagram and Facebook SVG icons linked to the profile URLs supplied by the customer. These are ordinary links, with no embedded feeds or tracking scripts.

## Creative Work film and expanded photographs

Creative Work now uses eight supplied dance photographs in its lead image, stage, outdoor movement and creative practice sections. Existing biography paragraphs remain unchanged; no project names, performance dates or photographer credits have been invented. All photographer watermarks remain in the copied image files, and gallery photographs retain their full aspect ratios.

The film is embedded from the customer-supplied YouTube video `dOwCgA31fg4`, using `https://www.youtube-nocookie.com/embed/dOwCgA31fg4`. The responsive iframe has a descriptive title, lazy loading, fullscreen permission and an origin referrer policy. The film starts muted when at least half the player enters view, and pauses when less than one fifth remains visible or the browser tab is hidden. Visitors can enable sound using YouTube’s controls. Manual pauses are respected, the film does not automatically loop after ending, and reduced-motion preferences retain manual playback. If autoplay is blocked or the API is unavailable, normal manual controls remain available. A direct “Watch on YouTube” link remains available below the player.

The former compressed MP4 has been moved to the ignored `artifacts/video-backup/` folder and is excluded from the deployable site and ZIP. The original file in Downloads remains unchanged. `images/creative-film-poster.jpg` remains available as a still extracted at 00:10 from the original film; it is no longer used by the YouTube player.

The outdoor dance photograph `adult-outdoor-dance.jpg` appears only in Creative Work. Adult Dance and its homepage card use the earlier Ahmad Odeh photograph, with photographer credits restored.
