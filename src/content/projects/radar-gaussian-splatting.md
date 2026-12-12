---
title: '3D Gaussian Splatting for Radar Imaging'
description: 'Senior design research adapting 3D Gaussian Splatting from cameras to radar: a ten-tool software survey on a V100 GPU cluster, a benchmark reproduction within 0.32 dB of the published results, and a one-command pipeline that scores reconstructions against true geometry, in collaboration with AFRL.'
status: 'In-Progress'
tags: ['3D Gaussian Splatting', '3D Reconstruction', 'Radar', 'CUDA', 'C++', 'Python', 'PyTorch', 'GPU Computing', 'HPC', 'Slurm', 'Linux', 'Computer Vision']
heroImage: '../../assets/project_images/radar-gaussian-splatting/astronaut-truth-vs-reconstruction.png'
featured: false
---

## Overview

Radar works in darkness, smoke, and fog, and it can see through fabric and cardboard, but each radar image is two-dimensional and shows a target from only one angle. 3D Gaussian Splatting (3DGS) is a recent graphics method that builds a 3D model from many 2D photographs, representing the scene as thousands of small, semi-transparent Gaussian blobs optimized to match every input view. Our senior design project at Miami University, *3D Gaussian Splatting for Radar Vision*, asks whether that method can be adapted to build 3D models from radar views instead, and how close the result comes to the object's true shape. It runs two semesters (ECE 448 and 449) in collaboration with the Air Force Research Laboratory (AFRL).

I built the team's repository, the software test harness, and the reconstruction pipeline described below, and ran the experiments behind the results.

## Choosing the Tools

No single program covers this problem. One tool is needed to generate radar images and another to reconstruct 3D from them, so the first deliverable was a survey: ten candidate radar and Gaussian splatting packages, each built and smoke-tested on Miami's Redhawk cluster (Slurm-scheduled, Tesla V100 GPUs) and scored on a 20-point rubric. That meant compiling C++ and CUDA research code against a pinned PyTorch/CUDA toolchain on an older CentOS base.

The most useful lesson was about testing itself: a failed test does not always mean what it seems. The highest-scoring package first reported 266 failures out of 568 tests. It had installed cleanly, but it decides at build time whether to compile GPU support, and the first build ran on a CPU-only node. Rebuilt on a GPU node with no other change, 567 of 568 tests passed. Four other apparent "doesn't support our GPU" failures also turned out to have unrelated causes, so I wrote them up as a checklist we now run before recording any result as a hardware incompatibility.

We chose Inria's reference 3DGS implementation for reconstruction and the differentiable SAR library torchbp for radar image formation in the spring. Because gradients can flow through torchbp, it can act as the radar renderer inside the training loop, not just as a data generator.

## The Pipeline

We validated everything on camera images before touching radar. 3DGS has published camera results to check against, while radar adds new physics; starting with radar would have made our own bugs indistinguishable from real radar effects.

One command takes a 3D model file all the way to scores and figures:

1. **Scene builder.** Imports a mesh (OBJ or textured GLB) or generates a parametric corner reflector, keeps its part names and colors, and samples 100,000 points on the true surface for scoring.
2. **View renderer.** Renders 100 training views from random positions on the upper hemisphere plus a separate ring of 200 held-out test views. A wrong camera convention lets 3DGS "train successfully" to a meaningless result, so a pose checker projects the true surface into every view and compares it with the object's silhouette before any training is allowed.
3. **Reconstruction.** Inria 3DGS, trained for 30,000 iterations as in the original paper, with a three-line patch that composites transparent training images onto the background (without it, the model fills with stray "floater" Gaussians).
4. **Scoring.** Image quality as PSNR on the held-out views, and shape as an F-score: the share of Gaussians that lie on the true surface balanced against the share of the surface that has a Gaussian nearby.

The same script runs on the cluster and on a desktop RTX 4070, where one object trains in 3 to 16 minutes in under 7 GB of GPU memory. Each stage has its own conda environment so conflicting package versions never collide. I also wrote tools that turn any run into an orbit video and a training timelapse, which we used throughout the final presentation.

## Results

**Benchmark reproduction.** Before trusting the pipeline on our own objects, we reproduced the original 3DGS results on all eight NeRF-Synthetic scenes. Our test PSNR landed within 0.32 dB of the [published values](https://github.com/graphdeco-inria/gaussian-splatting) on every scene, which confirmed the build, data handling, and scoring were correct.

**Our own objects.** With 100 training views, an astronaut, a kitten, and a radar corner reflector reconstructed at 45 to 51 dB on views never used in training, with shape F-scores of 0.91 to 0.96 (the image at the top of this page shows the true astronaut on the left and its reconstruction on the right, from an angle never used in training).

**More views, better models.** We rendered the same airplane with 4 and with 100 training views and scored both on the same 200 test views; the 4-view set is exactly the first four views of the 100-view set. Going from 4 to 100 views raised image quality from 23.7 to 48.6 dB, about 300 times less squared error, and shape from 0.84 to 0.95. A radar gets only a limited number of looks at a target, so this is the result that matters most for the spring: the collection geometry has to be planned, not taken opportunistically.

![The same airplane reconstructed from 4 training views (left), with missing and smeared parts, and from 100 training views (right), which matches the original.](../../assets/project_images/radar-gaussian-splatting/airplane-4-vs-100-views.png)

**A good picture is not a good shape.** Image scores alone can mislead. On one airplane dataset, training on a white background scored 6 dB *higher* than on black, yet the shape was clearly worse: the white fuselage blended into the background and largely disappeared, and a missing white fuselage still matches a white background pixel for pixel. A simple block shape showed the reverse case. It rendered almost perfectly (53.8 dB) but scored only 0.37 on shape, because a few large, flat Gaussians tile each face, and a score that counts Gaussian *centers* sees each of them as a single point. That is why every run carries both scores, and why improving the shape metric is on the spring plan.

![Gaussian centers on the block-shaped test object, colored by distance to the true surface. They crowd the edges, while the flat faces are covered by a few large Gaussians.](../../assets/project_images/radar-gaussian-splatting/step-shape-error.png)

## Why This Project

Most of my work has been at the hardware/software boundary: processors, FPGA pipelines, and bus interfaces. This project applies the same discipline to a research problem. Getting research CUDA code to build on real, older GPU hardware takes care with the toolchain, and designing experiments where only one variable changes at a time, then checking every number against a known answer, takes care with the method.

## Status and Next Steps

The fall semester (ECE 448) is complete: the survey, the ground-truth generator, the view renderer, and scored reconstructions are done, and the radar-motivated adjustment (an angle-dependent brightness on selected parts) is in progress. In the spring (ECE 449), the camera renderer is replaced by a radar renderer while the scene builder, reconstruction, and scoring stay the same:

- Give each Gaussian radar properties, such as reflectivity and how it changes with viewing angle, and form images in range and cross-range instead of through a pinhole camera.
- Generate radar training images with torchbp from the same 3D objects, so the same ground truth and scoring apply.
- Score shape by each Gaussian's footprint on the surface, not just its center.
- Work toward a first target application: identifying a ship from a few radar images taken through fog or cloud, where the sparse-view finding above applies directly.
