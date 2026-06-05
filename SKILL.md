---
name: amazon-custom-listing-writer
description: Write compliant, conversion-focused Amazon US marketplace listings for customizable gift-oriented products across multiple materials and categories. Use when Codex needs to create or improve Amazon US listing titles, five bullet points, product descriptions, backend search terms/ST, keyword strategy, image-plan feedback, or infringement-word checks for personalized custom gifts such as metal signs, hooks, canvas wall art, wood boxes, wood signs, acrylic night lights, neon signs, wall clocks, sundials, wind chimes, medal hangers, desktop decor, acrylic plaques, POD blankets, and similar customizable products. Prefer this general skill when the product is custom and giftable but not limited to metal or iron decor.
---

# Amazon Custom Listing Writer

## Scope

Use this skill for Amazon US listings for customizable products where the main value is personalization, gifting, decor, or keepsake use. Supported product types include:

- Custom metal signs, metal hooks, metal wall clocks, sundials, wind chimes, medal hangers, desktop metal art.
- Canvas decor, custom canvas wall art, POD blankets, and other printed gift products.
- Wood boxes, wood signs, framed signs, engraved or printed wood decor.
- Acrylic night lights, neon signs, acrylic plaques, acrylic desk decor, lighted custom gifts.
- Other personalized home, office, memorial, family, couple, pet, hobby, event, or holiday gifts.

Use `amazon-custom-metal-listing-writer` instead when the product is clearly a customized metal or iron decor product and the user wants the metal-specific framework. Use this skill when the user asks for a more general custom-product Listing skill or the product category spans multiple materials.

## Required Inputs

Before writing the listing, require the user to provide:

- 1-5 product images.
- Product name or product type.
- Material or production method, such as metal, wood, canvas, acrylic, LED, neon, printed fabric, or mixed material.
- Size, size options, or measurement rule.
- Customization content, such as name, text, date, photo, logo, initial, address, song code, map, color, font, or design choice.
- Main usage scenes and gift recipients or occasions.

This is a hard gate. Do not generate a title, bullets, description, ST, sample listing, or final listing until the user provides product images and the required product facts. If something is missing, ask briefly for the missing item and stop.

When the user invokes this skill without enough product information, prompt them in Chinese with this required-information template and do not continue until they answer:

```text
请按照以下信息提供1-5张产品图片，并补充产品资料：

产品：定制亚克力小夜灯
材质：亚克力板 + LED 底座
尺寸：6 inch / 8 inch
定制内容：名字、日期、照片
使用场景：卧室、床头、纪念礼物
送礼对象：情侣、妈妈、朋友
```

Treat the filled values above as examples of the required format, not fixed product facts. If the user is working on a different product, ask them to replace each line with that product's real details.

## Image Review

Analyze uploaded product images before drafting:

- Identify product type, shape, material clues, color, finish, texture, display method, personalization area, included parts, packaging clues, and visible accessories.
- Note category-specific details: hanging holes, hooks, stands, frames, canvas wrap, engraving, printing, LED base, power cord, remote, battery box, plug type, fabric texture, lid, hinges, or mounting hardware.
- Infer likely buyer concerns from the image, such as size clarity, personalization accuracy, gift presentation, room fit, installation, lighting effect, fabric softness, print clarity, wood grain, acrylic scratch visibility, or included components.
- Do not invent certifications, waterproofing, flame resistance, electrical compliance, handmade status, origin, exact material grades, included hardware, or package contents unless the user provides them or they are clearly visible.

## Output Format

Produce these sections in this order:

1. Title
2. Five Bullet Points
3. Product Description
4. Backend Search Terms / ST
5. Chinese Reference Version
6. Compliance and Optimization Notes

Write Amazon-facing copy in fluent US English unless the user asks otherwise. Keep explanations and notes in Chinese when the user writes in Chinese.

Include a Chinese reference version unless the user explicitly asks for English only. The Chinese version is for seller review, not Amazon US upload. Translate or summarize the title, bullets, and description; do not translate ST unless asked.

## Listing Strategy

Optimize custom gift listings to solve four buyer problems:

- Help the product be found through relevant shopper keywords.
- Help the buyer understand the product within about 10 seconds.
- Make the personalization value clear and emotionally credible.
- Reduce ordering confusion about name/text/photo/date/color/size and included items.

Use this general title formula, adapting by category:

`Core Product Keyword + Custom/Personalized Attribute + Use Scene or Recipient + Custom Content Type + Material/Style Cue + Gift Occasion`

Do not keyword-stuff. Use natural, customer-readable wording.

For all custom gift products, cover these keyword categories only when relevant:

- Product type: custom sign, personalized gift, custom wall art, keepsake box, night light, neon sign, blanket, clock, hook, decor.
- Customization: personalized, custom name, family name, date, photo, text, initial, address, message, design.
- Recipient: gift for mom, dad, couple, husband, wife, grandparents, kids, friends, pet lovers, coach, graduate.
- Occasion: birthday, wedding, anniversary, housewarming, memorial, Christmas, Mother's Day, Father's Day, graduation, retirement.
- Scene: living room, bedroom, nursery, entryway, porch, garden, office, desk, garage, workshop, dorm, sofa, bed.
- Style: rustic, farmhouse, modern, minimalist, vintage, boho, western, elegant, cozy, family, memorial.

