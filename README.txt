NUTMEG — corrected lens portal coverage

FIX: The previous build initialized the portal radius to 76px, while the
supplied drone's transparent lens opening is approximately 119px in the
source image. That caused the cream overlay to cover the outer part of the
transparent lens cutout.

The portal now starts at 121 source-image pixels (119px measured cutout plus
a 2px overlap), and both the SVG aperture and the drone's expanding radial
mask use that same starting radius. This removes the cream crescent and
preserves the reference expanding-portal transition.

The supplied drone asset is unchanged: assets/drone.webp.
The drone remains fixed. The portal expands from the actual lens centre and
the drone is cleared progressively, with its final fade at the end.

Change the image revealed through the lens by replacing the URL in the
`portalFootage` image element in index.html.
