# cat-environment-clarity

A scalar function that measures the environmental clarity of a cat image — the degree to which everything surrounding the cat quietly steps aside and lets the cat command the viewer's full attention.

## Overview

Not every image of a cat is a portrait of a cat. In many photographs, the cat is one element among many — lost in a cluttered kitchen, sharing the frame with other animals, or fighting for visual prominence against a chaotic background. The `cat-environment-clarity` function quantifies the difference between an image where a cat *appears* and an image where a cat *commands*.

This function does not evaluate the cat itself. It evaluates everything else: the background, the objects, the other subjects, the lighting, the colors, and the overall compositional atmosphere. It asks a single question — does the world around this cat serve the cat, or compete with it?

## Input

The function accepts a single required input:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | `image` | Yes | A photograph, illustration, or any visual frame containing a cat. |

The image is evaluated holistically. The cat serves as the anchor point, and the function examines everything surrounding it — background surfaces, foreground clutter, secondary objects, other living beings, color palettes, lighting conditions, and depth of field.

## Output

A scalar value between **0** and **1**:

- **Near 1.0** — The environment is clean, calm, and subordinate. A plain wall, a soft blanket, a gently blurred backdrop. The viewer's eye has nowhere to wander but toward the cat. No competing subjects. The atmosphere itself defers to the cat's presence.
- **Near 0.5** — The environment is mixed. Some elements support the cat's prominence, but others introduce moderate visual complexity, mild competing elements, or an atmosphere that only partially serves the subject.
- **Near 0.0** — The environment is noisy, cluttered, and competitive. Busy backgrounds filled with objects, text, bright colors, or visual clutter. Other animals, people, or prominent objects divide attention. The cat must fight its surroundings for the viewer's gaze.

## What It Evaluates

The function scores each image across three qualities:

### 1. Background Simplicity

How quiet, clean, and visually uneventful is the space behind and around the cat? The best backgrounds are forgettable — plain walls, uniform blankets, blurred expanses — giving the viewer's eye nowhere interesting to rest except on the cat. Busy bookshelves, patterned surfaces, cluttered counters, bold colors, and text are the enemies of simplicity. The guiding test: if the cat were removed, would what remains be boring? If yes, the background is doing its job.

**Scores high when:** The background is uniform, muted, and free of distinct objects, busy patterns, or visual clutter.

**Scores low when:** The space around the cat is filled with competing details that fracture the viewer's attention.

### 2. Subject Singularity

Is the cat the sole commanding presence in the frame, or must it share the stage? An image may have a perfectly simple background and still fail this evaluation if a second cat sits beside the first, a human hand reaches into the frame, a dog lounges in the corner, or a prominent object — a brightly colored toy, a glowing screen, bold furniture — asserts enough visual weight to become a secondary subject.

**Scores high when:** The cat rules the frame alone and every other element registers as minor and peripheral.

**Scores low when:** Other animals, people, or visually prominent objects divide the viewer's attention and compete with the cat for focus.

### 3. Atmospheric Deference

Does the image, as a unified visual experience, feel quietly organized around the cat? This goes beyond counting objects or cataloging clutter. It evaluates the holistic relationship between the cat and its surroundings — whether lighting falls gently on the cat while the background recedes, whether the color palette complements rather than clashes, whether depth of field guides the eye inward, and whether the overall composition feels like it belongs to the cat.

**Scores high when:** The scene feels as though the room exists because a cat is sitting in it. Lighting, color, and depth all serve the subject.

**Scores low when:** The atmosphere is indifferent or hostile — flat lighting gives everything equal prominence, surrounding colors overpower the cat, and the composition feels accidental, as though the cat wandered into a scene never meant for it.

## Use Cases

- **Photography Curation** — Select portfolio-worthy cat photographs where the subject is presented with authority and the background doesn't steal the show.
- **Content Platform Ranking** — Rank cat images by visual quality, filtering out photos where even the most photogenic cat is undermined by a cluttered environment.
- **Social Media Feed Quality** — Score and surface cat images that are visually clean and immediately commanding for feeds, galleries, and featured content.
- **Dataset Filtering** — Isolate images where the cat is the unambiguous subject for machine learning training data, separating clear portraits from noisy scenes where the cat is merely one element among many.
- **Aesthetic Scoring Pipelines** — Combine with other scoring functions (e.g., cat pose quality, image sharpness) to build comprehensive image quality assessments.

## Scoring Philosophy

The function is built on a simple principle: the finest cat photographs share a common trait — everything in them that is not the cat has chosen silence. The background is still. No rival subject demands a share of the viewer's gaze. The atmosphere bows inward, toward the cat, as if the image itself understands who it belongs to. Environmental clarity is a measure of visual generosity — how much of itself an image is willing to give to its subject.