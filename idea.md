Idea 1 — Comparative review of feature extraction techniques for fruit acoustic signals
This is a solid survey paper. You'd cover:

Time-domain features (ZCR, energy, RMS)
Frequency-domain (FFT, dominant frequency, spectral centroid)
Time-frequency (MFCC, STFT, Wavelet, EMD+HHT)
And compare them across fruits — mango, watermelon, jackfruit, apple — asking which technique works best for which fruit type and why

The "why" part is what makes it interesting — hollow fruits respond differently than dense ones, so the physics drives which features are discriminative.

Idea 2 — Feature selection and reliability in acoustic maturity classification
This is more of a research gap / problem-focused review. Your exact experience — dominant frequency saying overripe while ZCR says unripe — is actually a known problem called feature conflict or label ambiguity. A review here would cover:

Why single features are unreliable
Feature ranking methods (mutual information, ANOVA F-score, PCA)
Multi-feature fusion strategies
Ground truth labeling challenges in acoustic datasets

This is more novel because fewer papers address why features conflict rather than just which features to use.
