# Assets

Everything the game ships, where it came from and its licence. Nothing comes from the reference games. `npm run verify` checks that every shipped file is covered here.

| File | What | Source | Licence |
|---|---|---|---|
| `public/data/ground.bin` | ground heights near the farm | airborne laser scan, Latvian Geospatial Information Agency (LGIA) open data; ground points gridded at 0.5 m, our sledding hill added | CC0 |
| `public/data/far.bin` | ground heights further out | same LGIA laser scan | CC0 |
| `public/data/packed.bin` | where snow is packed | own work, made by the scripts in tools/; roads follow OpenStreetMap | ODbL (© OpenStreetMap contributors) |
| `public/data/ice.bin` | where there is ice | own work, made by the scripts in tools/; pond follows OpenStreetMap | ODbL (© OpenStreetMap contributors) |
| `public/data/farm.bin` | buildings, vehicles, yard objects | own work, made by the scripts in tools/; footprints from the State Land Service of Latvia cadastre, heights and roof shapes from the LGIA scan; facades invented | CC BY 4.0 (cadastre outlines), CC0 (scan), own work (models) |
| `public/data/trees.bin` | tree models and positions | own work, made by the scripts in tools/; positions and heights from the LGIA scan | CC0 (positions), own work (models) |
| `public/data/dyn.bin` | hands, sled, legs, dog, people, snowball | own work, made by the scripts in tools/, sculpted from signed distance shapes | own work |
| `public/mat/twigs.ktx2` | twigs and spruce boughs | own work, made by the scripts in tools/ | own work |
| `public/tex/snow_*.webp` | snow surface detail | own work, made by the scripts in tools/ | own work |
| `public/tex/cover.webp` | ploughed, trodden and icy areas | own work, made by the scripts in tools/; roads follow OpenStreetMap | ODbL (© OpenStreetMap contributors) |
| `public/tex/vis_*.webp` | baked lamp shadows | own work, made by the scripts in tools/, baked in Blender | own work |
| `public/tex/rest.webp` | baked bounced light | own work, made by the scripts in tools/, baked in Blender | own work |
| `public/snd/bark*.mp3` | dog barks | cut from "Barking of a dog" and "Barking of a dog 2" by Amada44, Wikimedia Commons; filtered and shortened | CC BY-SA 3.0 |
| `public/icon-*.png` | home screen icon | a picture from the game itself | own work |
| `public/manifest.webmanifest` | name and icon for the home screen | written for this game | own work |
| `public/snd/mum*.mp3` | mum calling | our own Latvian lines, spoken by the Kokoro-82M speech model (voice if_sara), filtered | Apache-2.0 (model), own work (text) |
| `public/snd/nb*.mp3` | neighbour shouting | our own Latvian lines, spoken by the Kokoro-82M speech model (voice im_nicola), filtered | Apache-2.0 (model), own work (text) |
| `public/basis/basis_transcoder.*` | texture decoder | Basis Universal by Binomial, as shipped with three.js | Apache-2.0 |
| `public/mat/m0_*.ktx2` | worn plaster wall surface | Poly Haven, https://polyhaven.com/a/worn_plaster_wall, by Dimitrios Savva; resized, tone evened out, compressed | CC0 |
| `public/mat/m1_*.ktx2` | wood planks grey surface | Poly Haven, https://polyhaven.com/a/wood_planks_grey, by Rob Tuytel; resized, tone evened out, compressed | CC0 |
| `public/mat/m2_*.ktx2` | weathered planks surface | Poly Haven, https://polyhaven.com/a/weathered_planks, by Dario Barresi, Dimitrios Savva; resized, tone evened out, compressed | CC0 |
| `public/mat/m3_*.ktx2` | white bricks surface | Poly Haven, https://polyhaven.com/a/white_bricks, by Rob Tuytel; resized, tone evened out, compressed | CC0 |
| `public/mat/m4_*.ktx2` | rough wood surface | Poly Haven, https://polyhaven.com/a/rough_wood, by Rob Tuytel; resized, tone evened out, compressed | CC0 |
| `public/mat/m5_*.ktx2` | clay roof tiles 02 surface | Poly Haven, https://polyhaven.com/a/clay_roof_tiles_02, by Amal Kumar; resized, tone evened out, compressed | CC0 |
| `public/mat/m6_*.ktx2` | asbestos sheet surface | Poly Haven, https://polyhaven.com/a/asbestos_sheet, by Amal Kumar; resized, tone evened out, compressed | CC0 |
| `public/mat/m7_*.ktx2` | concrete wall 004 surface | Poly Haven, https://polyhaven.com/a/concrete_wall_004, by Dario Barresi, Charlotte Baglioni; resized, tone evened out, compressed | CC0 |
| `public/mat/m8_*.ktx2` | rusty corrugated iron surface | Poly Haven, https://polyhaven.com/a/rusty_corrugated_iron, by Charlotte Baglioni; resized, tone evened out, compressed | CC0 |
| `public/mat/m9_*.ktx2` | green metal rust surface | Poly Haven, https://polyhaven.com/a/green_metal_rust, by Rob Tuytel; resized, tone evened out, compressed | CC0 |
| `public/mat/m10_*.ktx2` | rusty painted metal surface | Poly Haven, https://polyhaven.com/a/rusty_painted_metal, by Amal Kumar; resized, tone evened out, compressed | CC0 |
| `public/mat/m11_*.ktx2` | bark brown 02 surface | Poly Haven, https://polyhaven.com/a/bark_brown_02, by Rob Tuytel; resized, tone evened out, compressed | CC0 |
| `public/mat/m12_*.ktx2` | pine bark surface | Poly Haven, https://polyhaven.com/a/pine_bark, by Dimitrios Savva; resized, tone evened out, compressed | CC0 |
| `public/mat/m13_*.ktx2` | whitewashed brick surface | Poly Haven, https://polyhaven.com/a/whitewashed_brick, by Charlotte Baglioni; resized, tone evened out, compressed | CC0 |
| `public/mat/m14_*.ktx2` | grey plaster 02 surface | Poly Haven, https://polyhaven.com/a/grey_plaster_02, by Rob Tuytel; resized, tone evened out, compressed | CC0 |
| `public/mat/m15_*.ktx2` | hessian 230 surface | Poly Haven, https://polyhaven.com/a/hessian_230, by colormass, Rico Cilliers; resized, tone evened out, compressed | CC0 |
| `public/mat/m16_*.ktx2` | knitted fleece surface | Poly Haven, https://polyhaven.com/a/knitted_fleece, by colormass, Rico Cilliers; resized, tone evened out, compressed | CC0 |
| `public/mat/m17_*.ktx2` | crepe georgette surface | Poly Haven, https://polyhaven.com/a/crepe_georgette, by colormass, Rico Cilliers; resized, tone evened out, compressed | CC0 |

`src/data/world.json` holds building footprints (cadastre, CC BY 4.0), tree positions (LGIA, CC0) and the road line (OpenStreetMap, ODbL).
All other sounds (steps in fresh and trodden snow, runners, howling wind, landings, the dog's breath, sniffing, digging, whining and paws, the child's breath, owl, pond ice, creaking wood, far-off howling) are our own synthesis, made in the browser by `src/audio/synth.ts` and `src/audio/audio.ts`.

## Code libraries
three.js (MIT), meshoptimizer (MIT), Basis Universal (Apache-2.0). Tools only: Vite, TypeScript, ESLint, Vitest, Playwright, sharp, gltfpack, ktx2-encoder, Blender, Kokoro, NumPy, SciPy, scikit-image, OpenCV.
