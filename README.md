# MTF-Measurement-System-Through-Laminated-Glass
We built a computational model in Ansys Zemax OpticStudio to quantify how much contrast
a forward-facing camera loses when it looks through the laminated windshield provided by
Vitro. We took the geometry from the CAD file, fitted a local biconic surface to each face
of the laminate in the head-up display (HUD) region, and placed an ideal 10 mm, f /2 lens
behind the glass at an incidence angle of 61◦. The FFT MTF at half the Nyquist frequency
of a Sony IMX324 sensor (111 lp/mm) stays between 0.81 and 0.83 for field angles up to 15◦,
within 3% of the diffraction limit of the lens. The exception is the tangential component at
20◦ of vertical field, which falls to 0.70, a signature of astigmatism caused by the oblique
incidence. All field points meet the criterion MTF ≥ 0.5 at 111 lp/mm. A 5 mm shift of the
camera changes the MTF by less than 0.03. The actual camera zone of the windshield and
an experimental validation remain pending


## Intellectual Property and License

Copyright © 2026 [Copyright holders].
All rights reserved.

This project was developed in collaboration with Vitro.

Public availability of this repository does not imply
permission to use, modify, reproduce, distribute, or
commercialize its contents.

This project is not open-source software.

For authorized use, please refer to the LICENSE file
and the applicable intellectual property agreements.
