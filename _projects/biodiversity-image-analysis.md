---
layout: project
title: "Image Analysis for Biodiversity Inventorying"
permalink: /projects/biodiversity-image-analysis/
period: "2025–2026"
context: "Master Data Science, Université de Lille"
description: "Self-contained QGIS 3.x plugin automating IGN FLAIR-1 ResNet-34 U-Net semantic segmentation on aerial orthophotos for land-cover mapping and biodiversity monitoring."
importance: 2
category: "research · computer vision"
tags:
  - computer-vision
  - deep-learning
  - research
github_repos:
  - label: "Plugin-QGIS-semantic_segmentation"
    url: "https://github.com/Kelian0/Plugin-QGIS-semantic_segmentation"
report: "https://github.com/Kelian0/Plugin-QGIS-semantic_segmentation/blob/main/User_Guide.pdf"
report_label: "User Guide (PDF)"
---

## Overview

Developed during my Master's research project in Data Science at **Université de Lille**, this project delivers a self-contained **QGIS 3.x plugin** ([`Plugin-QGIS-semantic_segmentation`](https://github.com/Kelian0/Plugin-QGIS-semantic_segmentation)) that brings deep learning land-cover segmentation directly to GIS workflows for biodiversity inventorying and fallow-land monitoring.

Instead of requiring command-line setup or manual environment configuration, the plugin lets ecologists and analysts load high-resolution aerial orthophotos (such as 0.2 m/px IGN imagery via WMS), run pretrained **FLAIR-1** semantic segmentation in the background, tailor output classes to their study site, and export quantitative land-cover distributions straight inside QGIS.

---

## How the FLAIR-1 U-Net Model Works

Under the hood, the plugin runs pretrained **IGN FLAIR #1** weights built with `segmentation_models_pytorch` using a **U-Net** architecture paired with a **ResNet-34** encoder (`resnet34_unet`), bundling both **3-band RGB** and **4-band RGBI** (Red, Green, Blue + Near-Infrared) checkpoints:

- **Encoder (ResNet-34 Contracting Path):** Processes each **512 × 512** aerial patch through residual convolutional blocks that progressively downsample spatial resolution while increasing feature depth. Early layers capture fine edges and local surface textures, while deeper stages encode broader land-cover context (forest canopy, buildings, agricultural parcels, roads).
- **Decoder (Expanding Path) & Skip Connections:** Progressively upsamples the deep semantic representation back to the full **512 × 512** input resolution. At every resolution level, **skip connections** concatenate the corresponding high-resolution encoder feature maps with the upsampled decoder features, restoring sharp boundaries around roofs, tree crowns, and parcel edges that downsampling alone would blur.
- **Pixel-Wise Classification & Sliding-Window Inference:** A final prediction head outputs class probabilities for every pixel across FLAIR's land-cover taxonomy (*building, pervious/impervious surface, bare soil, water, coniferous, deciduous, brushwood, vineyard, herbaceous vegetation, agricultural/plowed land, swimming pool, snow, greenhouse, other*). Because aerial orthophotos are much larger than a single patch, FLAIR's `zone_detect` engine runs sliding-window inference on **512 × 512 tiles with a 128 px overlap margin**, seamlessly stitching predictions without tile-edge artifacts.

---

## End-to-End Plugin Pipeline

1. **Band Selection & Virtual Raster Assembly (GDAL):**
   From any raster layers loaded in QGIS (for example, IGN Geoplateforme *photographies aériennes* and *infrarouge fausses couleurs* exported as GeoTIFFs), the user selects Red, Green, Blue, and optionally Near-Infrared bands. The plugin extracts each band via `gdal:translate`, stacks them into a multi-band VRT (`gdal:buildvirtualraster`), and optionally clips to a chosen map extent (`gdal:cliprasterbyextent`) before inference.
2. **Automatic RGB / RGBI Model Selection & Normalization:**
   If a Near-Infrared band is supplied, the plugin automatically loads the **4-band RGBI** ResNet-34 U-Net checkpoint (`FLAIR-INC_rgbi_15cl_resnet34-unet_weights.pth`) for stronger vegetation discrimination; otherwise it falls back to the **3-band RGB** checkpoint (`FLAIR-INC_rgb_15cl_resnet34-unet_weights.pth`). Channel-wise FLAIR normalization parameters and inference settings (`512 × 512` patches, `128 px` margin, batch size 4) are written to a temporary YAML config.
