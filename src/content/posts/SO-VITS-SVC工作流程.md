---
title: SO-VITS-SVC工作流程
published: 2026-11-12
updated: 2026-12-25
description: 记录SO-VITS-SVC流程
cover: cover/C5.webp
category:
- Study
tags:
- AI
draft: false
---
部分内容取自bilibili@羽毛布团  
SO-VITS-SVC工作流程：0、事前准备；1、预处理（重采样、确定编码器、确定f0预测器）；2、训练（主模型训练、扩散模型训练）；3、推理    
# 0.0 事前准备
租机平台：Autodl  
使用软件：sovits4.1-stable  
参考项目仓库：https://github.com/svc-develop-team/so-vits-svc  
参考视频：https://www.bilibili.com/video/BV1So4y1g7He/  
参考文档：https://www.yuque.com/kisspielengniaoniao/dp89hz/vh4vfw4s743rdx3q
## 编码器确定
默认vec768l12（推荐），个人试过whipser，感觉咬字没有显著提升（最可能的原因是素材时长太少了）
vec256l9: ContentVec(256Layer9)，旧版本叫v1，So-VITS-SVC 4.0的基础版本，暂不支持扩散模型(不推荐)  
vec768l12: 特征输入更换为ContentVec的第12层Transformer输出，更还原音色，支持响度嵌入(768特有口胡)  
hubertsoft: So-VITS-SVC 3.0使用的编码器，咬字更为准确，但可能存在音色泄露问题(一个模型只训练一声音应该能很好地避免这个问题(?)  
whipser: 咬字更为准确，但是音色还原度不如vec，更吃配置。注意这个编码器需求单个训练数据的长度需要小于30s  
cnhubertlarge：hubertsoft的优化与更支持中文版本
## f0预测器确定
rmvpe（推荐）：crepe的完全上位替
crepe: 抗噪能力最强，但预处理速度很慢(数据集嘈杂推荐使用)  
pm: 预处理速度快，但抗噪能力较弱  
dio: 原来预处理使用的f0预测器  
harvest: 有一定抗噪能力，预处理显存占用友好(显存小推荐使用)  
fcpe: 性能需求低，速度快，效果还不错
## 速查代码
```bash
cd /root/autodl-tmp/workdir/so-vits-svc #目录
python train.py -c configs/config.json -m 44k #训练
python train.py -c configs/config.json -m 44k -l logs/44k/G_20000.pth #续训
tensorboard --logdir logs/44k --port 6006 --bind_all  #看曲线
python inference_main.py -m "logs/44k/G_40000.pth" -c "configs/config.json" \
  -n "test.wav" -t 0 -s Hotaru -k 100 #推理
python diffusion/diffusion.py -c configs/diffusion.yaml #独立扩散（4.0）
```
# 1.0 人声提取与音频切分
部分教程使用UVR5或Spleeter进行人声提取，可做为备选方案  
参考1：https://blog.csdn.net/c858845275/article/details/145998322  
参考2：https://zhuanlan.zhihu.com/p/630115251
## 1.1 人声提取方案1：MSST-WebUI 
人声提取工具MSST-WebUI(目前MSST项目已停止维护，且镜像自带脚本选择的模型较老)，项目地址：https://github.com/SUC-DriverOld/MSST-WebUI  
工作流模型：1、big_beta5e.ckpt；2、model_mel_band_roformer_karaoke_aufr33_viperx_sdr_10.1956.ckpt；3、dereverb_mel_band_roformer_less_aggressive_anvuew_sdr_18.8o5o.ckpt  
## 1.2 人声提取方案2：Pymss Studio（推荐）
人声分离模型：model_bs_roformer_ep_317_sdr_12.9755（追求切的干净）；big_beta5e.ckpt（追求较高Fullness） ；becruily_deux.ckpt（追求最高Fullness）
和声分离模型：bs_roformer_karaoke_anvuew（追求人声 SDR）；mel_band_roformer_karaoke_becruily.ckpt（追求人声Fullness与Bleedless）
去混响模型：dereverb_bs_roformer_anvuew_sdr_22.5050（混响去除干净，高保真立体声）； dereverb_mel_band_roformer_mono_anvuew（去混响的能力更强，音质上限可能稍低）   
降噪模型（可选，不建议使用）：denoise_mel_band_roformer_aufr33_sdr_27.9959   
本项目选取：becruily_deux.ckpt + mel_band_roformer_karaoke_becruily.ckpt + dereverb_bs_roformer_anvuew_sdr_22.5050.ckpt
## 1.3 音频切分方案1：Auto Slicer
使用官方自带auto_slicer.py，或下载切片工具audio-slicer，一般情况下只需调整其中的Minimum Interval，歌唱素材可以调整至100甚至50  
音频切片至5～15s，音量调整至-9～-6dB（如果你使用 Whisper-ppg 声音编码器进行训练，所有的切片长度必须小于30s）
项目地址：https://github.com/ZFTurbo/Music-Source-Separation-Training +  https://github.com/flutydeer/audio-slicer 以下是使用代码： 
```bash
import os
from auto_slicer import AutoSlicer
input_dir = r"源声位置"
output_root = r"切片位置"
os.makedirs(output_root, exist_ok=True)
slicer = AutoSlicer()
wav_files = [
    f for f in os.listdir(input_dir)
    if f.lower().endswith(".wav") and os.path.isfile(os.path.join(input_dir, f))
]
print(f"共发现 {len(wav_files)} 个 wav 文件")
for idx, filename in enumerate(wav_files, 1):
    song_name = os.path.splitext(filename)[0]
    song_output_dir = os.path.join(output_root, song_name)
    os.makedirs(song_output_dir, exist_ok=True)
    print(f"[{idx}/{len(wav_files)}] 正在处理: {filename}")
    slicer.auto_slice(
        filename=filename,
        input_dir=input_dir,
        output_dir=song_output_dir,
        max_sec=25
    )
    slicer.merge_short(
        song_output_dir,
        max_sec=25,
        min_sec=5
    )
print("ok")
```
## 1.4 音频切分方案2：Adobe Audition（推荐）
直接用Audition自己修，既能控制时长，也避免完整句子被切断 

# 2.0 配置文件修改
文件地址： \so-vits-svc\configs\  
## 2.1 主模型配置
all_in_mem/cache_all_data：启用可以较大的提升训练速度,内存容量低需要关闭  
epochs：总最大训练轮数  
batch_size：单次训练加载到 GPU 的数据量，调整到低于显存容量的大小即可，默认值6，内存够可选12  
learning_rat：学习率，和batch_size同步，默认为0.0001  
fp16_run：混合精度（4090 可开 true，提速 30～40%，但引入不稳定）  
half_type：半精度类型，默认fp16，40 系可改 bf16（更稳）  
lr_decay：每 epoch 的 lr 乘数  
use_sr：是否训练浅扩散分支  
eval_interval：每隔多少步保存模型，会自动清除老模型。默认800steps保存一次，配合keep_ckpt参数设置    
keep_ckpts：一共需要保存多少个模型，默认3，0为保留所有  
log_interval：每个多少步输出一次训练日志  
loss：损失值，越低越好，一般在28左右  
warmup_epochs：预热轮数，此时学习率不会衰减  
seed：模型初始化种子，如果训练效果不理想，可以换一个种子重新训练  
speech_encoder：内容编码器，改了要换预训练底模  
vocoder_name: 选择一种声码器，默认为nsf-hifigan 
## 2.2 扩散模型配置
batch_size：单次训练加载到 GPU 的数据量，调整到低于显存容量的大小即可；块数 ÷ batch 必须 > 1  
timesteps: 扩散模型总步数，默认为 1000  
k_step_max : 训练时可仅训练k_step_max步扩散以节约训练时间，注意，该值必须小于timesteps，0 为训练整个扩散模型  
decay_step：默认20000，每 N 步 lr × gamma  
gamma：0.5，每次衰减的乘数  
amp_dtype：fp16，40 系可 bf16  
cache_all_data：true，全部缓存
duration：训练时音频切片时长，可根据显存大小调整，该值必须小于训练集内音频的最短时间   

# 3.0 训练
## 3.1 重采样
手动响度匹配：使用Adobe Audition，在“编辑 > 转换采样类型”中，将采样率设为 44100Hz，质量（Quality）滑块拉到最高，并勾选“前置/后置滤波器”以防止混叠噪声。完成后，再使用它的“匹配响度”功能将音量统一到安全水平，避免爆音。
注意：若手动进行了响度匹配，则在重采样步骤加入以下代码：  
--skip_loudnorm 
## 3.2 训练关键指标
loss/g/mel：梅尔频谱重建损失；直接反映音色、频谱包络、泛音、声音细节重建效果；一般训练起点在40～50，17～14为相当像，更低为过拟合  
loss/g/kl：KL散度损失；衡量后验编码器提取的潜在分布与先验分布之间的差异，约束内容/音色潜在空间的对齐与稳定；通常先快速下降后低位稳定于0.5～1.0（出现负数也是正常情况）   
loss/g/fm：特征匹配损失；判别器中间层提取的“真实音频特征”和“生成音频特征”之间的 L1 距离    
loss/g/f0（lf0）：基频/音高损失：生成或重建的F0（音高曲线）与真实F0之间的误差；越低说明音高/旋律拟合越准，跑调越少  
loss/g/total：生成器总损失；生成器的综合优化目标，通常综合 Mel、KL、F0、对抗/特征匹配等加权项；总体应下降，允许阶段性震荡  
loss/d/total：判别器总损失；判别器区分“真实音频”和“生成音频”的对抗损失；反映 GAN 对抗是否平衡；一般1.8～2.4之间  
## 3.3 声码器微调
参考微调教程:https://www.bilibili.com/video/BV1s94y177Qu  
导出后的模型位于SingingVocoders/output_model目录下，模型名称默认为 model，可直接下载。使用时替换\so-vits-svc\pretrain\nsf_hifigan下的model文件  

# 4.0 推理
使用webui进行推理，也可以进行训练，不过用笔记本会多两个编码器  
运行后会生成两条链接，一条是本地端口6006，通过自定义服务访问或者通过ssh隧道访问(强烈建议通过ssh隧道，关于如何使用请看 BV1oh4y1n7Nv )  
另一条是公共端口，可以直接在其他电脑上打开，貌似只能用于推理（注意：推理前把目标音频的人声wav放置于文件夹raw下）
## 4.1 代码（命令行）
```bash
python inference_main.py \
  -m "logs/44k/G_40000.pth" \
  -c "configs/config.json" \
  -n "test.wav" \
  -t 0 \
  -s Hotaru \
  -k 100
```
| 参数 | 意义 |
| --- | --- |
| `-m` | 模型路径 |
| `-c` | config 路径，必须与训练时一致 |
| `-n` | 输入文件名，相对 `raw/` 目录 |
| `-t` | 变调，半音数。0 不变，12 升八度 |
| `-s` | 说话人名，必须与 config 里 `spk` 的 key 完全一致（大小写敏感） |
| `-k` | 浅扩散步数，0 = 关闭，100 = 满 |
| `-f0p` | f0 预测器：`pm` / `dio` / `harvest` / `crepe` / `rmvpe` |
| `-ns` | noise_scale |
| `-sd` | 切片阈值 dB |
## 4.2 Webui下关键参数
| 项 | 默认 | 本次调整 | 作用 |
| --- | --- | --- | --- |
| f0 预测器 | pm | rmvpe | 必须与预处理一致，见 9.1 |
| 自动 f0 预测 | 关 | 关 | 勾了会跑调（实测） |
| 变调 | 0 | 0 | 升调会推出训练音域 |
| 浅扩散步数 | 一 | 100 |  |
| noise_scale | 0.4 | 0.4 → 0.25 → 0.33 | 太低杀瞬态，太高发糊 |
| 交叉淡入长度 | 1 | 0.4（从 1 改） | 电音元凶，见 9.2 |
| 丢弃头尾比例 | 0.75 | 保持 0.75 | 改动会吞字/断句 |
| 二次编码 | 关 | 关 | 玄学，默认关 |
| 响度包络融合 | 0 | 0 | 音量忽大忽小时可试 0.3 |
| 动态声线融合 | 关 | 关 | 需手动混音轨 |
| NSF_HIFIGAN 增强 | 关 | 关 | 对训好的模型有反效果 |
| NSF 增强音域 | 0 | 12 | 治高音爆音的唯一有效参数 |
| 切片阈值 | -50 | -50 |  |
| 聚类混合比 | 0 | 0 | 单说话人没有聚类模型 |

# 5.0 可能错误
训练时报错cuda：Cuda版本过新  
报错代码torch.OutofMemoryError: CUDA out of memory：显存不够，调低num process或降低配置中的batchsize  
选择fo预测器时卡进度（进度无法到100%）：不要并行运算  