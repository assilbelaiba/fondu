# fondu

Melt one scene into the next, live with your phone camera (a real-time datamosh effect).

**Try it:** https://assilbelaiba.github.io/fondu/

1. Point at something and hold `freeze`. The picture stops.
2. Aim at the next thing using the small view. The frozen picture shows through it, so you can match your hand or object to it. Then let go. Nothing shows that you switched scenes: the picture only sways with your hand until you really move. Then your movement reveals what is really there, sharp where things move. What nothing touches stays from the old scene, and nothing fades by itself.
3. Press `freeze` again to chain another scene, or `clean` to go back to the normal camera.

If you are recording, the aiming part is skipped.

Video is processed on your device. Nothing is uploaded.

## How it works

Compressed video mostly stores movement instead of full pictures. Datamoshing applies the movement of scene B to the picture of scene A. For each camera frame, WebGL2 shaders:

1. copy the frame and make small grey versions;
2. find where each of 36 × 64 big blocks was in the previous frame, then refine that for 90 × 160 small blocks, to a fraction of a pixel;
3. until the phone has really moved, sway the frozen picture in one piece, so the cut is invisible. After that, push it along with the movement of each block;
4. keep the old scene's colour, and add the new scene's light and shape where it moves;
5. where a hand passes, show the real scene at once, still stained with the old colours. Wiping again cleans a bit more.

It is one HTML file with no libraries and no build step.

## Run it on a computer

Serve the folder and open it on `localhost`. Browsers only allow the camera on `https://` or `localhost`.

Inspired by [Supermosh](https://github.com/supermosh/supermosh.github.io). The code here is written from scratch.
