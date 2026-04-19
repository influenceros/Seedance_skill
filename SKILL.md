# Seedance 2.0 Video Generation Skill

Use this skill when writing prompts for Seedance 2.0 AI video generation. This applies to text-to-video, image-to-video, and video-to-video generation.

## 6-Step Prompt Formula

Every Seedance 2.0 prompt should follow this structure:

**[Subject], [Action], in [Environment], camera [Camera Movement], style [Style], avoid [Constraints]**

| Step | Element | Requirement | Example |
|------|---------|-------------|---------|
| 1 | Subject | Specific visual features | "A young woman in a white dress" |
| 2 | Action | Specific verbs, quantify intensity | "Slowly turns around, breeze blowing skirt" |
| 3 | Environment | Include lighting and atmosphere | "in a seaside at dusk, golden glow" |
| 4 | Camera | ONE primary camera instruction | "camera slow push-in" |
| 5 | Style | Specific visual references | "style cinematic film tone, 35mm" |
| 6 | Constraints | Exclude common issues | "avoid jitter and bent limbs" |

**Optimal length:** 60-100 words. Keep prompts between 30-100 words for best results.

## 8 Camera Movement Types

Camera movement is the single most effective way to boost video quality.

| # | Type | Term | Effect | Best For |
|---|------|------|--------|----------|
| 1 | Push-in | Dolly In | Camera moves toward subject | Close-up emphasis, emotional focus |
| 2 | Pull-out | Dolly Out | Camera moves away, reveals wide | Environmental reveal, spatial context |
| 3 | Pan | Lateral Motion | Horizontal movement | Tracking subjects, scanning scenes |
| 4 | Tracking | Follow Shot | Camera follows subject | Action scenes, walking characters |
| 5 | Orbit | Arc Shot | Camera rotates around subject | Product showcases, character portraits |
| 6 | Aerial | Drone Shot | High altitude, bird's-eye | Landscapes, cities, grand scale |
| 7 | Handheld | Natural shake | Slight realistic shake | Documentary style, realism |
| 8 | Fixed | Locked-off | Camera completely still | Focusing on subject action only |

**Critical rule:** Use only ONE primary camera instruction per prompt to avoid confusion and jitter.

### Camera Speed Keywords

| Keyword | Speed Level | Notes |
|---------|------------|-------|
| imperceptible, barely | Extremely slow | Most stable |
| slow, gentle, gradual | Smooth motion | Recommended default |
| smooth, controlled | Natural rhythm | Good balance |
| dynamic, swift | High impact | Use cautiously |
| fast | Dangerous | Most likely to degrade quality |

**Separate camera from subject motion.** Describe character movement and camera movement independently — never mix them.

## Style Keywords

| Category | Keywords | Effect |
|----------|----------|--------|
| Cinematic | cinematic, film tone, 35mm | Classic movie aesthetic |
| Quality | 4K, high detail, sharp | High-definition detail |
| Film | film grain, analog, vintage | Retro texture |
| Tone | warm tone, cool palette, desaturated | Color bias |
| Atmosphere | moody, dreamy, ethereal | Emotional mood |
| Realism | realistic, natural, documentary | Realistic style |

## Lighting Keywords (Highest Impact)

Lighting descriptions have the biggest impact on video quality among all prompt elements.

| Keyword | Effect | Example |
|---------|--------|---------|
| golden hour | Warm golden tones | "soft golden hour lighting" |
| rim light | Highlights subject edges | "dramatic rim light against dark bg" |
| natural light | Natural illumination | "soft natural window light" |
| neon | Neon glow | "neon-lit rainy street" |
| backlit | Light from behind | "backlit silhouette at sunset" |
| overcast | Soft, diffused light | "even overcast diffused light" |

**Color temperature tip:** Adding "color temperature: warm" or "color temperature: cool" gives Seedance 2.0 strong visual direction.

## Negative Prompts (What to Avoid)

Always include relevant negative prompts:

| Negative Prompt | What It Excludes | When to Use |
|-----------------|------------------|-------------|
| avoid jitter | Screen shaking | All videos |
| avoid bent limbs | Distorted limbs | Character videos |
| avoid temporal flicker | Temporal flickering | Long-duration videos |
| avoid identity drift | Subject feature changes | Character consistency |
| avoid chaotic composition | Messy composition | Complex scenes |

## Keywords That Lower Quality

Never use these alone:

