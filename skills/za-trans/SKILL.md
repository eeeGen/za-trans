---
name: za-trans
description: Adapt on-image ecommerce copy from other markets, including US English, for South African English (en-ZA). Use when the user supplies existing product image files or folders and wants South African advertising copy rendered into the original layouts using built-in ImageGen.
---

# South African product image localisation

Adapt advertising copy from existing product images for South African shoppers. Review content from any source market, including Mexican Spanish, US English, Chinese, and Russian. Write the final English copy before using built-in `image_gen` to render it in the existing layout.

**Language.** Use Simplified Chinese (`zh-CN`) for all user-facing chat, including progress updates, questions, error explanations, and the final report. Write all replacement text for the images in South African English (`en-ZA`). Quote source text verbatim when the user needs to identify it.

## Plan the batch

Use the requested destination. By default, create a `za-en` subfolder inside the input folder or beside the source files if they share a parent. For inputs across several directories, create it in the working directory. If the default folder exists, use the next available numbered name.

Enumerate and deduplicate paths without loading image contents. Process directories in filename order and scan their immediate files unless the user asks for recursion. Exclude the current output directory and known output directories from earlier runs.

## Write the copy for the current image

Open only the current source with `view_image`. Identify each headline, selling point, call to action, specification, instruction, warning, and line of fine print. Note its position, exact wording, and available space. Read the [South African ad copy guide](references/za-ad-copy.md) and settle the exact replacement strings before generation.

- **Advertising copy.** Rewrite headlines, selling points, and calls to action in clear, specific language that suits South African shoppers. Assess all-English assets too. Adapt US English where it helps and keep wording that already works.
- **Product and offer details.** Preserve facts, conditions, and claim strength. Translate specifications, instructions, and warnings faithfully where needed. Keep brand names, model numbers, SKUs, quantities, and other product data as given unless the user explicitly authorises the corresponding change. Keep unbranded source images unbranded so the user can add labels later.
- **Market-specific terms.** Use the user-confirmed South African terms for foreign-currency prices, local promotions, delivery, sales channels, or warranties. If the required terms are missing, mark the whole image `待确认`, record the exact source text and the missing information, and continue with the next image. Currency changes or conversions, removal of conditions, and carrying over market-specific promises require an explicit user decision.

Mark the image `待复核` if essential copy is unreadable, ambiguous, or cannot fit faithfully. Mark it `无需修改` if all text is already suitable or there is no copy to edit. Move on without generating a candidate for these cases.

## Render and verify the current image

Finish the current image before opening the next one. Each built-in `image_gen` call must target exactly one source and request one result. Pass only the current source path in `referenced_image_paths`. If the tool relies on chat images, make the current source the latest image and include exactly one. Exclude other sources, past references, and collages from the call.

For each edit, give ImageGen the **position, exact source text, and exact replacement text**. Restrict changes to the listed text. Preserve the canvas, crop, composition, product, packaging, background, people, lighting, shadows, logos, and visual quality. Keep the original text positions, colours, typography, sizes, and hierarchy. Request preservation of any transparency.

Compare the candidate with the current source before saving it. Accept the result when both checks pass.

- Every replacement string is exact, complete, and legible. Retained text, branding, and product data match the source or the user's approved changes.
- Text fits the existing layout. Non-text regions match on visual inspection. Pixel dimensions match exactly, and the original transparent regions are preserved.

If you can identify an actionable correction, tighten the prompt and retry once using the same original. Mark unresolved visual or text problems `待复核` and record the reason. Mark an isolated tool or save error `失败` and continue with the remaining images. If the built-in tool remains unavailable, stop generating and list the unprocessed images.

## Save and report

Copy each accepted generated file to the output directory. Keep the source stem, add a numeric suffix for collisions, and use an extension that matches the file's actual encoding. Report any format change. Replace a source file only when the user explicitly asks to overwrite it and the accepted result matches its file format.

In the same chat, list each source filename, its status, and the saved path or specific reason. For each image marked `待确认`, list the South African price, terms, or copy needed so the user can answer in one round.
