# 多频时序信号去噪与频域特征分析

## 项目说明

本项目为个人自主学习实践，使用 Python 完成多频带噪信号的生成、频谱分析、数字滤波、特征提取、状态识别、时频分析以及真实录音验证。

## 主要内容

1. 生成包含 50 Hz 和 120 Hz 成分的带噪信号；
2. 使用 FFT 分析信号频谱并识别主频；
3. 使用 4 阶 Butterworth 带通滤波器保留 40–160 Hz 有效频段；
4. 对比滤波前后的时域和频域结果；
5. 提取 RMS、峰值、主频、有效频带能量占比和 SNR；
6. 构建 50 Hz、70 Hz、90 Hz 三种状态并完成主频识别；
7. 使用 STFT 展示频率随时间变化；
8. 通过电脑扬声器播放 440 Hz、660 Hz、880 Hz 测试音，并使用手机录音进行真实音频验证。

## 主要结果

- 主频 50 Hz 和次频 120 Hz 均能被准确识别；
- 滤波后 SNR 由约 0.27 dB 提高到约 6.72 dB；
- 有效频带能量占比由约 0.64 提高到约 0.995；
- 50 Hz、70 Hz、90 Hz 三种状态的主频均被准确识别；
- STFT 图能够显示主频由 50 Hz 逐步变化到 70 Hz 和 90 Hz；
- 实际录音中的 440 Hz、660 Hz 和 880 Hz 均被准确识别。

## 使用工具

- Python
- NumPy
- SciPy
- Matplotlib
- pandas
- Google Colab

## 文件结构

```text
python信号处理项目
├── README.md
├── signal_analysis.ipynb
├── signal_analysis_results.zip
└── results
    ├── 01_noisy_time_signal.png
    ├── 02_noisy_frequency_spectrum.png
    ├── 03_time_domain_filtering_comparison.png
    ├── 04_frequency_spectrum_filtering_comparison.png
    ├── 05_signal_features.csv
    ├── 06_three_state_features.csv
    ├── 06_three_state_frequency_spectra.png
    ├── 07_dominant_frequency_trend.png
    ├── 07_real_recording_frequency_results.csv
    ├── 08_stft_time_frequency_analysis.png
    ├── 08_stft_time_frequency_analysis_final.png
    ├── 09_three_frequency_test_audio.wav
    ├── 10_real_recording_waveform.png
    ├── 11_real_recording_frequency_spectra.png
    ├── real_recording.m4a
    └── real_recording.wav
```

## 运行方法

1. 使用 Google Colab 或 Jupyter Notebook 打开 `signal_analysis.ipynb`；
2. 按顺序运行全部代码单元；
3. 查看生成的时域图、频谱图、特征表和时频图；
4. 真实录音分析前，需要将录音文件上传到当前运行环境。

## 项目性质

- 类型：个人自主实践
- 完成时间：2026.07
- 说明：本项目不属于校级科研立项或竞赛项目。
