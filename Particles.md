# Particles

**Tools ▸ Open in Particle Editor** opens a VFX bin (`VfxSystemDefinitionData`) in its own editor window. Map VFX live inside the map's materials bin; ReyEngine finds them there too, including systems no other tool loads.

## The editor

- The left tree lists systems and their emitters; the cards and inspector edit the selected one.
- Field names come from the hash database, so you see `birthTranslation` instead of hex ids. A coverage badge marks fields the built-in preview does not simulate — the value still saves correctly, the preview just cannot show it.
- Curve keys, nested definition structs, optional and integer fields are all editable in place.
- The preview plays the system live and re-extracts after every edit, so changes show immediately. Playback covers sprites, meshes, trails, beams (bound to a target dummy), child systems, force fields, soft particles, distortion, palette recolour and the run / stop / linger lifecycle.

## Champion VFX

For champion skins, the model preview window plays the skin's effects at the model, grouped by animation events and full spell composites, with the practice-tool target dummy available for targeted spells.

## Saving

Edits stay in the editor until **Save To Override** writes them into the project. The original bin in the game stays untouched, as always.
