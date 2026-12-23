# Lookbook Studio

A browser tool for designing garment lookbooks. You put pieces from a linework library on a figure, save the looks, lay them out as linked web pages, and download the result as one website file. It runs in the browser and needs no account.

Demo repository: `afro-architect/lookbook-studio-demo-2026`

## The idea

Most garment drawings assume one body. Lookbook Studio starts from the opposite question: how does a design work across a wide range of sizes and body types, and how can a designer show that honestly?

- **Designs shown on many bodies.** The Fitting room combines size (US 4 to 26), body shape, bra band and cup, skin tone and optional body features. Tops and bottoms follow the figure's width, and you can adjust each piece.
- **Looks, not single garments.** A designer builds a look, saves it, and compares looks side by side.
- **Plain pages, owned by the designer.** The lookbook downloads as one HTML file with every page linked together, with nothing to host or sign into.
- **Pattern information stays honest.** Technical pages label flats and pattern pieces as references, not graded patterns.

## Inspiration

Lookbook Studio is inspired by *Survival of the Thickest*, the Netflix comedy co-created by Michelle Buteau and Danielle Sanchez-Witzel, in which Buteau stars as a size-inclusive stylist. The series is based on Buteau's 2020 essay collection of the same name. This tool is an independent project and is not affiliated with or endorsed by the creators, Netflix or the publisher.

## The working spaces

Six are working now. Fit check is third in the bar and works on photos only.

1. **Lookbook.** Lay out pages from panels. Drop pictures and words into panels, size them, link pages together, and preview the buttons.
2. **Garment planner.** Questions about who the garment is for, where they will wear it, and what they will do in it, checked against the pieces in the look.
3. **Detail library.** Reference pictures for each garment detail (peplum, godet and so on). Name a file after the detail and it sorts under that term. Each term has a small question-mark button. Hover, focus or tap it for a plain-language meaning.
4. **Fitting room.** Put pieces on the figure, change color and size, and save looks.
5. **Technical.** Makes a technical page for one garment: front and back flats, pattern pieces, a cutting guide, assembly steps and notes, linked back to the cover. Pages you made are listed under the form with Open and Remove buttons. Removing one also removes the cover button that linked to it, and Undo brings it back.
   You can start from the pattern inventory, a saved look, or what is on the figure now. The page then picks up the details from the pieces in the Fitting room, the details ticked in the Garment planner, and the Detail library pictures. You can untick any detail. It adds numbered pattern callouts, assembly steps in a usual sewing order, and an annotation key that explains the marks used (callouts, cutting and stitching lines, grainline, notches, darts and so on). Marks vary between pattern companies, so the key defines them for that page. A refresh button updates those panels when your selections change, and leaves panels you wrote yourself alone. Details without a built-in note are marked as needing your own.
   Pages made from your selections follow a three-column technical sheet: 01 pattern pieces and cutting guide, 02 technical flats with leader-line callouts, and 03 sewing assembly steps, with a title strip, fabric recommendation and annotation key. On narrow screens, and in the editor preview, the columns stack. The pieces, flats and picture slots fill in on their own from your selections. The `images` folder holds 26 reference technical sheets, one for each matched top and bottom pair in the Garment Linework Library (technical sheets, pages 15 to 40). Sheet 05 goes with 05T and 05B, and so on. The inventory lists all 26 styles, and the Fitting room pieces pick the matching sheet on their own. The 20 inventory designs each have one, and picking a design chooses its sheet. The Technical tab can also attach any sheet to a page. The paper color and a fabric tint for the gray fills can be changed. Lines stay dark, and white garment areas take the paper color. Colors are applied in the browser, so they work when the lookbook is opened from the site, and the downloaded lookbook carries the colored sheet inside it. Two example templates fill in on their own. The cutting layout places your Fitting room pieces on folded fabric, with blanks for how many to cut. The assembly diagram groups the steps in sewing order and uses your Detail library pictures where a detail has one.

## Saving, opening and resetting

Your work saves by itself in your browser, on your device. Clearing browser data, using a private window or switching devices loses it, so download a copy now and then. Everything is under **My work: save, open, reset** in the left panel.

