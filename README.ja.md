<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Noto%20Sans%20JP&size=26&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=700&lines=%E3%81%AF%E3%81%98%E3%82%81%E3%81%BE%E3%81%97%E3%81%A6%E3%80%81Shaw%20Yuan%20%E3%81%A7%E3%81%99;%E7%94%A3%E6%A5%ADAI%20%C3%97%20%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF%E3%83%93%E3%82%B8%E3%83%A7%E3%83%B3;%E6%97%A5%E6%9C%AC%E3%81%AE%E5%A4%A7%E5%AD%A6%E9%99%A2%E9%80%B2%E5%AD%A6%E3%82%92%E6%BA%96%E5%82%99%E4%B8%AD" alt="産業AI × コンピュータビジョン" /></p>

<p align="center"><a href="https://github.com/yuan0202/yuan0202/blob/main/README.md">English</a> · <a href="https://github.com/yuan0202/yuan0202/blob/main/README.ja.md">日本語</a> · <a href="https://github.com/yuan0202/yuan0202/blob/main/README.zh-TW.md">繁體中文</a></p>

## 自己紹介

- 朝陽科技大学卒業、台北在住
- 日本の大学院進学に向けて準備中
- 研究関心：**産業AI**、**コンピュータビジョン**

## 代表プロジェクト

### [Auto-labeling](https://github.com/yuan0202/Auto-labeling)

**工業用メーターOCR向けの適応型プレグルーピング・アノテーションツール**

似たようなメーター画像を数千枚も手作業でラベル付けするのは時間がかかり、ミスも起きやすい作業です。さらに工場の不安定な照明により、0/1、7/1、小数点、マイナス記号などが混同されやすくなります。

```mermaid
graph LR
    A["新しい画像"] --> B{"グループとの誤差は5%以内？"}
    B -- "はい" --> C["グループに追加"]
    B -- "いいえ" --> D["例外プール：手動確認"]
    C --> E["先頭画像を確認：基準の枠と文字"]
    E --> F["位置ずれを補正してOCR"]
    F --> G["結果を保存"]
```

#### 成果

| 指標 | 結果 |
| --- | --- |
| 画像1枚あたりの処理時間 | 1.0秒 → 0.2秒未満（80%以上短縮） |
| 検証データ | 実際の工場画像 6,200枚以上 |

## その他の活動

- **[NodeMCU_OTA_Test](https://github.com/yuan0202/NodeMCU_OTA_Test)**：OTA更新の実験用にバージョン分けした ESP32 テストファームウェア
- **[SAO 100 Floors](https://github.com/waterdolphinkiller/sao-100-floors)**（オープンソースへの貢献）：第14層の骨子がマージ済み（[#745](https://github.com/waterdolphinkiller/sao-100-floors/pull/745)）、メインとサイドのクエストはレビュー中（[#792](https://github.com/waterdolphinkiller/sao-100-floors/pull/792)）

## 使用技術

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![EasyOCR](https://img.shields.io/badge/EasyOCR-0A7EA4?style=for-the-badge)
![YOLO format](https://img.shields.io/badge/YOLO%20format-111F68?style=for-the-badge)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## GitHub の活動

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
