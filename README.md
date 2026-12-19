# Linear transformations of the plane

An interactive demo for an introductory linear algebra course (written with MAT223 at the University of Toronto in mind). Drag the columns of a 2×2 matrix A and watch it transform the plane, with the eigenvectors, eigenvalues and determinant shown as you go.

**Live:** https://kylebower.com/2d-transform/

## What it shows

- **The columns of A.** Drag the tips of Ae₁ and Ae₂, or type the four entries. Dragging snaps to 0.5 by default (change it under *Show*).
- **The transformed plane.** The image of the grid, with the original grid underneath. *Play* slides the plane from I to A through (1−t)I + tA, except that a rotation (or a rotation with scaling) turns the plane through the angle as it goes, rather than shrinking it through the middle.
- **Determinant.** The image of the unit square, with its signed area. It turns orange when det A < 0 (orientation reverses). Turn on the letter F to see the flip.
- **Eigenvectors.** Real eigenvectors are drawn as dashed invariant lines labelled with their eigenvalues. The readout lists the characteristic polynomial, eigenvalues and eigenvectors, and says when A is a scalar matrix, not diagonalizable, has complex eigenvalues, or is singular.
- **A test vector.** Turn on *Test vector x and Ax* under *Show*, then drag x to see Ax. A note appears when x is an eigenvector.
- **Examples.** Rotations, reflections, shears, projections, and matrices with distinct, repeated, negative and complex eigenvalues, each with a one-line note.

## For lectures and course pages

- **Presentation mode** enlarges text, lines and the view for a projector.
- **Links** keep the matrix, so you can link to a specific example: `?m=a,b,c,d` gives A = [[a, b], [c, d]]. For example, [`?m=1,1,0,1`](https://kylebower.com/2d-transform/?m=1,1,0,1) is a shear. Add `&present=1` to open in presentation mode.
- **Embedding.** Add `embed=1` to hide the title bar inside an iframe:

  ```html
  <iframe src="https://kylebower.com/2d-transform/?embed=1&m=2,1,1,2" width="100%" height="640" style="border:0"></iframe>
  ```

## Development

Plain HTML, CSS and JavaScript with no build step and no dependencies. Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). The live copy is served from the `2d-transform/` folder of [kylebower.github.io](https://github.com/kylebower/kylebower.github.io), so copy `index.html`, `style.css` and `app.js` there after a change.
