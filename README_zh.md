# moon_sfx

[English](README.md) | 简体中文

[![CI](https://github.com/zmjknn/moon_sfx/actions/workflows/ci.yml/badge.svg)](https://github.com/zmjknn/moon_sfx/actions/workflows/ci.yml)
[![moonc](https://img.shields.io/badge/moonc-%3E%3D1.0.0--rc1-purple.svg)](https://www.moonbitlang.com)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-63%20passed-brightgreen.svg)](https://github.com/zmjknn/moon_sfx)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero-success.svg)](moon.mod)

`moon_sfx` 是一个 **100% 纯 [MoonBit](https://www.moonbitlang.com) 原生实现、零外部依赖** 的过程化音频合成器、8-bit 复古游戏音效生成器与 Microsoft RIFF WAVE 二进制编解码引擎。

项目面向 WebAssembly 网页游戏、跨平台独立游戏、UI 交互反馈以及无外部素材音频（Asset-less Game Audio）场景，提供从纯数学波形振荡、包络调制、DSP 滤波、SFXR 复古音效、Chowning 2-Operator FM 合成、MML 音序编排、多音轨立体声混音到标准 `.wav` 双向编解码及自包含 HTML5 试听工作台的完整工具链。

---

## 核心架构与功能模块

### 1. 基础波形振荡器（`oscillator.mbt`）
- **5 种基础波形**：`Sine`（正弦波）、`Square(duty)`（可变占空比方波/PWM）、`Sawtooth`（锯齿波）、`Triangle`（三角波）、`Noise`（基于确定性 Xorshift32 伪随机数生成器的白噪声）。
- **连续音调渲染（`render_tone`）**：支持任意频率、时长、音量与采样率的精确相位连续渲染。

### 2. 高精度 4 段式 ADSR 包络调制（`envelope.mbt`）
- **4 阶段建模**：`Attack` / `Decay` / `Sustain` / `Release`，自动确保非负时长与幅度合法性。
- **双过渡曲线**：支持 `Linear`（线性）与 `Exponential`（指数/符合人耳响度感知的平方衰减）。
- **内置常用包络预设**：`ADSR::percussive`、`ADSR::pad`、`ADSR::organ`。

### 3. 过程化 SFXR 复古游戏音效引擎（`sfxr.mbt`）
完整覆盖经典 `sfxr` 核心合成链路，并提供类型安全与边界防护增强：
- **核心调制特性**：频率滑动与二次加速度滑移（`freq_slide`, `freq_delta_slide`）、LFO 颤音（`vibrato_speed`, `vibrato_depth`）、音高阶跃突变（`change_amount`, `change_time`）、周期重复（`repeat_speed`）、1024 采样环形延迟线 Phaser 扫相（`phaser_offset`, `phaser_sweep`），以及基于双二阶数字 IIR 的动态低通/高通滤波扫频（`lpf_cutoff`, `lpf_sweep`, `hpf_cutoff`, `hpf_sweep`）。
- **8 大预设音效**：`laser`（激光）、`jump`（跳跃）、`explosion`（爆炸）、`coin`（金币）、`hit`（受击）、`powerup`（强化）、`blip`（菜单点选）、`burst`（周期连发脉冲）。
- **变异与随机生成**：支持 `mutate(amount, seed)` 可复现微调变异与 `randomize(seed)` 随机探索音效。

### 4. DSP 数字信号处理效果管线（`dsp.mbt`）
- **双二阶 IIR 滤波器（`BiquadFilter`）**：基于 Robert Bristow-Johnson Audio EQ Cookbook 公式，支持 `LowPass`、`HighPass` 与 `BandPass`，可调截止频率与共振 $Q$ 值，并支持渲染期内动态更新系数。
- **效果器管线**：三次多项式软饱和过载失真（`apply_overdrive`）、带反馈回声延迟（`apply_echo`）、Lo-Fi 位深量化与降采样（`apply_bitcrush`）。

### 5. FM 调频合成与 MML 音序器（`fm.mbt`, `sequencer.mbt`, `mml.mbt`）
- **2-Operator Chowning FM 合成**：支持静态调制与调制指数指数衰减的动态 FM 合成（`render_fm_tone`, `render_fm_dynamic`），内置 `fm_electric_piano`、`fm_bell`、`fm_brass`、`fm_slap_bass` 4 组经典芯片风音色预设。
- **12 平均律音序器**：以 $A_4 = 440\text{ Hz}$ 标准实现 $C_0$–$B_8$ 精确频率映射，内置 `Score::victory_fanfare()` 与 `Score::arpeggio_c_major()`。
- **MML 音乐宏语言编译器**：支持 `T<bpm>`、`O<octave>`、`>`、`<`、`L<length>`、`V<volume>`、升降号 `#`/`+`/`-`、休止符 `R`/`P`、全音符至 32 分音符（`1`/`2`/`4`/`8`/`16`/`32`）以及附点音符（`.`，如 `C4.`、`R8.`）。

### 6. 立体声空间混音、WAV 双向编解码与 HTML5 试听工作台（`types.mbt`, `mixer.mbt`, `wav.mbt`, `export.mbt`）
- **立体声声相与混音（`Mixer`）**：采用等功率声相法则（Constant-Power Panning Law）及极值硬声道隔离，提供多音轨起始延时调度、音量/声相/静音控制与主线防破音软限幅（`soft_limit`），`AudioBuffer` 还提供 `fade_in` / `fade_out` 淡入淡出防截断爆音工具。
- **RIFF WAVE 二进制编解码**：原生打包与解析 16-bit 有符号 / 8-bit 无符号单双声道 PCM `.wav` 字节流；解码器支持标准偶数边界块对齐（Word Alignment）、任意顺序的 `'fmt '` / `'data'` 子块扫描与多声道均匀下混。
- **Web 集成**：内置 RFC 4648 Base64 Data URI 编码（`to_data_uri`）及自包含单文件 HTML5 交互式试听工作台（`generate_html_playground`），支持在浏览器中**直接试听与一键下载 `.wav` 文件**。

---

## 快速开始

### 安装

通过 `moon add` 添加依赖：

```bash
moon add zmjknn/moon_sfx
```

或在 `moon.mod` 的 `import` 块中声明：

```moonbit
import {
  "zmjknn/moon_sfx@0.1.4",
}
```

### 使用示例

#### 1. 生成标准激光音效 WAV 字节流

在 `moon.pkg` 中引入包别名：
```moonbit
import {
  "zmjknn/moon_sfx" @sfx,
}
```

在 `main.mbt` 中调用：
```moonbit
fn main {
  let wav_bytes = @sfx.play_laser_wav(42U)
  println("Generated laser WAV: \{wav_bytes.length()} bytes")
}
```

#### 2. 自定义波形、包络与效果管线

```moonbit
fn make_synth_note() -> @sfx.AudioBuffer {
  let tone = @sfx.render_tone(@sfx.Waveform::Square(0.5), 440.0, 0.5, 44100, 0.8)
  tone.apply_adsr(@sfx.ADSR::percussive(0.4), @sfx.Curve::Exponential)
  tone.apply_filter(@sfx.FilterType::LowPass, 1200.0, 1.0)
  tone.apply_echo(0.05, 0.4, 0.5)
  tone.fade_out(0.02)
  tone
}
```

#### 3. 一行 MML 编译导出 WAV / Data URI

```moonbit
fn create_mml_clip() -> Bytes {
  @sfx.play_mml_wav(
    "T140 O4 C8. E16 G8 > C4",
    @sfx.Waveform::Square(0.5),
    @sfx.ADSR::organ(),
    44100,
  )
}
```

---

## 核心 API 速查表

| 模块 | 主要类型 / 函数 | 说明 |
| :--- | :--- | :--- |
| **核心缓冲** | `AudioBuffer::{new, with_silence, fade_in, fade_out, normalize, soft_limit, mix, to_stereo, to_data_uri}` | 单声道浮点 PCM 缓冲、防爆音淡入淡出、限幅混音与 Data URI |
| **立体声缓冲** | `StereoBuffer::{new, from_channels, from_mono, normalize, to_data_uri}` | 双声道立体声缓冲与等功率声相输出 |
| **波形振荡** | `Waveform::{Sine, Square(Double), Sawtooth, Triangle, Noise}`, `render_tone`, `Rng::new` | 基础数学波形渲染与确定性噪声 |
| **包络调制** | `ADSR::{new, percussive, pad, organ, gain_at}`, `Curve::{Linear, Exponential}`, `apply_adsr` | 4 段 ADSR 包络建模与曲线调制 |
| **SFXR 引擎** | `SfxParams::{default, laser, jump, explosion, coin, hit, powerup, blip, burst, mutate, randomize, synthesize}` | 过程化复古音效生成、变异与完整参数设置 |
| **DSP 滤波** | `BiquadFilter::{new, update_cutoff, process}`, `FilterType`, `apply_filter`, `apply_overdrive`, `apply_echo`, `apply_bitcrush` | 双二阶 IIR 滤波与失真/回声/降采样效果 |
| **FM 合成** | `render_fm_tone`, `render_fm_dynamic`, `fm_electric_piano`, `fm_bell`, `fm_brass`, `fm_slap_bass` | 2-Operator 调频合成与芯片风音色预设 |
| **音序与 MML** | `Score::{new, add, length, arpeggio_c_major, victory_fanfare}`, `Duration`, `Note`, `render_score`, `parse_mml`, `render_mml`, `play_mml_wav` | 12 平均律音序、32 分与附点时值、MML 解析与编译 |
| **多轨混音** | `Mixer::{new, add_track, set_master_volume, duration, render_mono, render_stereo}`, `Track::{new, set_mute}` | 多音轨延时调度、独立音量/声相/静音与母带软限幅 |
| **WAV 与工具** | `encode_wav_16bit`, `encode_wav_8bit`, `encode_wav_stereo_16bit`, `inspect_wav`, `decode_wav`, `decode_wav_stereo`, `to_base64`, `play_*_wav`, `generate_html_playground` | RIFF WAVE 双向编解码、头部检查、一键预设导出与 HTML5 工作台 |

---

## 运行 CLI 示例与跨平台验证

运行内置的 9 项全流程命令行演示程序：

```bash
moon run cmd/main
```

运行全部单元测试与多后端交叉编译检查（基于 `moonc >= 1.0.0-rc1` 验证，CI 已覆盖 `wasm`、`wasm-gc`、`js` 与 `native`）：

```bash
moon check --target all
moon test --target wasm
moon test --target wasm-gc
moon test --target js
moon test --target native
```

实测结果：
```text
Total tests: 63, passed: 63, failed: 0.
```

---

## 参考与开源致谢

- Tomas Pettersson，[*sfxr*](https://github.com/grimfang4/sfxr) 原作者（Public Domain）
- Chris McCormick，[*jsfxr*](https://github.com/chr15m/jsfxr)（Apache-2.0）
- Robert Bristow-Johnson，*Cookbook formulae for audio equalizer biquad filter coefficients*
- Microsoft Corporation & IBM，*Multimedia Programming Interface and Data Specifications 1.0 (RIFF WAVE)*

## 开源许可证

采用 [Apache License 2.0](LICENSE) 协议开源。