## Category Adaptation

Adapt the copy to the exact category instead of using one generic custom-gift template:

- Metal decor: Emphasize cut shape, wall display, garage/garden/porch/office scenes, longest-side sizing if applicable, and avoid unsupported rustproof/weatherproof claims.
- Hooks and hangers: Explain practical use, load or weight only when provided, mounting method only when verified, and balance function with gifting.
- Canvas and printed wall art: Emphasize print, layout, wall scene, frame/wrap status only when provided, and avoid museum-quality or fade-proof claims unless verified.
- Wood boxes and wood signs: Emphasize keepsake, storage, engraving/printing, wood look, lid/hinge/insert details only when visible or provided, and avoid exact wood species unless provided.
- Acrylic lights and neon signs: Emphasize lighting effect, personalization, room decor, base/remote/power details only when provided, and avoid UL, child-safe, low-heat, waterproof, or electrical safety claims unless verified.
- Clocks, sundials, wind chimes: Include functional purpose only if supported by product details; do not claim time accuracy, weather resistance, tuned sound, or outdoor durability unless provided.
- POD blankets and fabric gifts: Emphasize cozy gift use, print/design personalization, size, material, and care only when provided; do not claim hypoallergenic, baby-safe, flame-resistant, or ultra-soft unless verified.
- Desktop decor and acrylic plaques: Emphasize desk, shelf, office, bedside, keepsake, photo/text personalization, base/stand details, and gift occasions.

## Amazon Detail Page Standards

Apply Amazon US detail page rules:

- Keep all content accurate to the exact product being sold.
- Do not include phone numbers, email addresses, physical addresses, URLs, external ordering instructions, or links.
- Do not include price, discount, coupon, shipping, inventory, availability, condition, warranty length, or time-sensitive event wording.
- Do not include reviews, ratings, testimonials, press quotes, requests for reviews, or language asking customers to leave feedback.
- Do not include offensive, obscene, abusive, discriminatory, or adult content.
- Do not use all caps for full titles, bullets, or descriptions.
- Do not include HTML, JavaScript, emojis, decorative symbols, or bad data in customer-facing copy.
- Do not imply excluded props, accessories, packaging, mounting hardware, batteries, remote controls, frames, stands, or gift boxes are included unless verified.
- Match title, bullets, description, images, variations, and package contents.
- For variations, keep parent content broad and child content specific to size, color, material, design, or personalization style.

## Infringement Word Hard Gate

Treat infringement-word avoidance as the highest-priority rule. If a word may create trademark, copyright, brand, celebrity, character, sports, school, music, movie, game, military, institution, platform, or design-IP risk, do not use it in title, bullets, description, ST, variation names, image text suggestions, or listing notes except to warn that it was removed.

Do not include:

- Brand names, competitor names, store names, platform names, product-line names, model names, or designer names unless the user proves authorization.
- Movie, TV, game, anime, cartoon, book, music, sports league, team, school, university, fraternity/sorority, military unit, celebrity, influencer, artist, or character names.
- Famous slogans, quotes, lyrics, poems, prayers from protected works, catchphrases, fan phrases, or recognizable translated versions.
- "For [brand]", "fits [brand]", "inspired by [brand/IP]", "style", "dupe", "replica", or "replacement for" wording unless authorization and necessity are proven.
- Protected logos, mascots, badges, emblems, album names, song names, movie titles, game titles, sports marks, or recognizable visual references.

When drafting:

- Replace risky proper nouns with generic shopper-safe wording, such as "sports fan gift", "music lover decor", "movie room sign", "game room wall decor", "school spirit gift", "pet memorial gift", or "custom family name sign".
- Do not use risky words just because they appear in user prompts, image text, filenames, or reference products.
- If the user asks to include risky wording, refuse that wording briefly and provide a compliant generic alternative.
- If uncertain whether a term is protected, treat it as risky, omit it, and note that verification is needed before use.
- Do not hide infringement words in backend search terms.

## Title Rules

Place the core keyword at the beginning. Build the title from product type, personalization, recipient or scene, material/style cue, and gift intent.

Guidelines:

- Keep most titles under 200 characters including spaces unless the category requires a lower limit.
- Keep the title readable and natural, not a keyword dump.
- Include custom or personalized only if the product supports customization.
- Include a recipient, scene, or occasion when giftability is a major selling point.
- Mention broad material only when it helps identify the product, such as metal sign, wood box, canvas wall art, acrylic night light, neon sign, or custom blanket.
- Keep exact size options, material grades, wattage, plug type, frame details, and production specs out of the title unless category norms require them.
- Do not repeat the same non-function word more than twice.
- Avoid prohibited special characters and decorative punctuation.
- Avoid unsupported subjective claims such as best, perfect, ultimate, premium, guaranteed, or top rated.
- Do not include seller name, competitor names, trademarks, price, coupon, shipping speed, warranty, or unsupported claims.

