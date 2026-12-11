<p align="center">
  <img src="https://img.shields.io/badge/version-V1.0.2-blue?style=flat-square" alt="version">
  <img src="https://img.shields.io/badge/status-WIP-orange?style=flat-square" alt="status">
  <img src="https://img.shields.io/badge/type-3D%20Print%20%2B%20PCB-green?style=flat-square" alt="type">
  <img src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square" alt="license">
</p>

# 记忆管理局 · 软盘容器（BUG人容器）V1.0.2

> 加入存储功能的软盘流麻——可以写点 BUG 放进去了（划掉）

> 谁不想在去拷文件的时候，掏出神奇记管周边狠狠展示厨力～

[![Bilibili 装配演示](https://img.shields.io/badge/Bilibili-装配演示-00A1D6?style=flat-square&logo=bilibili&logoColor=white)](https://www.bilibili.com/video/BV11QCAzjEoy/)

---

## 目录

- [简介](#简介)
- [效果演示](#效果演示)
- [物料清单](#物料清单)
- [工具推荐](#工具推荐)
- [复刻步骤](#复刻步骤)
- [文件说明](#文件说明)
- [注意事项](#注意事项)
- [致谢](#致谢)
- [开源协议](#开源协议)

---

## 简介

记忆管理局周边

加入了存储功能的软盘流麻

可以写点BUG放进去了（划掉）

谁不想在去拷文件的时候掏出神奇记管周边狠狠展示厨力~



---

## 效果演示

装配过程与成品效果见 B 站视频：

**[我做出了记忆管理局的软盘！BUG人容器](https://www.bilibili.com/video/BV11QCAzjEoy/)**


---

## 物料清单

### 3D 打印件

| 零件 | 对应文件 | 说明 |
|---|---|---|
| 上盖 | `3D文件/软盘正面壳.STL` | 软盘正面外观 |
| 墙 | `3D文件/墙2.0 .STL` | 中间侧墙 |
| 下盖 | `3D文件/反面.STL` | 软盘背面 |
| 划片 | `3D文件/划片3.STL` | 本版为固定式，需粘接 |
| 圆盘 | `3D文件/圆盘.STL` | 软盘盘片造型 |
| 散件 | `3D文件/散件2.STL` | 圆盘下片、封口方块 |

### 耗材

| 材料 | 用途 |
|---|---|
| 橙色流麻油 | 决定你打了多少bug人 |
| UV 紫外胶 | 封层、局部粘接 |

### 电子

| 物料 | 说明 |
|---|---|
| PCB 工程 | `PCB/BUG人容器.zip` |
| 贴片 BOM | `PCB/BOM_Board2_PCB2_2026-12-11.xlsx` |
| 元件 | 按 PCB BOM 贴装 |

---

## 工具推荐

| 工具 | 用途 |
|---|---|
| 紫外灯 | UV 胶固化 |
| 锡膏 | QFN/贴片焊接 |
| 加热台 / 热风枪 | 回流焊 |
| 镊子 | 贴片、装配 |
| 洗板水 | 焊接后清洗 |

> **⚠️ 重要提醒：**
>
> **有 QFN 封装！有 QFN 封装！**
> **有 QFN 封装！有 QFN 封装！**
> **有 QFN 封装！有 QFN 封装！**
>
> 不推荐使用电烙铁，建议锡膏 + 加热台/热风枪回流焊。

> 推荐开钢网。

---

## 复刻步骤

1. **3D 打印外壳**
   透明件打印参数可参考 MakerWorld 上的透明 PLA / PETG方案 。
2. **打印并贴装 PCB**
   焊接元件；其中**晶振及其两颗电容可以选择性不贴**，不影响基本功能。
3. **装配外壳**
   这一步直接决定会不会漏液，宁可多刷，然后用手电筒检测是否有没有胶水的地方
4. **按实际装配参数调整划片**
   装配完成后，用真实的壳体尺寸修改划片源文件（`划片3.SLDPRT`），再导出 STL 打印。
5. **粘上划片**
   V1.0.2 尚未做可滑动结构，先用胶粘固定。

---

## 文件说明

```text
BUG人容器/
├── README.md
├── LICENSE
├── .gitignore
├── 3D文件/                          # 3D 打印文件
│   ├── 软盘正面壳.STL               # 上盖
│   ├── 墙2.0 .STL                   # 墙
│   ├── 反面.STL                     # 下盖
│   ├── 划片3.STL                    # 划片
│   ├── 圆盘.STL                     # 圆盘
│   ├── 散件2.STL                    # 散件（圆盘下片、封口方块）
│   └── 划片3.SLDPRT                 # 划片源文件（SolidWorks）
└── PCB/                             # 电路板文件
    ├── BUG人容器.zip                 # PCB 工程文件
    └── BOM_Board2_PCB2_2026-12-11.xlsx   # 贴片 BOM
```

---

## 注意事项

- **漏液风险**：树脂胶装配质量决定最终是否漏液，建议先在废件上练习。
- **透明件打印**：层高、温度、速度都会影响透明度，参数需要根据打印机实际调试。
- **划片固定**：本版划片不能滑动，先粘死；等滑片结构完善后再替换。
- **QFN 焊接**：我至今不知道如何使用电烙铁焊QNF（

---

## 致谢

- 灵感来源：**记忆管理局**
- 透明打印参数参考：MakerWorld 社区
- 装配演示：B 站视频 [BV11QCAzjEoy](https://www.bilibili.com/video/BV11QCAzjEoy/)


---

## 开源协议

本项目采用 **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh)** 协议：

- **署名（BY）**：转载、修改、再发布时请注明原作者与本项目链接。
- **非商业（NC）**：不得用于商业目的（包括售卖成品、批量代打印等）。
- **相同方式共享（SA）**：修改后的作品须以相同协议发布。

完整法律文本见仓库中的 [LICENSE](LICENSE) 文件。

---
很多功能还没有实现

比如可以滑动的划片，底下的可以拨动的方块，高速存储，或者可以打开换卡的上盖......

后续还会继续优化

给个星星吧~
求三连关注~

 **因为热爱，所以开源！**

>如果需要solidworks源文件，请使用B站联系我（

> 本来写了个 txt，用 AI 美化成了 md，实在是懒得搓 md 了（这里应该有一个可爱的颜文字表情包）
