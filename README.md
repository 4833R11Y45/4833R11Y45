# Abeer Ilyas

Computer vision engineer. I build detection, OCR and vision-language systems that run on the customer's own hardware, and I test them on data they have not seen.

## Projects

**[juggle-cv](https://github.com/4833R11Y45/juggle-cv)**: football juggling analysis from ordinary video. It counts touches, names the body part, and measures flight time and height by fitting a parabola to each flight. YOLOX and RTMPose on ONNX Runtime, with a 28 MB profile for phone-class CPUs. On the clearer unseen clips it reaches 0.90 recall and 0.96 precision. The README covers the test method and where it fails.

**[mirage-solar-segmentation](https://github.com/4833R11Y45/mirage-solar-segmentation)**: can a 21.6 MB general vision model be specialised for rooftop solar panels? Mirage against SegFormer-B0 and YOLO26n-seg, trained on the same 39,546 tiles and scored on the same 7,789 held-out tiles, with CPU and browser timing. Fine-tuning took Mirage from 0.07 to 0.76 IoU. The two dedicated models reached 0.83 and ran faster.

**[Vehicle detection from surveillance drones](https://github.com/4833R11Y45/Vehicle-Detection-using-YOLOv8-Faster-R-CNN-and-SSD)**: code for my first-author paper at IEEE ICECET 2024. It benchmarks YOLOv8, Faster R-CNN and SSD under domain shift and releases the Pak Vehicles UAV dataset. [Paper (DOI)](https://doi.org/10.1109/ICECET.2024.10698500)

## Open source

**Ultralytics**: [PR #28054](https://github.com/ultralytics/ultralytics/pull/28054), merged. A position-bias experiment on satellite tiles became a note in the augmentation guide on validating object-centred datasets with tiles cut the way they are at deployment.

## Client work

Most of my production work is under NDA, so the code is private. In outline:

- **Handwritten lab forms, fully offline.** Replaced hosted detection and LLM APIs with a local YOLO detector and a self-hosted vision-language model on vLLM, so the product runs inside a lab's network. Per-form processing went from 2 to 5 minutes to 6 to 30 seconds (8.8 s average).
- **Serving and reliability.** Per-request checkpointing and intake gated on live GPU memory, after CUDA out-of-memory failures under peak load. Every production YOLO model exported and deployed on ONNX Runtime.
- **Technical drawings.** Legend parsing, tag extraction and tag-to-schedule reconciliation for HVAC takeoff, using vector geometry, OCR and VLM extraction.

## Stack

Python · PyTorch · ONNX Runtime · OpenCV · vLLM · Transformers · YOLO · YOLOX · PaddleOCR · FastAPI · Docker

## Contact

[LinkedIn](https://www.linkedin.com/in/abeer-i-498206206/) · [Email](mailto:abeer.ilyas2001@gmail.com)

Open to computer vision roles and research collaborations.