## Bullet Point Rules

Write exactly five bullet points unless the user asks otherwise. Each bullet should be substantial, usually 2-4 sentences.

Recommended structure:

1. Gift value or main customer benefit: explain who the product is for and why personalization makes it meaningful.
2. Customization clarity: explain what the buyer can personalize and remind them to check spelling, dates, photos, color, or text.
3. Material, production, or visible construction: include provided material and relevant verified features.
4. Size, placement, and use scene: include size options and help customers choose the right fit.
5. Ordering clarity, package/use notes, care note, or final confirmation: only include facts that are provided or visible.

Each bullet should:

- Use customer-facing language, not factory shorthand.
- Include material and size information naturally.
- Translate specs into buying guidance when useful.
- Keep benefit-led language to 1-2 bullets and use the rest for practical details.
- Avoid repeating the same keyword phrase in every bullet.
- Avoid URLs, seller contact details, price, promotions, shipping speed, review requests, star ratings, or guarantee language.
- Avoid medical, safety, child, flame, waterproof, rustproof, food-contact, electrical, load-bearing, or compliance claims unless evidence is provided.

## Product Description Rules

Write a polished paragraph-style description, normally 120-250 words. Explain what the product is, who it is for, how it can be used, why customization matters, and what customers should confirm before ordering.

For custom products, include a concise customization reminder:

- Ask customers to check spelling, names, dates, photos, text, size, color, font, or design choices before submitting.
- Clarify measurement rules, included items, frame/base/stand/hardware status, or power details only when provided.
- Mention slight differences in color, wood grain, printed placement, lighting effect, or display appearance only when appropriate to the material and production method.

Use plain text. Do not include HTML, external links, promotional language, review language, seller contact details, price, shipping promises, or time-sensitive statements.

## Backend Search Terms / ST

Write backend search terms as a single line unless the user asks for grouped terms.

Rules:

- Aim safely under Amazon US backend search term limits; keep under 250 bytes.
- Use lowercase where practical.
- Separate terms with spaces; avoid commas and punctuation unless needed for a normal term.
- Target relevant synonyms, use cases, recipient types, room types, occasions, material cues, and personalization phrases.
- Do not repeat words excessively or dump every possible traffic term.
- Do not include competitor brands, trademarks, ASINs, UPCs, temporary statements, promotional words, claims like best or cheapest, profanity, offensive terms, or irrelevant traffic terms.
- Use singular or plural, not both, unless each form has distinct search value.

## Image Plan Feedback

When useful, suggest a seven-image listing plan adapted to the product:

1. Main image: product only on pure white background, clear edges, no text overlay, logo, badge, border, or excluded props.
2. Lifestyle image: show the product in a relevant room, gift, wall, desk, sofa, garden, garage, nursery, or event context.
3. Customization guide: show what the buyer can enter and remind them to double-check spelling, photos, dates, or text.
4. Size or scale image: show dimensions or size options in a clear context.
5. Material or detail image: show texture, print, cut edge, engraving, lighting, fabric, wood grain, acrylic clarity, or other verified details.
6. Gift occasion image: show relevant gifting context without infringement-risk wording.
7. Use, install, care, package, or included-parts image: only show verified components and instructions.

## Extra Amazon US Rules

For products shipped from mainland China:

- Do not promise local US production, same-day shipping, instant delivery, or unrealistic delivery timing.
- Do not imply the product is handmade, made in USA, locally made, officially licensed, eco-friendly, non-toxic, child-safe, waterproof, rustproof, flame-resistant, hypoallergenic, UL listed, FDA approved, or lifetime guaranteed unless the user provides evidence.
- Avoid absolute words such as never, forever, 100%, no risk, perfect, and guaranteed unless substantiated and allowed.

For personalized gifts:

- Use gift occasions only when relevant to the product and audience.
- Keep emotional wording sincere and specific; avoid exaggerated grief, medical, religious, political, or sensitive claims unless the user explicitly provides suitable context and the wording is compliant.
- For memorial, pet loss, wedding, baby, or family products, keep the tone respectful and avoid copyrighted poems, prayers, songs, or quotes.

## Final Quality Check

Before answering, verify:

- The listing is tailored to the exact product type, material, size, customization, use scene, and gift recipient.
- The title starts with the core keyword and does not include detailed specs that belong in bullets.
- Gift value appears in bullet 1 or bullet 2 when the product is giftable.
- The five bullets cover customization, material, size, scene, and ordering clarity.
- The description is natural, specific, and compliant.
- ST is concise, relevant, under 250 bytes, and free of trademarks or irrelevant traffic terms.
- Every factual claim is supported by user input or visible image evidence.
- No risky brand, celebrity, team, school, movie, song, character, quote, slogan, platform, or copyrighted phrase appears anywhere.
- No URLs, contact details, price, coupon, shipping promise, review request, rating, testimonial, unsupported warranty, or time-sensitive wording appears.
- Customer-facing copy uses plain text with no HTML, emojis, decorative symbols, or all-caps phrasing.
- Chinese reference version is included unless the user asked for English-only output.
