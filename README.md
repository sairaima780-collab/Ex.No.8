# Experiment 08: Reproducing Images Using Prompt Engineering for Image Generation

## Student Details

| Field | Details |
|---|---|
| Date | 30-11-2026 |
| Registration Number | 212225040359 |
| Experiment | 08 |
| Title | Reproducing an Image Using Prompts for Image Generation |

## Aim

To study how text-to-image generation tools can reproduce the important visual characteristics of a reference image by developing, refining and iterating prompts. The experiment focuses on identifying subjects, colors, textures, lighting, background, composition, perspective and artistic style, then translating those observations into precise natural-language instructions.

## Problem Statement

A short prompt often captures only the general subject of an image. It may miss the arrangement of objects, relative sizes, lighting direction, background details, color relationships and visual style that make the original image distinctive. The task is to improve the prompt in stages and examine how each added detail can guide an image-generation model toward a closer visual match.

Exact pixel-level reproduction is not expected from text alone. The objective is to reproduce the key visual attributes while recognizing that generative models may interpret the same instruction differently across runs.

## Tools and Resources

- A text-to-image generation tool such as ChatGPT image generation, DALL·E, Stable Diffusion or Midjourney.
- A reference image for each selected test case.
- A text editor or notebook for recording prompts and observations.
- An image viewer for comparing the reference and generated results.
- Optional image-editing or image-to-image functionality, if supported by the selected tool.

Use the same image-generation tool and comparable settings for each prompt stage wherever possible. Record the tool name, model/version if visible, aspect ratio and other settings used.

## Selected Reference Scenarios

The repository initially contains the experiment instructions but does not include the two reference-image files. To make the procedure reproducible, this report defines two complete reference scenarios that can be used as the selected images. If the instructor has supplied specific images, use those images instead and update the visual analysis to match them.

### Reference Image 1: Sunset Mountain Landscape

**Reference description for analysis:** A wide landscape composition showing layered purple mountains in the distance, a calm river or lake in the foreground reflecting a warm sunset sky, a few dark trees near the water and soft clouds. The scene has a peaceful mood and a painterly, softly blended appearance.

| Attribute | Visual specification |
|---|---|
| Main subject | Mountain range, river or lake and trees |
| Composition | Wide landscape; mountains in the upper-middle area; water in the foreground |
| Dominant colors | Purple and blue mountains, warm orange-pink sky, muted green or dark tree silhouettes |
| Lighting | Low-angle sunset light; warm glow near the horizon |
| Texture | Soft cloud edges, smooth water reflections, gently blended mountain forms |
| Background | Layered mountain silhouettes and open sky |
| Mood | Calm, peaceful and atmospheric |
| Style | Soft digital painting or watercolor-inspired illustration |

### Reference Image 2: Minimal Product Still Life

**Reference description for analysis:** A single modern ceramic coffee mug placed slightly to the right on a light wooden table. A small closed notebook and a pencil sit to the left. Soft daylight enters from a window on the left, creating gentle shadows. The background is uncluttered and neutral, with a warm, realistic product-photography appearance.

| Attribute | Visual specification |
|---|---|
| Main subject | One ceramic coffee mug |
| Supporting objects | Closed notebook and pencil |
| Composition | Horizontal tabletop scene; mug slightly right of center; notebook and pencil to the left |
| Dominant colors | Cream, warm beige, light wood and muted brown |
| Lighting | Soft natural daylight from the left |
| Texture | Matte ceramic, visible wood grain, paper and graphite |
| Background | Simple neutral indoor background with shallow depth of field |
| Mood | Quiet, warm and minimal |
| Style | Realistic product or lifestyle photography |

## Objectives

1. Identify the important visual elements in a reference image.
2. Convert visual observations into a clear basic prompt.
3. Improve the prompt by adding specific details and spatial relationships.
4. Include style, lighting, texture and composition instructions.
5. Generate images at successive prompt stages using a text-to-image tool.
6. Compare generated images with the reference using consistent criteria.
7. Refine the prompt based on visible differences and document the iteration.

## Prompt Engineering Concepts Used

1. **Basic prompting:** A short description of the main subject and setting.
2. **Detailed prompting:** Adds colors, object properties, background and atmosphere.
3. **Composition-aware prompting:** Specifies placement, scale, camera/viewpoint and spatial relationships.
4. **Style prompting:** Describes the intended medium or visual treatment, such as watercolor or realistic photography.
5. **Constraint-based prompting:** States what must be present and what should be avoided.
6. **Iterative prompting:** Uses the differences observed in one generation to improve the next prompt.

## Prompt Set A – Sunset Mountain Landscape

### A1. Basic Prompt

> Create a peaceful landscape with purple mountains, a river and a sunset sky.

**Purpose:** Establishes the primary subject but leaves the composition, lighting, colors and artistic treatment open to interpretation.

