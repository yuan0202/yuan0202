<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Noto%20Sans%20TC&size=26&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=700&lines=%E4%BD%A0%E5%A5%BD%EF%BC%8C%E6%88%91%E6%98%AF%20Shaw%20Yuan;%E5%B7%A5%E6%A5%AD%20AI%20%C3%97%20%E9%9B%BB%E8%85%A6%E8%A6%96%E8%A6%BA;%E6%BA%96%E5%82%99%E8%B5%B4%E6%97%A5%E6%94%BB%E8%AE%80%E7%A0%94%E7%A9%B6%E6%89%80" alt="工業 AI × 電腦視覺" /></p>

<p align="center"><a href="https://github.com/yuan0202/yuan0202/blob/main/README.md">English</a> · <a href="https://github.com/yuan0202/yuan0202/blob/main/README.ja.md">日本語</a> · <a href="https://github.com/yuan0202/yuan0202/blob/main/README.zh-TW.md">繁體中文</a></p>

## 關於我

- 朝陽科技大學畢業，現居台北
- 準備赴日攻讀研究所
- 研究興趣：**工業 AI**、**電腦視覺**

## 代表專案

### [Auto-labeling](https://github.com/yuan0202/Auto-labeling)

**工業儀表 OCR 的自適應預分組標註工具**

人工標註數千張高度相似的儀表影像既慢又容易出錯；工廠光線不穩，也讓 0/1、7/1、小數點與負號容易混淆。

```mermaid
graph LR
    A["新影像"] --> B{"與群組誤差在 5% 內？"}
    B -- "是" --> C["歸入群組"]
    B -- "否" --> D["例外池：人工檢查"]
    C --> E["檢查首張：基準框與文字"]
    E --> F["偏移補償後執行 OCR"]
    F --> G["儲存結果"]
```

#### 成果

| 指標 | 結果 |
| --- | --- |
| 每張影像處理時間 | 1.0 秒 → 0.2 秒以下（縮短超過 80%） |
| 實測資料 | 6,200 張以上真實工廠影像 |

## 其他作品

- **[NodeMCU_OTA_Test](https://github.com/yuan0202/NodeMCU_OTA_Test)**：用於 OTA 更新實驗的 ESP32 版本化測試韌體
- **[SAO 100 Floors](https://github.com/waterdolphinkiller/sao-100-floors)**（開源貢獻）：第 14 層骨架已合併（[#745](https://github.com/waterdolphinkiller/sao-100-floors/pull/745)），主線與支線任務審查中（[#792](https://github.com/waterdolphinkiller/sao-100-floors/pull/792)）

## 技能

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![EasyOCR](https://img.shields.io/badge/EasyOCR-0A7EA4?style=for-the-badge)
![YOLO format](https://img.shields.io/badge/YOLO%20format-111F68?style=for-the-badge)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## GitHub 活動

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