3. **Background Deep Learning Inference (`QgsTask`):**
   Inference executes asynchronously in a subprocess inside the plugin's isolated `micromamba` Python environment via `FlairInferenceTask`, streaming progress updates and logs to the QGIS dialog without freezing the UI (typically 1–5 minutes depending on area size).
4. **Post-Processing & Optional Mask Clipping:**
   Depending on the selected output mode, the plugin either re-evaluates `argmax` over filtered class probabilities (*Class Exclusion*) or reclassifies the predicted mask into custom groups (*Class Grouping*). When a polygon mask layer is provided, the GeoTIFF is clipped via `gdal:cliprasterbymasklayer` (`NoData = 255`) and `generate_hist.py` optionally computes land-cover statistics.
5. **Styled QGIS Layer Integration:**
   The segmented GeoTIFF is automatically added to the active QGIS project and styled with a `QgsPalettedRasterRenderer` at **50% opacity** using the active color table, allowing immediate visual inspection over the source orthophoto.

---

## Key Features

- **Zero-Setup Cross-Platform Environment:** On first launch, the plugin detects the host OS and architecture (Windows, macOS Intel/Apple Silicon, Linux x86_64/ARM64) and uses bundled **`micromamba`** to provision an isolated Python 3.10 + GDAL + PyTorch/FLAIR environment (~3 GB), leaving QGIS's system Python untouched.
- **RGB & RGBI Aerial Support:** Works with standard RGB orthophotos and seamlessly upgrades to RGBI when Near-Infrared imagery is available; the [User Guide](https://github.com/Kelian0/Plugin-QGIS-semantic_segmentation/blob/main/User_Guide.pdf) includes step-by-step instructions for pulling IGN WMS imagery across all French departments.
- **Pre-Inference Extent & Post-Inference Vector Masking:** Clip to a bounding extent before running the U-Net to save compute time, then clip the final segmentation to exact study-parcel polygons.
- **Class Exclusion Mode:** Remove classes known to be absent from the study area without retraining — the model outputs per-pixel class probabilities (`class_prob`), zeroes out excluded channels, and assigns each pixel to the highest remaining probability.
- **Interactive Class Grouping & JSON Presets:** Merge fine-grained FLAIR classes into custom ecological categories (e.g., combining *Herbaceous vegetation*, *Brushwood*, *Coniferous*, and *Deciduous* into a single `vegetation` group) using a drag-and-drop tree editor and custom color pickers, with full `.json` save/load support.
- **Automated Land-Cover Statistics:** When paired with a mask layer and the *Produce histogram* option, exports a color-matched bar chart (`histogram.png`) and percentage table (`histogram_data.csv`) for quantitative biodiversity tracking over time.

---

## Sample Output

<figure class="kp-figure">
  <img
    src="{{ '/assets/img/projects/biodiversity-segmentation-example.jpg' | relative_url }}"
    alt="FLAIR-1 aerial semantic segmentation map overlaid on orthophoto imagery"
    data-zoomable
    loading="lazy"
  >
  <figcaption>
    Sample FLAIR-1 ResNet-34 U-Net semantic segmentation overlay produced by the QGIS plugin, classifying forest canopy, herbaceous vegetation, agricultural plots, buildings, and impervious surfaces.
  </figcaption>
</figure>

---

## Resources

- **Code & Plugin Archive:** [`Kelian0/Plugin-QGIS-semantic_segmentation`](https://github.com/Kelian0/Plugin-QGIS-semantic_segmentation)
- **Documentation:** [Plugin User Guide (PDF)](https://github.com/Kelian0/Plugin-QGIS-semantic_segmentation/blob/main/User_Guide.pdf) — installation, IGN WMS data acquisition, segmentation options, and French department imagery catalog.

---

## References

- A. Garioud, S. Peillet, E. Bookjans, S. Giordano, and B. Wattrelos, *"FLAIR #1: semantic segmentation and domain adaptation dataset,"* arXiv preprint [arXiv:2211.12979](https://arxiv.org/abs/2211.12979), 2022.