### A2. Refined Prompt

> Create a wide landscape showing several layers of purple mountains in the distance and a calm river in the foreground. The sky should have warm orange and pink sunset colors, with soft clouds and a few trees near the riverbank. Keep the overall scene peaceful and natural.

**Purpose:** Adds color, foreground/background elements and mood.

### A3. Style and Composition Prompt

> Create a wide, watercolor-inspired landscape illustration at sunset. Place layered violet and muted-blue mountains across the upper-middle part of the composition. A calm river should occupy the foreground and reflect the warm orange-pink sky. Add a small number of dark tree silhouettes along the riverbank. Use soft blended edges, gentle atmospheric depth and balanced natural colors. Keep the horizon clear and the scene uncluttered.

**Purpose:** Controls the visual medium, spatial arrangement and treatment of the scene.

### A4. Fine-Tuned Prompt

> Generate a wide 16:9 watercolor-style landscape of a quiet mountain valley at sunset. Show three visible layers of distant mountains, with the farthest range lighter and less detailed to create atmospheric depth. Use violet and muted blue for the mountains. Place a still river in the foreground, reflecting the orange, peach and pink tones of the sky. Add only a few dark tree silhouettes near the water's edge, mainly toward the sides, so they do not block the view. Include soft, lightly blended clouds and subtle color transitions. Keep the lighting warm near the horizon and the overall mood calm. Avoid buildings, roads, people, text, oversaturated colors and unnecessary objects.

**Purpose:** Adds aspect ratio, depth, object placement and negative constraints to reduce unwanted elements.

## Prompt Set B – Minimal Product Still Life

### B1. Basic Prompt

> Create a simple product photograph of a ceramic coffee mug on a wooden table.

**Purpose:** Establishes the central object and setting.

### B2. Refined Prompt

> Create a warm, minimal photograph of a cream-colored ceramic mug on a light wooden table. Place a closed notebook and a pencil beside it. Use soft daylight and a simple neutral background.

**Purpose:** Adds supporting objects, colors and lighting.

### B3. Style and Composition Prompt

> Create a realistic lifestyle product photograph in a horizontal composition. Place one matte cream ceramic coffee mug slightly to the right of the center on a light oak table. Put a closed neutral-colored notebook and a simple pencil to its left. Soft natural window light should enter from the left and create gentle shadows on the table. Keep the background uncluttered and slightly out of focus, with warm beige and muted brown tones.

**Purpose:** Specifies object count, position, material, camera composition and light direction.

### B4. Fine-Tuned Prompt

> Create a realistic 16:9 lifestyle product photograph of a single matte cream ceramic coffee mug, positioned slightly right of center on a light oak tabletop. The mug should have a simple curved handle and no logo or printed text. Place one closed beige notebook and one wooden pencil on the left side, with enough space between the objects so their shapes remain distinct. Soft morning daylight should enter from a window on the left, producing gentle shadows that fall toward the right. Show subtle wood grain and the matte ceramic surface. Use a neutral, softly blurred indoor background and a warm, restrained color palette. Keep the camera at tabletop height with a natural perspective. Do not add extra cups, people, hands, food, labels, watermarks or decorative clutter.

**Purpose:** Adds precise object count, material, position, light direction, viewpoint and exclusions.

## Prompt Progression Workflow

```mermaid
flowchart TD
    A[Select reference image] --> B[Observe visual attributes]
    B --> C[Write basic prompt]
    C --> D[Generate first image]
    D --> E[Compare with reference]
    E --> F[Identify missing or incorrect details]
    F --> G[Refine prompt with detail and constraints]
    G --> H[Generate next image]
    H --> I{Closer visual match?}
    I -- No --> F
    I -- Yes --> J[Save final image and document findings]
```

## Procedure

1. Select two reference images. Use the two reference scenarios documented above if no instructor-provided images are available.
2. Examine each image carefully and record its subject, colors, textures, lighting, background, composition, perspective and style.
3. Write a basic prompt that describes only the main subject and setting.
4. Enter the basic prompt into the selected text-to-image tool and save the generated image.
5. Add visual details to create a refined prompt. Generate and save the second output.
6. Add style and composition instructions. Generate and save the third output.
7. Add precise constraints and exclusions to create the fine-tuned prompt. Generate and save the fourth output.
8. Compare each output with the reference image using the same evaluation criteria.
9. Identify the most important mismatches, such as incorrect object placement, missing details, inaccurate colors or unsuitable lighting.
10. Refine the prompt based on those mismatches. If another iteration is performed, preserve the previous prompt and output for comparison.
11. Save the original reference, generated images, final prompt and comparison notes together.
12. Record the actual tool, model/version and settings used.

## Fair Comparison Method

For a meaningful comparison:

- Use the same generation tool and model for all prompt stages within a test case.
- Keep the aspect ratio consistent across stages.
- Avoid changing several unrelated settings while testing prompt changes.
- Save each prompt exactly as entered.
- If the tool supports seeds, keep the seed fixed for a controlled comparison where appropriate. If it does not, mention that generations may vary.
- Do not select only the best image without recording which prompt produced it.
- Evaluate both reference scenarios using the same criteria.

## Evaluation Criteria

Score each criterion from 1 to 5.

| Score | Meaning |
|---:|---|
| 1 | Very poor match |
| 2 | Weak match |
| 3 | Moderate match |
| 4 | Good match |
| 5 | Very close match |

| Criterion | What to examine |
|---|---|
| Subject accuracy | Are the main objects or subjects correctly represented? |
| Color similarity | Are the dominant colors and their relationships close to the reference? |
| Composition | Are the objects and major visual regions arranged similarly? |
| Lighting | Does the direction, softness and mood of the lighting match? |
| Texture and detail | Are important surface qualities and small details represented? |
| Background similarity | Does the setting contain the appropriate background elements? |
| Style consistency | Does the generated image use the intended artistic or photographic style? |
| Constraint adherence | Does it avoid unwanted objects, text or visual clutter? |

**Total score:** Add the eight criterion scores. The maximum is 40.

**Percentage score:**

[
\text{Similarity Score (\%)} = \frac{\text{Total Score}}{40} \times 100
]

This is a structured human assessment, not an objective pixel-similarity measurement.

## Comparison of Prompt Stages

| Parameter | Basic | Refined | Style and composition | Fine-tuned |
|---|---|---|---|---|
| Prompt length | Short | Medium | Detailed | Most detailed |
| Subject description | General | More specific | Specific | Specific |
| Color guidance | Minimal | Included | Defined palette | More controlled palette |
| Object placement | Not specified | Partly specified | Clearly specified | Precisely specified |
| Lighting | Unspecified | General | Direction and quality | Direction, softness and effect |
| Style guidance | None | Limited | Explicit | Explicit and consistent |
| Constraints | None | Few | Some | Clear inclusions and exclusions |
| Expected control | Low | Moderate | High | Highest of the four stages |



### Prompt Iteration Log

| Iteration | Difference noticed in generated image | Prompt change made | Reason for change |
|---|---|---|---|
| 1 | Initial output establishes the broad subject; inspect for missing or misplaced elements | Add details about colors, objects and setting | Improve descriptive coverage |
| 2 | Inspect whether the added details appear in the intended positions | Specify layout, relative placement and lighting | Improve composition control |
| 3 | Inspect style, depth, textures and unwanted elements | Add style guidance and explicit exclusions | Improve visual consistency |
| 4 | Compare the final output against the reference and note remaining differences | Make only targeted corrections if another iteration is needed | Avoid unnecessary prompt changes |


## Algorithm

1. Start the experiment.
2. Select two reference images.
3. For each image, identify the subject, color palette, composition, lighting, texture, background and style.
4. Prepare a basic prompt.
5. Generate an image and save the output.
6. Refine the prompt with additional visual details and generate another image.
7. Add style, composition and spatial instructions and generate another image.
8. Add constraints and exclusions and generate the final-stage image.
9. Compare each generated image with the reference using the eight evaluation criteria.
10. Record observations and calculate the total score for each prompt stage.
11. Identify which prompt stage produced the closest match.
12. Save all images, prompts and comparison notes.
13. Stop.

## Example 1:
# IMAGE REPRODUCTION

# REFERENCE IMAGE

<img width="1024" height="1024" alt="499164807-6f412475-1738-4d30-9a7d-42b7c2c9e680" src="https://github.com/user-attachments/assets/74c478a6-6c61-471b-8250-6ce119de5c58" />

 Observations
- **Main Subject:** Mountain landscape  
- **Lighting:** Sunset glow  
- **Colors:** Orange, purple, and golden hues  
- **Mood:** Calm and peaceful  
- **Style:** Realistic digital art

Prompt Development

**Basic Prompt:**  
> "A mountain range during sunset."

**Refined Prompt:**  
> "A scenic mountain range at sunset with purple skies, orange glow, and calm water below."

**Final Prompt:**  
> "A detailed digital painting of a mountain range at sunset, golden sunlight reflecting on peaks, soft purple clouds, and a serene lake in the foreground."

---

### 🧾 Comparison Table

| Feature | Original Image | Generated Image | Remarks |
|----------|----------------|-----------------|----------|
| **Colors** | Warm orange & purple | Nearly identical | ✅ Matched well |
| **Lighting** | Natural sunlight | Slightly brighter | ⚙️ Can reduce brightness |
| **Texture** | Smooth & painted | Similar digital finish | ✅ Accurate |
| **Composition** | Balanced mountains | Almost identical | ✅ Well-aligned |


