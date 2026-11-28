# DIP Syllabus Coverage

Source checked: `Frequency_Domain_Image_Enhancement.pdf` (slides 2–36, slide 1 missing from zip)
Not yet checked: `DIP.pptx`

## Covered

| #  | Topic                       | Where         | Notes                                                                        |
| -- | --------------------------- | ------------- | ---------------------------------------------------------------------------- |
| 4  | Frequency domain processing | Slides 7–14  | Pipeline: f(x,y) → FT F(u,v) → × H(u,v) → inverse FT → g(x,y); G = H·F |
| — | Ideal LPF                   | Slides 15–20 | H = 1 if D ≤ r0, else 0. Smaller r0 = more blur. Causes ringing             |
| — | Butterworth LPF             | Slides 21–25 | H = 1 / (1 + (D/r0)^2n). No sharp cutoff, little/no ringing                  |
| — | Gaussian LPF                | Slide 26      | H = e^(−D²/2σ²). Larger σ = higher cutoff, milder smoothing             |
| — | Ideal HPF                   | Slides 27–31 | H = 0 if D ≤ r0, else 1                                                     |
| — | Butterworth HPF             | Slides 32–35 | H = 1 / (1 + (r0/D)^2n). Better for sharpening than ideal HPF                |

D(u,v) = √(u² + v²), the distance from the centre of the frequency plane.

## Only touched briefly

| #  | Topic                         | Where                     |
| -- | ----------------------------- | ------------------------- |
| 3  | Spatial domain processing     | Slide 6 (definition only) |
| 11 | Intensity-based preprocessing | Slide 9 (s = T(r) only)   |

## Missing (study from another source)

- [ ] 1. Image fundamentals
- [ ] 2. Entire image processing workflow
- [ ] 5. Wavelet domain processing
- [ ] 6. Multiresolution
- [ ] 7. Mask processing
- [ ] 8. Convolution
- [ ] 9. Spatial filters with different noises
- [ ] 10. Image restoration
- [ ] 12. Histogram and histogram processing
- [ ] 13. Edge detection: first order, second order, Laplacian, LoG, Canny
- [ ] 14. Clustering: k-means, fuzzy
- [ ] 15. Features and feature representation
- [ ] 16. Classification and pattern recognition
- [ ] 17. Bayesian classification
- [ ] 18. Supervised and unsupervised learning

Gaps in the frequency-domain topic itself:

- [ ] Gaussian HPF: H = 1 − e^(−D²/2σ²)
- [ ] Why the ideal filter causes ringing (its sinc-shaped spatial response)
- [ ] Homomorphic filtering

## Error in slides

- **Slide 27** says a high-pass filter *smooths* the image by removing low frequencies. That is wrong: a high-pass filter **sharpens** the image and keeps edges and fine detail.