| Keyword | Why It's Bad | Use Instead |
|---------|-------------|-------------|
| fast (unqualified) | Causes total chaos | Make only one element fast |
| cinematic (alone) | Too vague | "cinematic film tone, 35mm, warm" |
| epic | Model confusion | Describe specific visual effects |
| amazing/beautiful | No practical guidance | Use specific lighting/composition |
| lots of movement | Causes jitter | Describe one specific motion |

## Mode-Specific Templates

### Text-to-Video
Full 6-step formula. Subject description must be detailed since there's no reference image.

### Image-to-Video
"Animate provided image, preserve composition and colors, add [specific motion], camera [movement], keep consistent lighting, [duration]."

- Omit subject description (image provides it)
- Focus on dynamic changes
- Emphasize "preserve" for composition
- Align camera movement with image composition

### Video-to-Video
- Emphasize style transformation
- Preserve core motion and timing
- Adjust color palette
- Maintain identity consistency

## Input Specifications

| Type | Formats | Limits | Notes |
|------|---------|--------|-------|
| Image | JPEG, PNG, WebP, BMP, TIFF, GIF | Max 9 files, 30MB each | Composition/style reference |
| Video | MP4, MOV | Max 3 files, 2-15 sec, 50MB each | Motion/rhythm reference |
| Audio | MP3, WAV | Max 3 files, 15 sec, 15MB each | Sound effects/rhythm |
| Text | Natural language | 30-100 words optimal | The prompt itself |
| Total files | All types combined | Max 12 files | Prioritize highest-impact materials |
| Output duration | 4-15 seconds | Adjustable | Select per need |
| Resolution | Up to 2K (720p on web app) | - | - |

**Restriction:** Real-face photos are blocked. Identifiable faces are not supported.

## Iteration Methodology

### One Variable at a Time Rule
Change only one element per iteration to pinpoint what affects results.

### Four-Step Loop
1. Generate 2-3 baseline options using standard prompt
2. Adjust a single variable (camera, motion intensity, or style)
3. Score based on continuity, instruction adherence, usability
4. Select highest-scoring version

### Three-Tier Template Management
- **Starter:** Short, precise direction validation
- **Production:** Strict camera/consistency constraints
- **Fallback:** Highly simplified, back-to-basics approach

## Example Prompts

### Good Prompt
"A skateboarder lands a clean trick in an empty dawn parking lot, camera low tracking shot then subtle rise, modern cinematic contrast, 6 seconds, 16:9, avoid jitter and bent limbs."

### Bad Prompt
"cool skateboard video, cinematic, fast, amazing tricks, lots of movement, epic style"

### Product Showcase
"A luxury watch rotating slowly on a dark marble surface, camera smooth orbit shot, dramatic rim lighting with warm gold reflections, style cinematic 4K high detail, 8 seconds, avoid jitter and temporal flicker."

### Character Scene
"A detective in a trench coat walks through a rain-soaked alley at night, camera slow tracking shot following from behind, neon signs reflect in puddles, style noir film tone desaturated cool palette, 10 seconds, avoid bent limbs and identity drift."

### Landscape
"Vast mountain valley at sunrise, mist rolling through pine forests, camera slow aerial drone push-in toward the peak, golden hour lighting with soft volumetric rays, style cinematic film grain 35mm, 12 seconds, avoid jitter."

### E-commerce
"A model's hand picks up a skincare bottle from a minimalist white shelf, camera slow dolly-in to close-up on the product label, soft natural window light, style clean modern commercial high detail, 6 seconds, avoid chaotic composition."

## Pre-Publishing Checklist

Before submitting any Seedance 2.0 prompt:

1. Read the prompt from a non-author perspective — is it clear?
2. Remove redundant adjectives
3. Confirm only ONE primary camera instruction
4. Ensure constraints are achievable
5. Check for conflicts between style and motion descriptions
6. Verify prompt is 30-100 words
7. Include at least one lighting keyword
8. Include relevant "avoid" constraints

## Sources
- [Seedance 2.0 Official Documentation](https://seedance2.app/docs)
- [Seedance 2.0 Prompt Guide - Apiyi.com](https://help.apiyi.com/en/seedance-2-0-prompt-guide-video-generation-camera-style-tips-en.html)
- [Seedance 2.0 Prompt Guide - Imagine.art](https://www.imagine.art/blogs/seedance-2-0-prompt-guide)
- [Seedance 2.0 Prompt Guide - Seedance.tv](https://www.seedance.tv/blog/seedance-2-0-prompt-guide)
