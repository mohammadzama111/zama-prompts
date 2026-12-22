# Index — prompts and specs archive

Every item received, newest first within each work. Times are IST.

| Date received | Work | Source | Item | What it asks for |
| --- | --- | --- | --- | --- |
| 2026-12-22 17:33 | street-empire | Signal (31 images, batches 1-4) | `prompts/street-empire/reference-images/` (31 files, 01-31 in arrival order) | Screenshots of a chat explaining mobile optimisation for the game: LOD levels on trees, cars and buildings, baked versus real-time lighting, object pooling, vehicle optimisation, texture compression and quality presets. |
| 2026-12-22 17:31 | street-empire | Signal (message 1797940908983) | `prompts/street-empire/2026-12-22-street-empire-step2-optimization-prompt.txt` | One advanced low-end mobile optimisation prompt: automatic LOD, frustum and occlusion culling, world chunk streaming, background loading, texture compression, baked lighting, object pooling, GPU instancing, dynamic resolution, adaptive quality, distance-based NPC and traffic simulation, simplified physics, collision and shadow scaling, tuned for his Infinix Smart 9 HD. |
| 2026-12-22 17:21 | street-empire | Signal | `prompts/street-empire/2026-12-22-street-empire-17-master-prompts-order-wise.txt` | Seventeen master prompts in build order (developer intelligence, crash diagnosis and optimisation, bug audit and QA, branding, intro and loading, main menu, character animation, touch controls, vehicle physics, camera, garage, city, NPC and traffic, graphics and weather, and the rest), to be run one at a time with each phase tested on a real device before moving on. |
| 2026-12-22 17:09 | street-empire | Signal | `prompts/street-empire/2026-12-22-street-empire-complete-game-upgrade-blueprint.txt` | Twenty-four-section complete upgrade blueprint for Street Empire: Indian Bikes Driving 3D-style accessible open world for low-end to high-end Android, covering vision, existing systems baseline, main menu, character, touch controls, vehicle collection, showroom and garage, aircraft, NPC AI, city and open world, camera, sound, weather, missions, in-game phone, graphics, low-end performance, visual identity and a phased roadmap with mandatory implementation rules. |

## How new items are added

When a new prompt, blueprint, spec or reference image arrives for any work:
1. Save it unmodified under `prompts/<work>/` as `YYYY-MM-DD-<short-description>.<ext>`.
2. Add its original filename and SHA-256 to `MANIFEST.tsv`.
3. Add one row above with the date received, the work, the source channel, the path and a one-line description.
4. Push, and refresh the Hugging Face backup.
