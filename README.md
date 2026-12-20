<div align="center">

# Hi, I'm RedSC1 👋

🪐 兴趣驱动的独立开发者，主要写天文历算、历法、占星与传统术数相关的软件和开源项目。  
*An interest-driven independent developer building software and open-source libraries for astronomical computation, calendars, astrology, and traditional Chinese metaphysics.*

很多项目都起源于一个很简单的问题：现有工具不够顺手，或者我想知道它底层到底是怎么算的，于是就自己（~~AI~~）写了一套。

💻 **C++ · C · Rust · Dart · TypeScript · Python · WebAssembly**

📚 [**API 文档 / Docs**](https://docs.redsc1.com) · 🌐 [**个人网站 / Website**](https://www.redsc1.com) · 🛠️ [**在线工具 / Tools**](https://tools.redsc1.com) · 📦 [**全部仓库 / Repositories**](https://github.com/RedSC1?tab=repositories)

<sub>按兴趣维护，Bug 反馈欢迎发邮件或提 Issue。 / Maintained as a hobby project — bug reports via email or issues are welcome.</sub>

</div>

---

## 🪐 核心引擎与语言绑定 / Core Engine & Language Bindings

统一中英文 API 文档站已上线：[**docs.redsc1.com**](https://docs.redsc1.com)（[English](https://docs.redsc1.com/en/)）。

| 项目 / Project | 技术栈 / Stack | 简介 / Description | 文档 / Docs |
| --- | --- | --- | --- |
| [**Taiyin Ephemeris**](https://github.com/RedSC1/taiyin-ephemeris) | `C++11` `C ABI` `MPL-2.0` | 可嵌入的高性能天文历算内核：JPL SPK / OPM2（全量 DE441 覆盖约 −13,200～17,191 年）、视位置、天象、日月食、月掩、恒星、中国历法、占星及可选八字/紫微扩展。<br>*Embeddable C++ astronomy engine with JPL SPK/OPM2, observations, events, eclipses, fixed stars, Chinese calendars, astrology, and optional BaZi/Ziwei modules.* | [中文](https://docs.redsc1.com/taiyin/) · [EN](https://docs.redsc1.com/en/taiyin/) |
| [**RustEph**](https://github.com/RedSC1/rust-eph) | `Rust` [`rust-eph`](https://crates.io/crates/rust-eph) [Mixed licenses](https://github.com/RedSC1/rust-eph/blob/main/NOTICE.md) | 原生 Rust 高精度星历引擎：内置半解析系列（含 12 颗内置卫星与 4 个物理中心）、显式 JPL SPK / OPM2 加载、天象日月食、恒星与占星计算（不含中国历法/八字/紫微）。<br>*Native Rust ephemeris engine (`rust-eph`): built-in analytical series (with 12 satellites & 4 physical centers), explicit JPL SPK/OPM2 loading, events, eclipses, fixed stars, and astrology (no Chinese calendar/BaZi/Ziwei).* | [中文](https://docs.redsc1.com/rusteph/) · [EN](https://docs.redsc1.com/en/rusteph/) |
| [**py-ephemeris**](https://github.com/RedSC1/py-ephemeris) | `Python` `MPL-2.0` | Taiyin 官方 Python 绑定（内置 DE442 OPM2 与轻星表，含 `py-ephemeris-bazi` / `py-ephemeris-ziwei` 扩展包）。<br>*Official Python bindings for Taiyin with bundled DE442 OPM2 data and optional BaZi/Ziwei packages.* | [中文](https://docs.redsc1.com/py-ephemeris/) · [EN](https://docs.redsc1.com/en/py-ephemeris/) |
| [**js-ephemeris**](https://github.com/RedSC1/js-ephemeris) | `TypeScript` `WASM` `MPL-2.0` | Taiyin 官方 JS/TS WebAssembly 绑定，支持浏览器与 Node.js（含 `js-bazi` / `js-ziwei`）。<br>*Official JavaScript/TypeScript WebAssembly bindings for browsers and Node.js, with optional BaZi/Ziwei packages.* | [中文](https://docs.redsc1.com/js-ephemeris/) · [EN](https://docs.redsc1.com/en/js-ephemeris/) |
| [**dart-ephemeris**](https://github.com/RedSC1/dart-ephemeris) | `Dart` `FFI` `MPL-2.0` | Taiyin 官方 Dart 绑定，支持 Native FFI 与 Web（含 `bazi` / `ziwei` / `ephemeris_data`）。<br>*Official Dart bindings for Taiyin supporting Native FFI and Web, with optional BaZi/Ziwei and data packages.* | [中文](https://docs.redsc1.com/dart-ephemeris/) · [EN](https://docs.redsc1.com/en/dart-ephemeris/) |

## ⚡ 无依赖轻量库与嵌入式 / Zero-Dependency Lite & Embedded

| 项目 / Project | 技术栈 / Stack | 简介 / Description |
| --- | --- | --- |
| [**JS Ephemeris Lite**](https://github.com/RedSC1/js-ephemeris-lite) | `JS / TS` `MPL-2.0` | 浏览器与 Node.js 无依赖天文、历法与传统术数工具集（含 BaZi / Ziwei / Huangli / Star Catalog，−6000～10000 年）。<br>*Zero-dependency astronomy, calendar, and Chinese metaphysics toolkit for browsers and Node.js (−6000 to 10000).* |
| [**Dart Ephemeris Lite**](https://github.com/RedSC1/dart-ephemeris-lite) | `Dart` `MPL-2.0` | 纯 Dart 天文与历法库，支持 Dart VM、Flutter 与 Web，无运行时依赖（−6000～10000 年）。<br>*Pure Dart astronomy and calendar library for VM, Flutter, and Web with no runtime dependencies (−6000 to 10000).* |
| [**Dart Asteroid Ephemeris Lite**](https://github.com/RedSC1/dart-asteroid-ephemeris-lite) | `Dart` `MPL-2.0` | 面向 Dart 与 Flutter 的轻量小行星及半人马小行星星历。<br>*Lightweight asteroid and centaur ephemerides for Dart and Flutter.* |
| [**BaZi Core**](https://github.com/RedSC1/bazi_core) | `Dart` `MPL-2.0` | 基于 Ephemeris Lite 的纯 Dart 八字排盘库（四柱、十神、神煞、刑冲合害、大运与出生时间反查，−6000～10000 年）。<br>*Pure Dart BaZi chart engine with pillars, Ten Gods, Shen Sha, luck cycles, and reverse lookup (−6000 to 10000).* |
| [**Ziwei Core**](https://github.com/RedSC1/ziwei_core) | `Dart` `MPL-2.0` | 可配置的纯 Dart 紫微斗数排盘与运限引擎（−6000～10000 年；无生日起盘不受范围限制）。<br>*Configurable pure Dart Ziwei Doushu chart and timeline engine (−6000 to 10000; birthless casting unrestricted).* |
| [**solar-fast**](https://github.com/RedSC1/solar-fast) | `C99` `Embedded` | 面向 ESP32 与嵌入式设备的快速太阳/月球星历与中国历法库。<br>*Fast C99 solar/lunar ephemeris and Chinese calendar library for ESP32 and embedded systems.* |
| [**solar-fast-handheld**](https://github.com/RedSC1/solar-fast-handheld) | `C` `ESP32-S3` | 基于 `solar-fast` 的 ESP32-S3 掌机界面与模拟器（天文、农历、干支与术数）。<br>*ESP32-S3 handheld UI and simulator for `solar-fast`: astronomy, lunisolar calendar, Ganzhi, and divination.* |

## 📱 应用 / Applications

| 项目 / Project | 技术栈 / Stack | 简介 / Description |
| --- | --- | --- |
| [**OpenDestiny Web**](https://github.com/RedSC1/opendestiny-web) | `React` `TS` [Mixed licenses](https://github.com/RedSC1/opendestiny-web/blob/main/LICENSING.md) | 本地优先在线排盘与历法工具站：八字、紫微（−6000～10000 年）、塔罗、万年历与气朔，支持简繁中文与 JSON 导入导出 · [**在线使用 / Live**](https://tools.redsc1.com)<br>*Local-first web app for BaZi, Ziwei, tarot, and Chinese calendars with local storage and JSON import/export.* |
| [**OpenDestiny Flutter**](https://github.com/RedSC1/opendestiny-flutter) | `Flutter` `MIT` | 跨平台排盘应用，包含紫微斗数与八字功能（基于早期版本的 `ziwei_core` / `bazi_core`，支持天文年 −4712～9999 年）。<br>*Cross-platform Flutter app for BaZi and Ziwei Doushu charts (built on earlier versions of `ziwei_core` / `bazi_core`, astronomical years −4712 to 9999).* |

## 🧭 早期作品 / Early Works

> 仅维护 Bug 修复，不再主动添加新功能。 / *Maintenance-only (bug fixes as needed; no active new feature development).*

| 项目 / Project | 技术栈 / Stack | 简介 / Description |
| --- | --- | --- |
| [**Chinese Lunar Almanac**](https://github.com/RedSC1/chinese_lunar_almanac) | `Dart` `MIT` `待重写` | 纯 Dart 实现的中国传统黄历库。<br>*Traditional Chinese almanac library for Dart.* |
| [**SXWNL SPA Dart**](https://github.com/RedSC1/sxwnl_spa_dart) | `Dart` `MIT` | 农历、节气、干支与真太阳时移植库。<br>*Dart port for Chinese calendars, solar terms, Ganzhi, and apparent solar time.* |

## 🧪 已废弃实验 / Archived Experiments

<details>
<summary>展开查看已废弃的实验仓库 / Expand archived experimental repositories</summary>

| 项目 / Project | 状态 / Status | 简介 / Description |
| --- | --- | --- |
| [**Taiyin Ephemeris — Semi-Analytic**](https://github.com/RedSC1/taiyin-ephemeris-semi-analytic) | `Python` `Apache-2.0` `已废弃` | 早期半解析算法实验仓库（−3000～+3000 年），已废弃。<br>*Archived early semi-analytic ephemeris experiment for Python (−3000 to +3000).* |
| [**LunaEph**](https://github.com/RedSC1/lunaeph) | `Python` `Apache-2.0` `已废弃` | 纯 Python 占星星历实验（−3000～+3000 年），已废弃。**⚠️ 警告：此仓库完全由 AI 自动生成，存在大量 Bug 和未经验证的近似，请不要使用。**<br>*Archived experimental pure-Python astrology ephemeris. **Warning: fully AI-generated with known bugs and unvalidated approximations. Do not use.*** |

</details>
