<img src="./banner.gif" alt="Pixel art of a student coding at a desk at night" width="100%" />

# Hyun Jun An

Undergraduate student in AI & Big Data at Woosong University, South Korea.

I study how to keep industrial vision models accurate after deployment: find the weak predictions, relabel them, and retrain. I recently finished a journal manuscript on a relabel-and-retrain workflow for YOLO segmentation.

## Projects

### [EasyMLOps-Gradio](https://github.com/qisens/EasyMLOps-Gradio/tree/ahj)

A browser tool that covers the YOLO workflow from labeling and training to inference and monitoring. It collects low-confidence predictions so they can be relabeled for the next training round. Industry-academia project with Qisens. My work is on the `ahj` branch.

### HP printer part recognition

Finds a printer part in a photo and returns its name and part number, across 40 HP LaserJet part classes. Capstone project with HP Printing Korea. I worked on the data pipeline and model training.

[Data pipeline](https://github.com/snj0x03/PV-DP-HPPK) · [Model and web app](https://github.com/snj0x03/PV-ML-HPPK)

### [Flood segmentation from radar satellite images](https://github.com/AnHyunJun-michael/sen1floods11-unet-sar)

U-Net for marking flooded pixels in Sentinel-1 images, built on 446 hand-labeled scenes. IoU is 0.661 on the test set and 0.645 on a flood event in Bolivia that was held out of training (mean of 3 seeds). A practice project with a polarization ablation and an error analysis.

### Team projects in private repositories

- **MotionFit**: billiards stroke analysis and coaching from a single camera
- **BandSync AI**: timing synchronization analysis for band ensembles
- **OptiGuard AI**: detection of cheating with AI smart glasses in exams

## Tools

- **Vision:** PyTorch, Ultralytics YOLO, RF-DETR, OpenCV
- **MLOps and backend:** Gradio, FastAPI, PostgreSQL, GeoServer, Docker
- **Frontend:** React
- **Environment:** Linux, Conda, Git

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/activity-dark.svg" />
  <img src="./profile/activity-light.svg" alt="GitHub contributions over the last year" width="100%" />
</picture>

## Contact

[Portfolio](https://anhyunjun-michael.github.io/)
