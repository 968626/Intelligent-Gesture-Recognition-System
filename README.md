# GestureRecognition · 智能手势识别系统

![Python](https://img.shields.io/badge/Python-3.8%20recommended-3776AB?logo=python\&logoColor=white)

![PyQt5](https://img.shields.io/badge/GUI-PyQt5-3B7CB8)

![MediaPipe](https://img.shields.io/badge/Hand%20Tracking-MediaPipe-00A5E3)

![TensorFlow](https://img.shields.io/badge/Training-TensorFlow%202.x-FF6F00?logo=tensorflow)

![License](https://img.shields.io/badge/License-MIT-green)

一个基于 Python 的桌面手势识别系统：使用 **MediaPipe Hands** 提取手部 21 个关键点，结合几何规则识别 `0~5` 的数字手势，并通过 **PyQt5** 提供图片、摄像头和视频三种交互模式。项目同时包含基于 **CNN** 的 ASL 手语字母分类训练脚本。

---

## 功能特性

- 三种输入模式：静态图片、本地视频、实时摄像头
- 最多同时检测两只手，显示左右手识别结果与帧率
- 绘制手部关键点、连接线和手部区域轮廓
- GUI 面板展示识别结果，并提供置信度 / IoU 参数控件
- 提供独立的 CNN 训练脚本，支持数据增强、早停、学习率衰减和模型评估
- 附带多个命令行演示脚本，便于单独验证检测逻辑

## 界面预览

|          手势 2          |          手势 5          |
| :--------------------: | :--------------------: |
| ![手势 2 识别效果](截图/1.png) | ![手势 5 识别效果](截图/2.png) |

---

## 技术架构

```mermaid
flowchart LR
    A[图片 / 视频 / 摄像头] --> B[OpenCV 读取与预处理]
    B --> C[MediaPipe Hands<br/>21 个手部关键点]
    C --> D[凸包 + 关键点距离规则<br/>numberr.py]
    D --> E[手势类别 0~5]
    E --> F[PyQt5 界面显示<br/>关键点 / 结果 / FPS]

    G[sign_mnist CSV 数据集] --> H[CNN 训练<br/>train.py]
    H --> I[best_model.h5 / final_model.h5]
```

- **前端界面**：PyQt5，窗口尺寸 1200×900
- **手部检测**：MediaPipe Hands，`max_num_hands=2`
- **手势判断**：基于凸包与指尖距离的几何规则，输出 `0~5`
- **CNN 训练**：TensorFlow / Keras，输入为 `28×28` 灰度图，输出 25 类 ASL 字母

---

## 快速开始

### 环境要求

- Python **3.8**（推荐，仓库内的离线依赖包主要适配 Windows + Python 3.8）
- Windows 10/11
- 摄像头（仅实时识别模式需要）
- GPU 与 CUDA（可选，用于加速训练）

### 安装依赖

```bash
git clone <your-repository-url> GestureRecognition
cd GestureRecognition

python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# 或使用 Git Bash
source .venv/Scripts/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

仓库中的 `mylib/` 目录也保存了部分离线安装包，可按需要使用 `pip install mylib\<包名>.whl` 安装。

### 启动图形界面

```bash
cd UI_rec
python runMain.py
```

> 请从 `UI_rec` 目录启动：程序会使用相对路径读取 `./Font/楷体_GB2312.ttf` 和 `models/cnn_model.h5`。
>
> `runMain.py` 特意在 PyQt5 之前导入 MediaPipe，用于规避两者 DLL 加载顺序冲突导致的初始化失败。

启动后：

1. 点击 **图片** 选择本地图片进行识别
2. 点击 **摄像头** 开启实时识别
3. 点击 **视频** 选择本地视频文件
4. 在右侧面板查看手势结果、手部数量、FPS 和参数值
5. 使用置信度 / IoU 滑块调整显示阈值

---

## 命令行演示

以下脚本可直接在项目根目录运行，按屏幕提示按 `q` 或 `Esc` 退出：

```bash
python handTracking.py   # 摄像头手部关键点与 FPS
python numberr.py        # 基于凸包的数字手势识别
python Cameradet.py      # 摄像头数字手势识别
python VideoDet.py       # 视频文件手势识别
python JPGDet.py         # 单张图片手势识别
```

脚本中的输入路径是硬编码的，可按实际情况修改：

- `Cameradet.py`：`cv2.VideoCapture(0)` 表示默认摄像头
- `VideoDet.py`：`./UI_rec/img_test/GesDet.mp4`
- `JPGDet.py`：`./UI_rec/img_test/ges7.jpeg`，结果写入 `save/`

---

## 模型训练

`train.py` 使用 ASL Sign MNIST 数据集训练 25 类手语字母分类器：

```bash
python train.py
```

训练配置：

- 数据：`sign_mnist_train.csv`、`sign_mnist_test.csv`
- 输入：`28×28×1` 归一化灰度图
- 网络：4 个卷积块 + 全连接层 + Dropout + BatchNormalization
- 增强：旋转、缩放、平移、剪切
- 回调：`ReduceLROnPlateau`、`EarlyStopping`、`ModelCheckpoint`
- 输出：`models/best_model.h5`、`models/final_model.h5`、`UI_rec/models/cnn_model.h5`
- 评估：测试准确率、混淆矩阵、分类报告

**运行前请注意**：`train.py` 中使用了写死的绝对路径，例如：

```python
train_data_dir = 'D:/GestureRecognition/sign_mnist_train.csv'
test_data_dir = 'D:/GestureRecognition/sign_mnist_test.csv'
ui_model_path = 'D:/GestureRecognition/UI_rec/models/cnn_model.h5'
```

请将它们改为当前项目中的实际路径，否则训练脚本会提示找不到数据。

---

## 项目结构

```text
GestureRecognition/
├── UI_rec/
│   ├── runMain.py               # GUI 程序入口
│   ├── SignRecognition.py       # 摄像头 / 视频 / 图片识别逻辑
│   ├── SignRecognition_UI.py    # 界面代码
│   ├── SignRecognition_UI.ui    # Qt Designer 界面文件
│   ├── numberr.py               # 手势规则判断
│   ├── models/cnn_model.h5      # GUI 使用的模型文件
│   ├── Font/                    # 界面字体
│   ├── images_test/             # 界面图标资源
│   └── img_test/                # 测试图片与视频
├── models/                      # 训练输出模型
├── train.py                     # CNN 训练脚本
├── handTracking.py              # MediaPipe 关键点演示
├── Cameradet.py                 # 摄像头识别演示
├── VideoDet.py                  # 视频识别演示
├── JPGDet.py                    # 图片识别演示
├── numberr.py                   # 根目录版本的手势规则
├── sign_mnist_train.csv         # 训练集
├── sign_mnist_test.csv          # 测试集
├── requirements.txt             # 依赖列表
└── README.md                    # 项目说明
```

---

## 实现说明与已知限制

- 当前 GUI 的数字识别主要依赖 `numberr.py` 中的凸包和关键点距离规则，输出范围为 `0~5`。
- `train.py` 可独立训练 ASL 字母 CNN 模型，但界面中的 `_get_hand_prediction()` 目前是占位实现，返回随机标签和置信度，尚未接入真实 CNN 推理。
- MediaPipe 镜像画面可能导致左右手标签反转，代码中已加入相应的显示修正逻辑。
- `venv/`、`.venv/`、`__pycache__/`、`save/` 和生成的模型文件属于本地环境或运行产物，建议不要提交到仓库。

## 许可证

MIT License
