# fondu

Melt one scene into the next, live with your phone camera (a real-time datamosh effect).

**Try it:** https://assilbelaiba.github.io/fondu/

- **live**: tap `melt`, then point the phone at something else.
- **cut**: tap `grab`, aim at a second scene, then tap `melt`. If you are recording, the aiming part is skipped.
- `6s` changes how long the melt lasts (3s, 6s, 12s or endless).

Video is processed on your device. Nothing is uploaded.

## How it works

Compressed video mostly stores movement instead of full pictures. Datamoshing applies the movement of scene B to the picture of scene A. For each camera frame, WebGL2 shaders:

1. copy the frame and make a small grey version;
2. find where each of 36 × 64 blocks was in the previous frame (block matching);
3. move the old picture's pixels by those movements;
4. slowly let the new scene back in.

It is one HTML file with no libraries and no build step.

## Run it on a computer

Serve the folder and open it on `localhost`. Browsers only allow the camera on `https://` or `localhost`.

Inspired by [Supermosh](https://github.com/supermosh/supermosh.github.io). The code here is written from scratch.
