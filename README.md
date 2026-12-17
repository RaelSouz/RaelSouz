<h1 align="center">Hi there 👋</h1>

<p align="center">
  <b>Self-taught developer working toward autonomous mobile robotics</b><br>
  Robotics · Computer vision · Embedded C/C++
</p>

---

## About me

- I'm building the skills to develop software for **autonomous mobile robots and humanoids**.
- My foundation is **C/C++** and **embedded systems**, with **Python** for machine learning and tooling.
- I like closing the loop on real hardware: train, quantize, deploy and **measure on real hardware**, the same discipline needed to run perception on robots with limited compute.
- Currently learning **computer vision** with **OpenCV** and **YOLO**.

---

## Robotics roadmap

| Area | Focus | Status |
|---|---|---|
| Embedded foundations | C/C++, microcontrollers, on-device inference | ✅ Done: see the project below |
| Perception | Computer vision with OpenCV and YOLO | 🔄 In progress |
| Robot software | ROS 2 | ⏭️ Next |
| Navigation and mapping | Nav2 and SLAM | 📌 Planned |

---

## Featured project

### [ESP32 Digit Classifier](https://github.com/RaelSouz/ESP32-Digit-Classifier)

Handwritten digit recognition running **fully on-device**: an int8-quantized CNN executed by TensorFlow Lite Micro on an ESP32, with an LVGL touchscreen UI. It is my hands-on practice with **neural-network inference under tight memory and latency budgets**, a constraint that also shapes perception on small robots.

- 99.21% on MNIST; **92%** on digits drawn on the device (up from 78% with data augmentation)
- ~37 KB model, 18 KB tensor arena, 474 ms per inference
- Reproducible training, results and figures included

<sub>C++ · TensorFlow Lite Micro · LVGL · PlatformIO · TensorFlow</sub>

---

## Tech stack

![C](https://img.shields.io/badge/-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/-C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![ESP32](https://img.shields.io/badge/-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/-PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VS Code](https://img.shields.io/badge/-VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
