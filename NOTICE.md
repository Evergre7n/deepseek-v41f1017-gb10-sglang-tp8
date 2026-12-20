# deepseek-v41f1017-gb10-sglang-tp8 · Banthropic 1.0

Copyright (c) 2026 Richard0571

权利人将本仓库原创的部署手册、环境示例、启动及运维脚本和内存哨兵按 **Banthropic 1.0** 授权。保留 Richard0571、suwen 和 Evergreen長青 的原有署名。第三方启动器、推理引擎、镜像、模型权重及引用的上游内容仍适用各自的条款。

分发时，请连同原有署名和版权声明，随附一份完整的[中文](LICENSE.zh-CN.txt)或[英文](LICENSE)许可。此前已按 MIT 授出的权利继续有效。

The rights holders license the original deployment guide, environment examples, startup and operations scripts and memory guard in this repository under **Banthropic 1.0**. Retain the existing credits to Richard0571, suwen and Evergreen長青. Third-party launchers, engines, images, model weights and upstream material retain their own terms.

When distributing covered material, include the complete [English](LICENSE) or [Chinese](LICENSE.zh-CN.txt) text with the existing credits and copyright notices. Previously granted MIT rights remain in effect.

---

# 第三方归属

本手册描述的运行时主要来自：

- [knapcio/DeepSeek-V4.1-Flash-4x-DGX-Spark-TP4](https://github.com/knapcio/DeepSeek-V4.1-Flash-4x-DGX-Spark-TP4) v2.2 `e9ec61d2`
- [MiaAI-Lab/DeepSeek-v4.1-Flash-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-v4.1-Flash-DGX-Sparks)（启动器族上游）
- [sgl-project/sglang](https://github.com/sgl-project/sglang) / `lmsysorg/sglang:dev-dsv41`

`scripts/suwen_fixes.py` 只在 import 时打补丁，不修改上游 git 树里的源文件（`apply-suwen-fixes.sh` 会改你 checkout 里的 `adapter/sitecustomize.py` 与 `.env.tp4`）。

历史 vLLM 路径曾引用 [tonyd2wild/DeepSeek-V4.1-Flash-vLLM-DGX-Spark](https://github.com/tonyd2wild/DeepSeek-V4.1-Flash-vLLM-DGX-Spark) 与 [josephdrose/joe-spark-patches](https://github.com/josephdrose/joe-spark-patches)。那些文件已不在默认树里。
