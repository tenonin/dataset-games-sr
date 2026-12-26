# SRGame: a super-resolution dataset for video games

[Português](README.pt-BR.md)

Super-resolution rebuilds a sharp image from a low-resolution one. Games use it to run faster without losing image quality, but the networks behind it rarely share their training data. SRGame is a dataset of game images made for this research, created for my bachelor's thesis at CESAR School in 2022.

![The same Skyrim frame in four versions: original, bicubic, bicubic with blur, and bicubic with salt-and-pepper noise](docs/degradations.jpg)

*Crop of a Skyrim frame and its versions reduced 4 times.*

## The dataset

**2,441 images from 9 games**, all PNG at 1920×1080:

| Source | Games | Collected | Kept |
| --- | --- | --- | --- |
| Atronach Detector (Skyrim) | 1 | 2,400 | 2,259 |
| Volunteer submissions | 8 | 253 | 182 |
| **Total** | **9** | **2,653** | **2,441** |

Images in any other resolution were removed. Each remaining image has low-resolution versions in three scales and three types of degradation: bicubic, bicubic + blur, and bicubic + salt and pepper.

This repository has the processing scripts and the full thesis. The images are not included.

## Results

Each low-resolution image was enlarged back with bicubic interpolation and compared with the original. This gives a baseline for super-resolution models. Values are PSNR (dB) / SSIM, and higher is better.

| Degradation | 2x | 3x | 4x |
| --- | --- | --- | --- |
| Bicubic | 34.96 / 0.968 | 31.11 / 0.938 | 28.89 / 0.907 |
| Bicubic + blur | 29.73 / 0.908 | 28.16 / 0.874 | 26.98 / 0.848 |
| Bicubic + salt and pepper | 23.00 / 0.754 | 19.72 / 0.661 | 16.96 / 0.556 |

Noise hurts more than resolution: an image reduced 2 times with salt and pepper scores worse than one reduced 4 times without it.

## Scripts

Run them from the `models` folder, in this order:

| Script | What it does |
| --- | --- |
| `check_resolution.py` | Moves images that are not 1920 pixels wide to another folder |
| `downscale.py` | Creates the low-resolution versions (50%, 35% and 25% of the original size) |
| `upscale.py` | Enlarges them again with bicubic interpolation |
| `psnr_ssim.py` | Computes the average PSNR and SSIM |

`salt_pepper.py` has the noise function used by `downscale.py`, `rename.py` copies images into the main folder, and `log.txt` has the original metrics.

```bash
pip install opencv-python scikit-image matplotlib
```

The scripts use fixed Windows paths. Before running them, change the paths at the top of each file and inside the `cv2.imwrite` calls, and create the output folders, because OpenCV does not create them.

## Read more

- [Full thesis, in Portuguese](_TCC____Lucas_Tenorio%20(5).pdf)
- [Master's dissertation](https://tenonin.github.io/?lang=en#tese), which continues this work by training Real-ESRGAN and HAT on game images

By [Lucas Andrade Tenório](https://tenonin.github.io/?lang=en). Game images belong to their publishers.
