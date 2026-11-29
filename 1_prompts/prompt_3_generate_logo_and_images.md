# Prompt 3: Write the image prompts, then make the logo and photos

> **Where:** Same chat. Image generation must be turned on.
> **Time:** about 20 minutes.
> **Goal:** One logo plus 5 images, and a saved copy of every prompt you used.

## Before you paste

Make an empty folder called `images` inside your `Neonite` folder.

**The rule:** Write the image prompts *first*, look at them, then generate. This is the habit that separates good AI work from lucky AI work.

## Paste this

```
Context: My Neonite brand and my 3 T-shirts are decided. Now I need a logo and the photos for my website. Show me the image prompts before you make any images, so I can read them and change them.

Instruction: Do this in two steps and stop between them.

Step 1: Write 6 image prompts and show them to me as a numbered list. Do not generate anything yet. Wait for me to say "go".

Step 2: After I say "go", generate 2 versions of each image. Tell me which version you recommend for each and why, in one sentence each. Save the recommended version under the filename I list below, and save the other one with _alt added to the name.

Input:
- Use Neonite_brand.md for the colors, the feeling, and the 3 T-shirt descriptions.
- The 6 images I need:
  1. Logo — pick the strongest of my 3 logo ideas. Simple, flat, one color, still readable when small. It can be the brand name in a clean typeface, or a simple shape with no words. Square image.
  2. Hero photo — one person wearing the relaxed everyday tee, natural daylight, plain calm background, wide horizontal image for the top of the website.
  3. Product photo 1 — the relaxed everyday tee, shown clearly, plain background, straight-on.
  4. Product photo 2 — the cropped tee. Use the same lighting and background as Product photo 1.
  5. Product photo 3 — the long-sleeve tee. Use the same lighting and background as Product photo 1.
  6. Fabric close-up — a close view of the shirt fabric in sage green. Use the fabric named in Neonite_brand.md.
- Rules every prompt must follow:
  - Same lighting, same background style, and same mood across all 6 images.
  - Use only the Neonite colors: bone white, warm grey, deep sage green, soft black.
  - No real brand names, no real logos, no famous people, no text written on the shirts.
  - Do not describe or recreate any photo from my Alo research.
- For each prompt, also tell me the image shape (square, wide, or tall) and one sentence of alt text. Alt text is the short description a screen reader reads out loud, so people who cannot see the image still know what is in it.

Output:
- First, the 6 written prompts as a numbered list.
- Then, after I say "go": the generated images saved into the images folder as logo.png, hero.png, tee_1.png, tee_2.png, tee_3.png, and fabric.png.
- Finally, a file called images/image_prompts.md that lists every prompt, the filename it made, the image shape, the alt text, and why you picked that version.
```