## Example 2: Image Reproduction
###  Reference Image 2
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/ca67ff42-ecc3-4cfb-bf9a-0c6e1937cf2a" />


### Observations

- **Main Subject:** A vibrant turquoise river flowing through a mountain valley.
- **Lighting:** Warm, golden hour sunlight hitting the distant snow-capped peaks.
- **Colors:** Dominant tones of turquoise blue, deep forest green, and stone grey.
- **Mood:** Majestic, powerful, and serene.
- **Style:** Realistic landscape photography.

###  Prompt Development

**Basic Prompt:**  
> "A neon city street at night."

**Refined Prompt:**  
> "A futuristic city street at night with glowing neon lights and wet pavement."

**Final Prompt:**  
> "A cyberpunk-style city street at night glowing with pink, blue, and purple neon lights, wet asphalt reflecting the light, futuristic buildings, and people walking under holographic signs."

---

###  Comparison Table

| Feature | Original Image | Generated Image | Remarks |
|----------|----------------|-----------------|----------|
| **Colors** | Strong neon tones | Perfectly matched | ✅ Excellent |
| **Lighting** | Bright reflections | Slightly diffused | ⚙️ Needs sharper glow |
| **Mood** | Futuristic vibe | Well captured | ✅ Good match |
| **Composition** | Centered street | Similar alignment | ✅ Accurate |

** Result:**  
The generated image captured the neon ambiance and structure effectively, closely resembling the original cyberpunk style.

---

## Expected Analysis

The basic prompt communicates the general subject but leaves many visual decisions to the model. The refined prompt reduces ambiguity by describing colors, objects and setting. Style and composition instructions provide additional control over the visual medium and arrangement. The fine-tuned prompt adds explicit spatial relationships, lighting direction, aspect ratio and exclusions.

The fine-tuned prompt is expected to provide more predictable control because it describes more of the reference image. However, a longer prompt does not automatically guarantee a better image. Some models may ignore details, interpret instructions differently or produce inconsistent results between generations. The actual best-performing stage must be determined from the generated images and recorded scores.

## Result

The experiment establishes a systematic method for reproducing the main visual characteristics of reference images through progressive prompt refinement. The prompt sets for a sunset mountain landscape and a minimal product still life demonstrate how basic descriptions can be developed into detailed prompts containing subject information, color, composition, lighting, style and constraints.

The actual generated images and numerical similarity scores must be attached to the experiment submission after execution. No model outputs or measured scores are claimed in this report because the image-generation runs and reference-image files were not included with the repository when this report was prepared.

## Conclusion

This experiment demonstrates that image-generation prompts become more precise when visual analysis is performed before writing the prompt. Describing the subject alone is often insufficient for reproducing a reference image. Details such as object placement, relative scale, lighting direction, color palette, texture, perspective and artistic style help communicate the intended result more clearly.

Progressive refinement also makes it easier to understand which instructions improve the generated image. Although prompt engineering can increase visual similarity, exact reproduction is not guaranteed because image-generation models are probabilistic and may interpret the same prompt differently. A reliable comparison therefore requires saving the prompts and outputs, using consistent settings and evaluating the results against the original reference.

## Limitations

1. Text prompts cannot always communicate every small visual detail in a reference image.
2. Different models may interpret the same prompt differently.
3. Repeated generations may vary even when the prompt and settings remain unchanged.
4. The model may add, remove or reposition objects that were not requested.
5. Human evaluation scores can vary between reviewers.
6. A high-level visual match does not necessarily mean pixel-level similarity.
7. Some tools may limit prompt length, aspect ratios or control over image generation.

## Future Enhancements

- Use image-to-image generation or reference-image conditioning where supported.
- Test the same prompts across multiple image-generation models.
- Compare fixed-seed and variable-seed generations.
- Use image similarity metrics alongside human evaluation.
- Test negative prompts and separate control instructions.
- Explore inpainting to correct only the mismatched parts of a generated image.

## Submission Checklist

- [ ] Attach the two original reference images.
- [ ] Generate and save the four prompt-stage outputs for each reference image.
- [ ] Record the tool and model/version used.
- [ ] Preserve the exact prompts used during generation.
- [ ] Complete both evaluation tables using actual observations.
- [ ] Add a short comparison of the original and final generated images.
- [ ] Include the final generated images in the submission or repository.

## References

1. OpenAI – Image generation documentation: https://platform.openai.com/docs/guides/image-generation
2. Stability AI – Stable Diffusion resources: https://stability.ai/
3. Midjourney – Documentation: https://docs.midjourney.com/
4. Microsoft – Prompt engineering overview: https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/prompt-engineering

---
**Experiment 08 – Prompt Engineering for Image Generation**
