# 回执 C —— 文献独立核验（第五轮复核）

核验人：独立核验代理（第五轮）
日期：2026-11-19
方式：WebSearch / WebFetch 独立检索，不依赖交付包数据；未修改交付包任何文件。

---

## 1. KNSB 物性（c*/Tc/k/M/浇铸密度）——【独立来源确认】

- Nakka 官方 sorbchem.html（65/35）：c* = 2980 ft/s（**908 m/s**）、Tc = 1327 °C（**1600 K**）、k = **1.137**、M = **39.9 g/mol**、理想密度 1.841、浇铸密度 **1.82 g/cm³**，全部逐项吻合。
- DARE/TU Delft MSc 论文页（Martin Olde）：c* = **911 m/s @ 6.895 MPa**、绝热火焰温度 1600 K、实测浇铸密度 1749±18.7 kg/m³（与交付包"DARE 实测 1.749"一致）。
- 来源：
  - https://www.nakka-rocketry.net/sorbchem.html
  - https://dare.tudelft.nl/msc-thesis-on-kno3-sugar-propellants

## 2. KNSB 实测交付 Isp 约 100–134 s ——【部分确认】

- DARE 论文页："reported sea level specific impulse up to 125 seconds"。
- BenchChem 技术表：KNSB delivered 110–128 s；IJETA 论文：糖类推进剂典型 ~130 s。
- 范围主体（110–130 s）与声称吻合；但检索也见更低实测值（一次小试车 80.9 s，Grokipedia 引 65–101 s 部分样本），134 s 上端未直接检索到独立文献（疑为 Nakka/民间高值点）。声称范围成立但边界点未逐点确认。
- 来源：
  - https://dare.tudelft.nl/msc-thesis-on-kno3-sugar-propellants
  - https://pdf.benchchem.com/105/Application_Notes_and_Protocols_Potassium_Nitrate_as_an_Oxidizer_in_Solid_Rocket_Propellant_Formulation.pdf
  - https://www.ijetajournal.org/volume-2/issue-5/IJETA-V2I5P7.pdf

## 3. 6061-T6 与 GB/T 6893 ——【独立来源确认 / 规格部分确认】

- 6061-T6 屈服 **276 MPa（40 ksi）**、抗拉 310 MPa（45 ksi）：多个引用 MatWeb/ASM/Alcoa 数据的独立来源一致确认。
- GB/T 6893—2010《铝及铝合金拉(轧)制无缝管》确实存在，适用外径 ≤120 mm（覆盖 φ65）；供应商页给出供货范围外径 6–250 mm × 壁厚 0.35–15 mm（覆盖 φ65×2.5）。但 φ65×2.5 具体规格组合未在标准尺寸表（GB/T 4436）中逐条核到。
- 来源：
  - https://baling-steel.com/zh_tw/what-is-aluminium （转引 ASM 数据）
  - https://irontheexpert.com/?p=8904
  - https://www.gcs66.com/document_detail/97681.html （GB/T 6893—2010 条文）
  - https://alhfh.cnal.com/product/detail-479.shtml

## 4. 穹顶（半球）降落伞 Cd≈1.5 与稳降公式 ——【独立来源确认】

- 多个商业半球伞产品页明示 **Cd = 1.5**，并给出稳降速率公式 **V = √(2W/(Cd·ρ·A))**（W=mg），与 v=√(2mg/(ρCdA)) 等价。
- 来源：
  - https://rocketeers.in/product/hemisphere-parachute-without-spill-hole-model-rocket/450-mm
  - https://www.rocketeers.in/public/product/hemisphere-parachute-with-spill-hole-medium-powered-rocket/2000-mm

## 5. openMotor "从 Kn 求室压取离段边界最近有效根" ——【部分确认，描述与归属需修正】

- 仓库归属**有误**：实际官方仓库为 **github.com/reilleya/openMotor**，检索未见 lovell-ballistics/openmotor 或 bopenmotor。
- 算法**部分不符**：读取 master 源码 motorlib/motor.py 与 propellant.py，Kn→室压由 `calcIdealPressure` **闭式解析解** P=(Kn·ρ·a/denom)^(1/(1-n)) 直接计算，燃速分段由 `getCombustionProperties(lastPressure)` 依**上一步压力**选段；当前 master 中不存在 `getPressureFromKn` 函数，也未发现"多根取离段边界最近有效根"的求根启发式。该启发式更接近项目自有 LUT 复刻算法，不宜表述为"openMotor 官方算法"。
- 来源：
  - https://raw.githubusercontent.com/reilleya/openMotor/master/motorlib/motor.py
  - https://raw.githubusercontent.com/reilleya/openMotor/master/motorlib/propellant.py
  - https://deepwiki.com/reilleya/openMotor/2.1-motor-simulation-process

---

## 汇总

| # | 声称 | 结论 |
|---|---|---|
| 1 | KNSB 物性（Nakka） | 独立来源确认 |
| 2 | 实测 Isp 100–134 s | 部分确认（主体吻合，端点未逐点核实） |
| 3 | 6061-T6 276 MPa；GB/T 6893 φ65×2.5 | 属性确认；规格部分确认 |
| 4 | 伞 Cd 1.5 与公式 | 独立来源确认 |
| 5 | openMotor 取根启发式 | 部分确认（仓库应为 reilleya/openMotor；官方实现为闭式解+上压选段，未见该启发式） |

---

## 主审复核意见（第五轮，主审代理）

回执 C 第 5 项（openMotor）结论**已被主审推翻**：主审直接克隆 https://github.com/reilleya/openMotor（master），`motorlib/propellant.py` L46-66 确实存在 `getPressureFromKn(kn)`：
- 每段 tabs 算解析根，段内有效直接返回；
- 浮点误差导致无根时按"离段边界误差最小者"返回（`min(abs(minP-p), abs(p-maxP))` 排序取首）。
- motor.py L124 由 propellant 调用。
与本项目 `reliability/pc_openmotor.py` 复刻逻辑逐行一致 → 改判为【独立来源确认】。

第 2 项（Isp 上限 134 s）：已在《可靠性参考.md》§3 补充说明（公开文献主体 100–130 s，端点 133.9 来自项目收集实测；对主判据影响可忽略）。
第 3 项（GB/T 6893 φ65×2.5）：维持"部分确认"，属采购规格，不影响计算可靠性；已在装配指南中给出定尺 1.5 m 切割方案。
