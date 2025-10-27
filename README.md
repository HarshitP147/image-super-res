# Image Super-Resolution

You are responsible for building a pipeline for generating images for an art display. Currently we use an already trained diffusion model to do image generation, however the spatial resolution of the generated images are small and not suitable for the display. The current diffusion model produces images at 32x32. You are given a dataset of crops from high-res images. Your task is to use these images to train a super-resolution model to up-sample images from 32x32 to 128x128 (a factor of 4). You have to downsample these images and use them as input to the super-resolution neural network.

## Your task
You are required to:

1) Generate an approriate dataset (training/test) using the provided data.

2) Design a super-resolution network and train it.

3) You will be evaluated in terms of both PSNR and [SSIM](https://en.wikipedia.org/wiki/Structural_similarity_index_measure). You might want to investigate how choosing a loss other than L1 or L2 might help.

