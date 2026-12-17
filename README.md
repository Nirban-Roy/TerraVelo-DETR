<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:052c3f,50:0b4f6c,100:1b8a8f&height=180&section=header&text=TerraVelo-DETR&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Terrain-aware%20detection%20transformer%20for%20off-road%20scenes&descAlignY=58" alt="TerraVelo-DETR" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/DINOv2-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle-FFCB2F?style=for-the-badge&logo=kaggle&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/TerraVelo-DETR/)**

</div>

A camera based obstacle detector for off-road scenes that reads the type of ground and uses it to find obstacles on trails it has never seen.

## ✨ Features

| | |
|---|---|
| 🌲 **Off-road obstacles** | Poles, vehicles, logs, rocks, people, signs and more |
| 🧠 **Detection transformer** | A DINOv2 vision transformer and a 300 query decoder |
| 🌱 **Terrain aware** | A terrain code scales and shifts the features |
| 🧭 **Velocity steps** | Rough boxes move onto objects in 2 small steps |
| ⚖️ **Fair comparison** | Against 9 detection transformers, 3 seeds each |
| 🌍 **Transfer tests** | RELLIS-3D and GOOSE |

## 🔄 How it works

```mermaid
flowchart TD
    A(["Camera image"]):::input --> B["DINOv2-S encoder"]:::process
    B --> C[/"Feature map"/]:::data
    C --> D["Pool and small network"]:::process
    D --> E[/"Terrain code"/]:::data
    E --> F["Scale and shift features"]:::process
    C --> F
    F --> G["Decoder with 300 queries"]:::process
    G --> H[/"One shot boxes"/]:::data
    H --> I{"Velocity steps chosen on validation?"}:::decision
    I -- "Yes" --> J["Two Euler steps with velocity head"]:::safe
    I -- "No" --> K(["Obstacle boxes"]):::output
    J --> K
    L[("Training frames")]:::store -.-> B
    classDef input fill:#052c3f,stroke:#02131c,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#0b4f6c,stroke:#052c3f,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#1b8a8f,stroke:#0b4f50,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decision fill:#f28c28,stroke:#8a4a0a,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef safe fill:#c2562f,stroke:#6e2a12,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef store fill:#6b4c9a,stroke:#3a2760,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#2e7d32,stroke:#14401a,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

You need a web browser and a free [Kaggle](https://www.kaggle.com) account, which gives you a GPU.

### Main model

1. Get the code: press <img src="https://img.shields.io/badge/%3C%3E%20Code%20%E2%96%BE-1F883D?style=flat-square" alt="&lt;&gt; Code ▾" align="absmiddle" height="22"> and then <a href="https://github.com/Nirban-Roy/TerraVelo-DETR/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/Download%20ZIP-57606A?style=flat-square" alt="Download ZIP" align="absmiddle" height="22"></a>. Unzip it.
2. Log in to [kaggle.com](https://www.kaggle.com), press <img src="https://img.shields.io/badge/%2B%20Create-FFCB2F?style=flat-square" alt="+ Create" align="absmiddle" height="22"> then <img src="https://img.shields.io/badge/New%20Notebook-FFCB2F?style=flat-square" alt="New Notebook" align="absmiddle" height="22">.
3. <img src="https://img.shields.io/badge/File-FFCB2F?style=flat-square" alt="File" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/Import%20Notebook-FFCB2F?style=flat-square" alt="Import Notebook" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> `main-model/TerraVelo-DETR/TerraVelo-DETR.ipynb`
4. <img src="https://img.shields.io/badge/%2B%20Add%20Input-FFCB2F?style=flat-square" alt="+ Add Input" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> the RUGD image and mask datasets named in the first cell of the notebook
5. Session options: <img src="https://img.shields.io/badge/GPU%20T4%20x2-FFCB2F?style=flat-square" alt="GPU T4 x2" align="absmiddle" height="22"> and <img src="https://img.shields.io/badge/Internet%20on-FFCB2F?style=flat-square" alt="Internet on" align="absmiddle" height="22">
6. <img src="https://img.shields.io/badge/Save%20Version-000000?style=flat-square" alt="Save Version" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/Save%20%26%20Run%20All%20%28Commit%29-FFCB2F?style=flat-square" alt="Save &amp; Run All (Commit)" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/Save-000000?style=flat-square" alt="Save" align="absmiddle" height="22">
7. From the <img src="https://img.shields.io/badge/Output-FFCB2F?style=flat-square" alt="Output" align="absmiddle" height="22"> tab, download the results.

### Comparison models

1. <img src="https://img.shields.io/badge/New%20Notebook-FFCB2F?style=flat-square" alt="New Notebook" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/Import%20Notebook-FFCB2F?style=flat-square" alt="Import Notebook" align="absmiddle" height="22"> <img src="https://img.shields.io/badge/%E2%86%92-57606A?style=flat-square" alt="then" align="absmiddle" height="22"> one notebook from `comparison/<model>/`, for example `comparison/RF-DETR-B/RF-DETR-B.ipynb`
2. Same inputs and settings, then <img src="https://img.shields.io/badge/Save%20%26%20Run%20All%20%28Commit%29-FFCB2F?style=flat-square" alt="Save &amp; Run All (Commit)" align="absmiddle" height="22">. Each notebook runs the learning rate search, three seeds, the two transfer tests and the speed test for its model.

### Tables and transfer data

1. Import `tables-and-transfer-data/prep-transfer.ipynb` to build the RELLIS-3D and GOOSE boxes.
2. Import `tables-and-transfer-data/analysis.ipynb` to make every table. The plan of the study is in `PROTOCOL.md` and the finished tables are in `ALL_TABLES.md`.

The trained checkpoints are not stored here because of their size. Your own run creates them. Results of a new run can differ slightly.

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>

