# Denoise and Inpainted using deep image priors

An implementation of a U-Net architecture inspired by the Deep Image Prior research paper (Ulyanov et al.) in pytorch. It supports denoising and inpainting, controlled via a single variable 'task = denoise' or 'task = inpaint'.


## Task: Inpainting

### Original Image
![Airplane_image](original_images/airplane_orginal.png)

### Corrupted Image
![Corrupted_image](corrupted_images/airplane_corrupted.png)

### Inpainted Image
![Inpainted_image](inpainted_images/airplane_inpainted.png)

## Task: Denoising

### Original Image
![img_1_original](original_images/img_1.png)

### Corrupted Image
![img_1_corrupted](corrupted_images/corrupted_img_1.png)

### Inpainted Image
![img_1_denoised](denoised_images/denoised_img_1.png)