# CCSS-Net: Color-Calibrated Spatial–Spectral Network for Underwater Image Enhancement

## 📚 Introduction

Official implementation of **CCSS-Net**, a color-calibrated spatial–spectral network that decouples pixel-space color calibration from feature-space reconstruction for underwater image enhancement.

## 📖 Abstract

Underwater image enhancement (UIE) faces an inherent challenge in simultaneously correcting global color distortion and preserving sharp local structures. This difficulty arises because wavelength-selective absorption skews global channel distributions while particle scattering introduces smooth haze, directional blur, and nonlinear color–scattering coupling. Once projected into high-dimensional feature maps, global color bias becomes entangled with spatial textures across layers, whereas in pixel space it remains low-dimensional and directly tractable. Motivated by this observation, we propose the Color-Calibrated Spatial–Spectral Network (CCSS-Net), which decouples pixel-space color calibration from feature-space reconstruction so downstream layers focus on residual nonlinear coupling and structural recovery. Before encoding, global RGB statistics drive an image-adaptive affine transform with per-channel residual gating to attenuate dominant color bias. At the bottleneck, pixel-wise Kolmogorov–Arnold Network (KAN) spline mappings couple with directional-fusion four-way selective state-space scanning to model nonlinear long-range interactions with linear complexity. Across the encoder–decoder, Haar wavelet fusion and Laplacian-guided modulation separate directional textures from low-frequency haze while emphasizing structural boundaries. Evaluations across paired and real-world benchmarks demonstrate notable improvements in chromatic restoration, structural clarity, and cross-dataset perceptual quality, alongside clear advantages in parameter and computational efficiency.

## 🏗️ Architecture

![CCSS-Net Framework](CCSS-Net-framework.png)
