<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Fira%20Code&size=26&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=700&lines=Hi%2C%20I%27m%20Shaw%20Yuan;Industrial%20AI%20%C3%97%20Computer%20Vision;Preparing%20for%20graduate%20study%20in%20Japan" alt="Industrial AI × Computer Vision" /></p>

<p align="center"><a href="https://github.com/yuan0202/yuan0202/blob/main/README.md">English</a> · <a href="https://github.com/yuan0202/yuan0202/blob/main/README.ja.md">日本語</a> · <a href="https://github.com/yuan0202/yuan0202/blob/main/README.zh-TW.md">繁體中文</a></p>

## About me

- Graduate of Chaoyang University, based in Taipei
- Preparing for graduate studies in Japan
- Research interests: **Industrial AI** and **Computer Vision**

## Featured project

### [Auto-labeling](https://github.com/yuan0202/Auto-labeling)

**Adaptive pre-grouping annotation tool for industrial meter OCR**

Labelling thousands of near-identical meter images by hand is slow and error-prone, and unstable factory lighting makes characters such as 0/1, 7/1, decimal points and minus signs easy to confuse.

```mermaid
graph LR
    A["New image"] --> B{"Within 5% of a group?"}
    B -- "yes" --> C["Assign to group"]
    B -- "no" --> D["Exception pool: manual review"]
    C --> E["Check the first image: anchor box and text"]
    E --> F["Offset compensation, then OCR"]
    F --> G["Save results"]
```

#### Results

| Metric | Result |
| --- | --- |
| Processing time per image | 1.0 s → under 0.2 s (over 80% faster) |
| Tested on | 6,200+ real factory images |

## Other work

- **[NodeMCU_OTA_Test](https://github.com/yuan0202/NodeMCU_OTA_Test)**: versioned ESP32 test firmware images for over-the-air update experiments
- **[SAO 100 Floors](https://github.com/waterdolphinkiller/sao-100-floors)** (open-source contribution): Floor 014 skeleton merged ([#745](https://github.com/waterdolphinkiller/sao-100-floors/pull/745)); main and side quests under review ([#792](https://github.com/waterdolphinkiller/sao-100-floors/pull/792))

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![EasyOCR](https://img.shields.io/badge/EasyOCR-0A7EA4?style=for-the-badge)
![YOLO format](https://img.shields.io/badge/YOLO%20format-111F68?style=for-the-badge)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## GitHub activity

<p align="center">
  <img alt="0-profile-details" src="https://raw.githubusercontent.com/yuan0202/yuan0202/main/profile-summary-card-output/transparent/0-profile-details.svg" width="98%" />
  <img alt="1-repos-per-language" src="https://raw.githubusercontent.com/yuan0202/yuan0202/main/profile-summary-card-output/transparent/1-repos-per-language.svg" width="48%" />
  <img alt="2-most-commit-language" src="https://raw.githubusercontent.com/yuan0202/yuan0202/main/profile-summary-card-output/transparent/2-most-commit-language.svg" width="48%" />
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yuan0202/yuan0202/output/snake-dark.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/yuan0202/yuan0202/output/snake.svg" width="98%" />
</picture>
</p>