- **Save everything.** One file with your lookbook, looks, planner answers and every upload.
- **Save library uploads only.** A file with just your pictures, pieces and detail pictures, so you can reuse a library in another lookbook.
- **Open a saved file.** A file with everything replaces what you have now. A library-only file adds its uploads to yours.
- **Undo and redo.** The Undo and Redo buttons at the top of the left panel cover the figure, board, lookbook pages, saved looks and planner answers. After a reset or a deleted upload, a bar offers Undo for 10 seconds. A reload clears that, so save a copy first if you might want the work back.
- **Reset a section.** Lookbook pages, Garment planner answers, Fitting room, Technical pages, Detail library pictures, or your uploaded pictures and pieces, each with a clear note of what it removes and a chance to save a copy first. There is also a reset for everything.

## Fit check (photos only)

Fit check is the third toggle in the bar. It works on one photo at a time. It is an early tool that suggests, and you decide.

### Intent and target date

Fit check is in training. The goal is camera analysis: point the camera at clothes and have the details noted from the Detail library. Today it only suggests from a photo. Training has not started, and it does not learn from your photos or taps.

Target to ship camera analysis: April 2027. This is an estimate. Before then it needs:

1. Photos collected with permission, across a wide range of skin tones and busy scenes.
2. Training on those photos, with some held back for testing.
3. Testing on real phones, including the Galaxy Z Fold.

How it works:

1. Tap "Download and turn on". This is about 140 MB, so nothing downloads until you tap.
2. Pick a photo of one person, then tap "Check this photo".
3. For the neckline, the sleeves and the legs or skirt, it lists three choices with the closest first. Tap the one you see, or "None of these". It says "Not sure" when no choice stands out, and "Could not see this area" when it cannot find it.
4. You can save the photo with your choices marked.

The photo is read in your browser. It is not uploaded or saved. The model files come from Google, Hugging Face and jsDelivr, so those services see a normal download request.

What is inside: Google MediaPipe finds the clothes and the body pose, and Marqo FashionSigLIP compares each area with short text descriptions. Both are Apache 2.0.

It does not check other details (pleats, peplums, wraps and so on), compare with your Garment planner notes, use a live camera, or learn from your taps.

Plan order: preload vectors first, then photos (this step), then planner comparison, then live camera. The text descriptions are preloaded as vectors inside the page.

### What was tried

1. First try: OWL-ViT, an open object finder, searching for Detail library words. It failed. Boxes covered most of the torso and labels were often wrong. An off-shoulder puff-sleeve top never got "off-shoulder" or "puff sleeve". A puffer jacket got "Halter". OWL-ViT is also built on OpenAI's CLIP design.
2. A popular clothing cutout model (SegFormer clothes) was ruled out because its license is research and non-commercial only.
3. Current: find the person and clothes first, then compare each area with a short list. Much better.

### Test results

23 photos from Pexels and Wikimedia Commons: 22 of darker-skinned people and 1 of a light-skinned person. They include markets, a shop aisle, studio shots and several plus-size people. Correct answers were written down before the models ran. 9 photos were used to choose settings. The other 14 were held back, and their results are below (headless Chrome on a computer).

| Area | Area found | First choice right | In top three |
|---|---|---|---|
| Neckline | 12 of 13 | 8 of 12 | 10 of 12 |
| Sleeves | 12 of 14 | 12 of 12 | 12 of 12 |
| Legs or skirt | 5 of 7 | 5 of 5 | 5 of 5 |

On the 9 setting photos the sleeve first choice was right only 4 of 7 times (top three: 7 of 7), so sleeves will not always be this good.

Misses seen:

- A keyhole-neck close-up, a small person among baskets and a seated woman in a long draped dress got nothing for one or more areas.
- Keyhole was suggested for a round neck under a patterned robe.
- A puffer jacket sleeve was called "Statement sleeve".
- It can offer a legs or skirt guess when the legs are mostly hidden.

Limits: this is a small test done by the builder, not by wearers. With one light-skin photo, it cannot compare results across skin tones. Google's own testing of the clothes finder scored lower on the darkest skin tones (Monk 9 and 10) than on others. Not tested: a real phone or tablet, Galaxy Z Fold, touch, the phone camera, men's clothing, children or live camera.

## What we'd like to test

This is a working plan, not an established protocol. We haven't run these steps with participants, and they may change. The 23-photo Fit check test above was run by the builder, not by wearers.

Questions:

- Does the figure feel recognizable across sizes and body shapes?
- Does the language for body features feel respectful and useful?
- Can someone use a technical sheet to make or alter a garment?
- How often does Fit check name details correctly across skin tones, lighting and busy backgrounds?

Steps it might involve:

1. Invite a small group of adults who vary in size, skin tone and sewing experience.
2. Explain what's collected, where it's stored, who can see it and when it's deleted, then get consent. Body features stay optional, and anyone can skip a question or stop.
3. Ask each person to set up a figure, try a few details and make a technical sheet, on their own phone or tablet.
4. Ask what felt accurate, what felt off and what was missing.
5. For Fit check, use photos shared with permission, write down the right answers before running them, and report misses by skin tone and setting.
6. Have someone who sews review whether the sheet's steps make sense.
7. Publish what we learned, including what failed, and say what we changed.

What we won't do: ask a model to judge anyone's body type, challenging areas or skin color.

## Garment library and linework

The linework library comes from the designer's own garment sketches. The sketches were reworked and converted to SVG with AI help (see below). Tops, bottoms, sleeves and details each have filters, such as Sleeveless or Long sleeve for tops. The library has no short-sleeve tops yet.

## Use of AI assistance

Monica Leslie designed and directs the tool and is responsible for it. Three AI tools helped, and none of them is an author. Roles follow the [CRediT contributor taxonomy](https://credit.niso.org/).

| CRediT role | Who | What they did |
| --- | --- | --- |
| Conceptualization | Monica | Idea for the tool: turning styles into technical sheets, and widening access to design for people with few flattering options. Called for size inclusion, optional body features, affirming everyday language, skin tones and undertones, and Fit check |
| Investigation | Monica | Compiled the common names for body concerns alongside their clinical terms, and supplied reference technical sheets and larger-size fitting guidance |
| Resources | Monica | Garment designs, sketches, the pattern inventory and reference sheets |
| Methodology | Monica, Perplexity | Monica defined how a look moves from fitting room to technical sheet, how the figure should follow sizing and body-type conventions, and the choice not to have a model judge body type, challenging areas or skin color. Perplexity proposed and built the technical methods |
| Visualization | Monica, Gemini, Perplexity | Monica set the look of the pages and linework, directed the figure's volume and relief, and suggested the copper undertone. Gemini reworked the garment linework. Perplexity built the pages and figure to match |
| Data curation | Monica, Copilot | Monica organized the files. Copilot did batch conversion of the drawings to SVG |
| Software | Perplexity | Wrote and revised the code |
| Validation | Monica, Perplexity | Monica tried versions on her own devices and reported fit, proportion, layout and touch problems. Perplexity ran layout checks and the Fit check photo tests |
| Writing – original draft | Perplexity | First drafts of the on-screen help text and README |
| Writing – review and editing | Monica | Reviews and edits the words and decides what stays |
| Supervision and project administration | Monica | Sets the direction and approves each change before it goes live |

Formal analysis and funding acquisition do not apply to this tool. The same statement is in the app under "Use of AI assistance".

## Running it

Open `index.html` in a browser. To publish it, serve the file from any static host, such as GitHub Pages.

## Library art

Tops 06T to 26T and bottoms 01B to 26B now come from the Garment Linework Library crops, traced into vector (SVG) art, so the Fitting room and Technical tab use the same shapes as the library. Each traced piece is split into layers, a dark line layer and soft shadow layers over a clear body, so the Fitting room fill color shows true and the lines and shadows stay put. The tracing is approximate because the source crops are small grayscale pictures. Pieces 01T to 05T keep their original linework, and 21T (Sculpted trench bodice) is now included. Replace any piece with your own SVG using Upload. Page size defaults now read XS to 4XL.

### Replace library art

In the Detail library, the Garment art panel lists every top and bottom. Click one to replace its drawing, or use Replace by file name and drop several files named by code, like `07T.svg` or `14B-trouser.png`. PNG, JPG, WebP and SVG all come in as plain RGB. With Keep the lines and clear the fills on, light and gray fills are cleared so the Fitting room fill color changes without touching the linework. Drawings that are mostly dark fill are kept as drawn. Restore brings the original back. Replacements are kept in your browser, so use Save my work to keep them.

### Sorting garments into term cards

In the Detail library, Garment art is sorted by number into Tops, Bottoms and Sleeves. Each piece is already in the term cards that match its name, like Pleats or Wrap, and the cards show those pieces as small pictures with their codes. To move one, tap a drawing to select it, then tap Add here on a card. Or drag a drawing onto a card. Touch screens need a short press before the drag starts, so scrolling still works. The small x on a picture takes it out of that card. Hover or long press shows the code, name and terms.

### Figure

The Fitting room figure is a lit mannequin built from shapes: swept spheres for the arms, legs and neck, stacked slices for the torso, and an ellipse head. The shapes are joined, trimmed along the inseam, and lit with soft highlights and shadows. Proportions come from a US misses size chart (size 8 is bust 37, waist 29.5, hip 39 in), applied as ratios to size 8. Four menus combine freely: Size (US 4 to 26), Shape (straight, hourglass, pear, apple, inverted triangle), and an optional bra band and cup (30 to 54, AA to H, or From size). For example, size 18 hourglass with a 44H bust, or size 8 pear with a 38B. Arms follow shoulder and bust girth, legs follow the hips, and the neck and head grow in smaller steps. Bust is drawn as front-view width only. A line under the menus shows the bust, waist and hip in inches or centimeters. A panel below it takes your own bust, waist and hip, or a pasted brand size chart (size, bust, waist, hip per line) that replaces the built-in one. Tops and bottoms are drawn in thin horizontal strips, each widened to follow the figure at that height, so they take the waist and hip curve. Undo and Redo also sit on the figure board. Choices are saved with each look, and looks saved earlier open at the nearest size and shape.

## Phones: the Colors and sizes button

In the Fitting room on a phone, tap Colors and sizes (bottom right) to open the color, print and size controls in a panel at the bottom of the screen. The figure stays visible above it. Tap Close to put it away. On a wide screen the controls stay beside the figure as before.

## Body features (optional)

Why this is here: most fitting tools show one smooth body and leave people to guess how a garment will treat the parts of their own body they think about most. Many people, in every size, wonder whether a short sleeve hides or draws attention to loose upper arms, or how a waistband sits over a soft belly. Those are fair questions about clothes, and a tool for dressing real people should be able to answer them.

How it is meant to be used: it is optional, it starts off, and nothing is required. The everyday name is first, because that is what people actually say, and the clinical term sits under it so people can use the words their doctor or physical therapist uses. The shapes are for comparing garments. They are not a diagnosis, a goal or a judgment, and every body is a good body to dress. Lipedema is a medical diagnosis, so that control only draws the shape.

What it does: under the size menus, Body features lets you add soft upper arms, a lower belly fold, a rounded mid-belly, fullness at the waist sides, over the pubic bone, at the outer hips and thighs and under the chin, lower-set breasts, inner thighs that touch and fuller legs. Each has None, Light, Medium and Full. With soft upper arms on and a sleeve placed, the page says how much of that area the sleeve covers and whether the hem lands across the widest part. Sleeves now hang along the arm.

Limits: the figure is a front view, so a soft or lower-set bum, back rolls and bra-line fullness, and skin texture such as cellulite, stretch marks and crepey skin are not drawn yet. Shapes are estimates. Sleeves are drawn flat and do not drape over the arm.

## Middle of the garment

Tops and bottoms have a Middle of the garment card in the style panel. Middle width pinches or widens one band, Middle height moves that band up or down the garment, and Middle spread sets how far the change reaches. This is for a waistband that sticks out when the rest of the fit is right, and it will help with pants. Reset size and place puts it back. The garment is cut into 128 thin bands, so a strong pinch can show faint steps along the edge. It changes width only, not the fabric folds or drape.

On the figure: when a top or bottom is selected, two round arrow handles sit on its sides at the middle band. Drag one sideways to pinch or widen the middle, and up or down to move the band. On a touch screen you can also pinch with two fingers across the garment: where your fingers land sets the height, and spreading or closing them sets the width. Not yet tested on a real phone or on the Galaxy Z Fold.

## Fit to the figure and saved fits

When you place a top or bottom, Lookbook Studio reads where its waist is and pinches the middle band so the waistband sits on the figure's waist at the chosen size and shape. It only makes small changes, up to 30% narrower or 10% wider, and it will not widen a gathered or draped waist much. If you change size or shape, garments you have not adjusted by hand are fitted again. Anything you set by hand is left alone.

In the Fit card: Fit to figure refits now, Save fit for this size and shape or for every size remembers your numbers for that garment, Forget saved fit removes them, and Auto-fit new garments turns the automatic step on or off. A saved fit wins over the automatic one. Saved fits live in this browser. They are estimates from the garment outline, so a peplum, wrap or flared piece may still need a nudge. Not yet checked on a real phone.

Head size: the head now grows and shrinks with the figure, using the same body mass as the arms and legs, so a larger size no longer has a head that looks too small for its shoulders. The change is modest on purpose, because real heads grow less than torsos.

Skin tone: the figure can be a plain mannequin or one of four skin tones, Light, Medium, Brown and Deep dark, in the Skin tone menu above Shape. The tone is saved with each look. These are four starting points, not a full range, and the lighting is drawn from shapes, so very dark tones show less shading than a photo would. A custom color picker could be added.

## Skin tone and the foundation match

The figure has five ready skin tones. "My match" opens a panel with three ways to set a tone: pick a Fenty Beauty Pro Filt'r Soft Matte shade (100 to 498), set a depth from 1 to 10 and an undertone (cool, neutral, warm, olive or copper), or pick any color.

Why: a figure that can only be one tone makes the sample sheet less useful for the people it is for. Foundation shades are a vocabulary many people already use to describe their own skin, so they can match the figure to a client or to themselves without guessing at numbers.

What it is and is not:
- Fenty does not publish color values, so the colors are my approximations of the shade words and a depth scale. They are not brand swatches. Screens differ, so judge by eye, or use "Any color".
- Depth steps use the Monk Skin Tone Scale colors. Each shade's depth step and undertone group come from the [Glam Bestie Fenty shade table](https://glambestie.com/foundation-shades/fenty-pro-filtr), which is that site's reading and not Fenty's. The shade words are Fenty's, for example on its [shade 185 page](https://fentybeauty.com/products/pro-filtr-soft-matte-longwear-foundation-185).
- Fenty is moving from Soft Matte to Pro Filt'r Fluid Flex, whose codes look like 386W, so the numbers here may not match newer bottles. Depth and undertone still work.
- Copper is my addition for red and bronze undertones. Fenty's shade list has no copper group, so no shade maps to it. It was added after the first version read orange at depth 7 by accident, and neutral and cool at depths 6 to 8 were toned down.
- Lighting is drawn on the figure, so the deepest tones show less shading than light ones. I checked all four undertones at depths 1, 3, 5, 7, 9 and 10 in headless Chrome. I did not check on a real phone.
- Not affiliated with Fenty Beauty.

## Fitting guidance in technical sheets

The fitting appendix in the Garment Linework Library PDF explains how to change patterns and assembly for larger sizes. Technical sheets now add two lists, "Pattern changes for your size" and "Assembly checks for your size", when the size is 14 or more, or when full bust, belly, thigh or outer hip features are set. Tops, bottoms, low belly and inner thigh each get the steps that apply to them.

Limits: these are the general fitting steps from the appendix, not a graded pattern for your size. The appendix has nothing specific for upper arms or sleeve width beyond checking the sleeve top when the armhole changes, so none was added. Tested in headless Chrome at size 6 (no lists) and size 16 (lists shown).

## Naming saved looks

Each saved look has a Rename button under its card. Type the new name and press Enter, or tap away to keep it. Press Escape to cancel. Renaming the current look with the name box above the figure also renames the saved one. Lookbook pages and technical sheets that use the look show the new name.

## Detail pictures in assembly panels

The assembly steps and the assembly sequence diagram on technical sheets used to take a detail picture only when its term matched a detail on the garment exactly. Now, when a step has no exact match, it uses a picture from the same family in your Detail library. The families are sleeves and cuffs, necklines and collars, waists and closures, legs and hems, and shaping (darts, pleats, gathers, folds, drapes). For example, a balloon sleeve picture fills the sleeve step of a garment tagged with a statement sleeve. The Detail references panel uses the same rule.

A balloon sleeve now has its own built-in pattern and assembly note, and any detail with a sleeve, neckline, waist or leg word in its name lands in the matching assembly step instead of the generic one.

Limits: the match is by the words in the detail's name, so a picture named something unrelated will not be picked up. The first matching picture is used, and the step boxes for cutting and pressing still have no picture. I tested with a stand-in balloon sleeve picture in headless Chrome, since the pictures you loaded live in your own browser and I cannot see them.
