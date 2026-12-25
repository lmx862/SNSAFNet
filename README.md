# SNSAFNet

**Structured Noise Separation and Adaptive Fusion Network for Thermal Infrared Burst Denoising**

> The paper has not been published yet. The code will be released in this repository after publication.

## Overview

Thermal infrared images are often degraded by three kinds of noise: random noise, row and column stripes, and low-frequency nonuniformity. Averaging the frames of a short burst suppresses the random noise, but the stripes and the nonuniformity stay nearly fixed on the sensor. They remain after fusion and also disturb the registration between frames.

SNSAFNet is a burst denoising network designed for this problem. It

- reduces the influence of fixed stripes on inter-frame registration;
- separates the structured noise from the scene, using multiple frames and a camera prior;
- fuses frames and bursts adaptively to suppress random noise and recover thermal details.

## Release plan

- [ ] Network code
- [ ] Training and evaluation code
- [ ] Pretrained weights
- [ ] Instructions for data preparation

## Citation

Citation information will be added after the paper is published.

## License

A license will be added together with the code.

## Contact

For questions, please open an issue in this repository.
