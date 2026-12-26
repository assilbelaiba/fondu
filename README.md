# fondu

Melt one scene into the next, live with your phone camera (a real-time datamosh effect).

**Try it:** https://assilbelaiba.github.io/fondu/

1. Point at something and hold `freeze`. The picture stops.
2. Aim at the next thing and let go. Whatever moves breaks through the frozen picture.
3. Press `freeze` again to chain another scene, or `clean` to go back to the normal camera.

If you are recording, the aiming part is skipped.

Video is processed on your device. Nothing is uploaded.

## How it works

Compressed video mostly stores movement instead of full pictures. Datamoshing applies the movement of scene B to the picture of scene A. For each camera frame, WebGL2 shaders:

1. copy the frame and make a small grey version;
2. find where each of 36 × 64 blocks was in the previous frame (block matching);
3. leave a block frozen if nothing moved there; otherwise push the frozen picture along with the movement;
4. let the new scene through where movement alone can't explain the change.

It is one HTML file with no libraries and no build step.

## Run it on a computer

Serve the folder and open it on `localhost`. Browsers only allow the camera on `https://` or `localhost`.

Inspired by [Supermosh](https://github.com/supermosh/supermosh.github.io). The code here is written from scratch.
