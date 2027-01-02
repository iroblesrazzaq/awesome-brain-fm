# Awesome Brain Foundation Models

Foundation models pretrained on recordings of brain activity: EEG, MEG, iEEG/ECoG, spiking and calcium imaging, fMRI, and fNIRS. Generated from the [Brain FM Digest](https://iroblesrazzaq.github.io/brain-fm-digest/), which tracks every brain-FM paper on arXiv (benchmarks, surveys and post-training work too). This list keeps only papers that introduce a new model.

**290 models.** Newest first within each year. Updated automatically from the digest; to add or remove a paper, open an issue.

## Contents

- [EEG](#eeg) (149)
- [MEG](#meg) (6)
- [iEEG / ECoG / sEEG](#ieeg--ecog--seeg) (15)
- [Spiking & Calcium Imaging](#spiking--calcium-imaging) (34)
- [fMRI](#fmri) (59)
- [fNIRS](#fnirs) (2)
- [Multimodal (2+ brain modalities)](#multimodal-2-brain-modalities) (25)

## EEG

The EEG list is also kept, hand-curated with venues, at [awesome-eeg-fm](https://github.com/iroblesrazzaq/awesome-eeg-fm). [Browse all EEG papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/eeg/).

### 2026

- **vNeuro: Foundation for EEG Vision Models**  
  [paper](https://arxiv.org/abs/2612.46051) · *Zihang Wang et al.* · arXiv 2026  
  A framework that repurposes a frozen, video-pretrained V-JEPA encoder for EEG analysis via a trainable time-frequency adapter.

- **Beyond Scaling: How Architecture, Training Dynamics, and Readout Shape EEG Foundation Models**  
  [paper](https://arxiv.org/abs/2612.42653) · *Jeet Bandhu Lahiri et al.* · arXiv 2026  
  A systematic study of EEG foundation model design choices that results in Chiku, a family of compact encoders outperforming larger models on clinical tasks.

- **An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center**  
  [paper](https://arxiv.org/abs/2612.38557) · *Maximilian Kalcher et al.* · arXiv 2026 · [code](unknown)  
  A generic hierarchical transformer pretrained on 250,000 hours of single-site clinical EEG using a joint-embedding predictive architecture.

- **BioSerenity-H1: Pretraining EEG Foundation Models with Entropy-Based Deep Clustering**  
  [paper](https://arxiv.org/abs/2612.37439) · *Antoine Honoré et al.* · arXiv 2026  
  A family of EEG foundation models that enhances masked log-spectrum reconstruction with an entropy-based deep clustering regularizer to optimize the embedding space structure.

- **Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining**  
  [paper](https://arxiv.org/abs/2612.31108) · *Honglin Li et al.* · arXiv 2026  
  Introduces OpView, a multi-view EEG foundation model using operator preconditioning to map raw signals into specialized observation spaces before pretraining.

- **CHORD: A State-Space EEG Foundation Model with Low-Rank Cross-Channel Coupling**  
  [paper](https://arxiv.org/abs/2612.26484) · *Ah-Yeong Jeong and Heung-Il Suk* · arXiv 2026 · [code](https://github.com/ku-milab/CHORD)  
  An EEG foundation model using a state-space backbone with a low-rank coupling mechanism to efficiently model cross-channel interactions.

- **NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions**  
  [paper](https://arxiv.org/abs/2612.23873) · *Hyunwoo Seo et al.* · arXiv 2026 · [code](https://github.com/NERVE-2026/NERVE)  
  A noise- and variability-robust EEG foundation model utilizing a neural tokenizer and electrode-cortical-routing transformer to handle signal acquisition challenges.

- **MIND-EEG: Scaling EEG Foundation Models with 800k Hours of Heterogeneous Data**  
  [paper](https://arxiv.org/abs/2612.24072) · *Zhige Chen et al.* · arXiv 2026 · [code](mind.eeg.fm)  
  A topography-aware EEG foundation model pretrained on 800,000 hours of heterogeneous data to demonstrate the benefits of scaling both data and model capacity.

- **SpikeEEGNet: Spike-Driven Masked Autoencoder for Efficient EEG Modeling**  
  [paper](https://arxiv.org/abs/2611.39745) · *Yongchang Gao et al.* · arXiv 2026  
  A biologically inspired SNN framework using a spike-driven masked autoencoder for energy-efficient EEG representation learning.

- **EEG-Video-R1: Do Spatio-Temporal Grounding and Reasoning in Video-LLMs Transfer to Brain Signals?**  
  [paper](https://arxiv.org/abs/2611.38342) · *Negin Baghbanzadeh et al.* · arXiv 2026 · [code](unknown)  
  Adapts a pre-trained Video-LLM to EEG by rendering brain signals as multi-view videos and using reasoning self-training and RL.

- **EEGJev: A System One Decision Model and Benchmark for Multi-Task EEG Question Answering**  
  [paper](https://arxiv.org/abs/2611.32100) · *Dengzhe Hou and Kazunori D. Yamada* · arXiv 2026 · [code](https://github.com/EEGJev/EEGJev)  
  A question-guided EEG decision model and benchmark designed to evaluate multi-task decoding and question-following capabilities.

- **EEG-World: Context-Conditioned Dynamics of the Watching Brain**  
  [paper](https://arxiv.org/abs/2611.32825) · *Junxiang Zhang et al.* · arXiv 2026  
  A recurrent world model that forecasts individual EEG band-power dynamics by conditioning on both preceding neural activity and audiovisual stimuli.

- **EEG-Jev: A Unified Single-Pass Decision Model for EEG**  
  [paper](https://arxiv.org/abs/2611.31875) · *Zhifei Zhu et al.* · arXiv 2026 · [code](https://neuroimglab.github.io/EEG-Jev/)  
  A unified single-pass decision model for EEG that handles classification, binary propositions, and ordered ratings without autoregressive generation.

- **SleepXA: Composing Pretrained Neural and Cardiac Foundation Models for Sleep Representation Learning**  
  [paper](https://arxiv.org/abs/2611.29364) · *Xiaoyu Chen et al.* · arXiv 2026  
  A framework that composes independently pretrained EEG and ECG foundation models using synchronized PSG data to learn versatile sleep representations.

- **PhyMind: Physics-Informed Masked Autoencoding for EEG Foundation Models**  
  [paper](https://arxiv.org/abs/2611.28856) · *A Adith* · arXiv 2026 · [code](https://github.com/PhyMind/PhyMind)  
  A physics-informed masked autoencoder for EEG that replaces the standard free-form decoder with a differentiable biophysical forward model to improve spectral representations.

- **Mind World Models: Joint Learning of Motor EEG Representations and Action-Conditioned World Dynamics**  
  [paper](https://arxiv.org/abs/2611.27029) · *Weikang Qiu et al.* · arXiv 2026  
  A framework that learns motor EEG representations by treating EEG as a latent action to predict future egocentric visual states.

- **LingSante-Pulse: Unified Physiological Pretraining through Random-Feature Prediction and Cross-Modal Alignment**  
  [paper](https://arxiv.org/abs/2611.27206) · *Linxiao Yang et al.* · arXiv 2026 · [code](https://github.com/inclusionAI/LingSante-Pulse)  
  A unified physiological representation framework using random-feature prediction and cross-modal alignment to learn reusable features across EEG, ECG, PPG, and EMG.

- **ScaleBrain: A Scale-Consistent Framework for EEG Foundation Models**  
  [paper](https://arxiv.org/abs/2611.14035) · *Minyu Zhou et al.* · arXiv 2026  
  A scale-consistent pre-training framework for EEG foundation models that aligns multi-scale tokenization with scale-specific reconstruction objectives.

- **CABrain: A Correlation-Aware Brain Foundation Model for EEG Decoding**  
  [paper](https://arxiv.org/abs/2611.11782) · *SuGil Choi et al.* · arXiv 2026  
  A transformer-based EEG foundation model employing GCN-based conditional positional encoding and adaptive masking to capture inter-channel correlations.

- **PhysioWave-T: Token-Efficient Wavelet Foundation Models for Biosignals**  
  [paper](https://arxiv.org/abs/2611.08969) · *Yanlong Chen et al.* · arXiv 2026 · [code](https://github.com/ForeverBlue816/PhysioWave)  
  A token-efficient wavelet foundation model family for EEG, ECG, and sEMG that uses dynamic scale folding and route-specific front ends to handle diverse acquisition setups.

- **LaBraM at Scale: Scaling Data and Models for EEG Pretraining**  
  [paper](https://arxiv.org/abs/2611.03165) · *Jun-Yu Pan et al.* · arXiv 2026 · [code](https://github.com/LaBraM)  
  A systematic scaling study of the LaBraM EEG foundation model, expanding data up to 79,910 hours and model capacity up to 1.97 billion parameters.

- **NOMAD-EEG: Native Omni-Montage Adaptive Diffusion**  
  [paper](https://arxiv.org/abs/2610.35246) · *Abdulkader Helwan et al.* · arXiv 2026  
  A montage- and length-agnostic generative EEG foundation model using diffusion, state-space layers, and 3D coordinate-based attention.

- **BrainCodes: A Lightweight EEG Foundation Model over Discrete Neural Codes**  
  [paper](https://arxiv.org/abs/2610.29320) · *Kleanthis Avramidis et al.* · arXiv 2026 · [code](https://github.com/unknown)  
  A lightweight EEG foundation model utilizing discrete neural codes and an oscillation-injection objective to maintain spatial and spectral sensitivity.

- **HyBRA-EEG: Hyperbolic Global-Local Brain-Region Aggregation for Self-Supervised EEG Representation Learning**  
  [paper](https://arxiv.org/abs/2610.16589) · *Xin Liu et al.* · arXiv 2026  
  A self-supervised EEG framework that maps heterogeneous channel observations into a fixed regional token space using hyperbolic geometry.

- **Multimodal LLMs Can Learn to Read Brain Signals: A Vision--Language Model for Unified Multi-Task EEG Decoding**  
  [paper](https://arxiv.org/abs/2610.09355) · *Parastoo Azizeddin et al.* · arXiv 2026  
  BraVista adapts general-domain vision-language models to EEG decoding by representing multichannel signals as structured STFT images.

- **SPERA: Spherical Prior EEG Foundation Model with Geometry- and Frequency-Aware Latent Prediction**  
  [paper](https://arxiv.org/abs/2610.10571) · *Minsu Kim et al.* · arXiv 2026 · [code](https://github.com/sees4321/SPERA_EEG)  
  A JEPA-based EEG foundation model using a Legendre-polynomial spherical prior and relational spectral regularization to handle diverse electrode geometries and frequency components.

- **Lightweight Semantic EEG Foundation Model for Frozen Cross-Disorder Transfer**  
  [paper](https://arxiv.org/abs/2610.05503) · *Rita Huan-Ting Peng and Nhat Bui* · arXiv 2026  
  A lightweight CNN-Transformer EEG foundation model that achieves competitive cross-disorder transfer performance using a frozen-encoder protocol.

- **NeuroDyn-EEG: An Interpretable Pre-trained Model for EEG Based on Neural Dynamics**  
  [paper](https://arxiv.org/abs/2609.36773) · *Yi Cui et al.* · arXiv 2026 · [code](https://github.com/Gnosis-Neurodynamics/NeuroDyn-EEG)  
  An interpretable EEG pre-trained model that maps scalp signals to anatomically indexed neural mass model parameters using simulation-based inversion.

- **NeurDuo-EEG: A Long-Sequence EEG Foundation Model with Persistent State and Explicit Memory**  
  [paper](https://arxiv.org/abs/2609.38587) · *Yifan Wang et al.* · arXiv 2026 · [code](https://github.com/YifaNNW/NeurDuo-EEG)  
  A causal EEG foundation model featuring channel-resolved persistent memory and multi-timescale recurrent streams for long-sequence brain activity analysis.

- **BioLT: Streaming Biosignal Modeling**  
  [paper](https://arxiv.org/abs/2612.19056) · *Jinpei Han et al.* · arXiv 2026  
  A streaming decoder-only framework that transforms window-level biosignal features or foundation model embeddings into long-context causal trajectories for real-time prediction.

- **ERP-FM: A Foundation Model for Universal ERP Analysis**  
  [paper](https://arxiv.org/abs/2609.32796) · *Yihe Wang et al.* · arXiv 2026 · [code](https://github.com/DL4mHealth/ERP-FM)  
  The first foundation model specifically designed for Event-Related Potential (ERP) representation learning using a large-scale single-trial corpus.

- **Neural State Prediction: Obstructing Shortcut Learning in EEG Foundation Models**  
  [paper](https://arxiv.org/abs/2609.31167) · *Kieren Yu et al.* · arXiv 2026  
  A latent-predictive EEG foundation model that prevents shortcut learning by residualizing target identities and separating spatial-temporal context.

- **MAGE: Towards Generalizable Multi-timescale EEG Representations**  
  [paper](https://arxiv.org/abs/2611.09928) · *Tuan-Kiet Doan et al.* · arXiv 2026 · [code](MAGE repository)  
  A transformer-based EEG foundation model that dynamically integrates representations across multiple temporal scales to improve generalizability.

- **A Deep Neural Network for Predicting Continuous Human EEG Across the Auditory Pathway in Response to Sound**  
  [paper](https://arxiv.org/abs/2609.20595) · *Thomas J Stoll and Ross K Maddox* · arXiv 2026  
  A causal neural network foundation model that predicts high-sample-rate human EEG from binaural audio across subcortical and cortical timescales.

- **A Language-Guided Multimodal Foundation Model for Zero-Shot and Multi-Task Brain Signal Analysis**  
  [paper](https://arxiv.org/abs/2609.15740) · *Mingzhi Chen et al.* · arXiv 2026 · [code](https://github.com/mingzhi-c/metis-brain-signal-foundation-model)  
  METIS is a multimodal foundation model that aligns brain signals with natural language to enable zero-shot and multi-task analysis across diverse EEG and iEEG datasets.

- **MANAS-2: Constrained Reconstruction for EEG Foundation Models**  
  [paper](https://arxiv.org/abs/2609.13717) · *Arvasu Kulkarni et al.* · arXiv 2026  
  An EEG foundation model that uses a physics-motivated RMS-energy constraint on reconstructed waveforms to improve the spectral organization and transferability of latent representations.

- **Learning transferable human physiology from two million hours of sleep with SleepFM-2**  
  [paper](https://arxiv.org/abs/2609.06849) · *Rahul Thapa et al.* · arXiv 2026  
  A multimodal sleep foundation model pretrained on 2 million hours of PSG that transfers to diverse clinical tasks, subjective reports, and wearable sensors.

- **Taming foundation model with invariance-oriented pre-training for broad-spectrum EEG analysis across signal-level, brain-state, and brain-health tasks**  
  [paper](https://arxiv.org/abs/2608.24597) · *Yulong Dou et al.* · arXiv 2026  
  Introduces INCEPT, an invariance-oriented EEG foundation model that separates stable neural structures from nuisance variability for broad-spectrum analysis.

- **EEG-PRIME: Prototype-Aligned Representation Learning with Multi-Level Conditioning for EEG Decoding**  
  [paper](https://arxiv.org/abs/2608.13072) · *Shuailei Zhang et al.* · arXiv 2026 · [code](https://github.com/ZhangShuailei/EEG-PRIME)  
  A two-stage EEG foundation model utilizing multi-level conditioning and prototype-aligned instruction tuning for cross-dataset multi-task decoding.

- **Continuous-Latent Predictive Modeling with Semantic Alignment for EEG-Language Foundation Models**  
  [paper](https://arxiv.org/abs/2608.11656) · *Myeong-Ju Cho et al.* · arXiv 2026  
  A non-generative EEG-language foundation model that aligns continuous EEG representations with natural-language semantics via latent embedding prediction.

- **Understanding and Correcting Low-Frequency Bias in EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2608.01898) · *Junjie Yu et al.* · arXiv 2026  
  Introduces FAME, a frequency-balanced masked autoencoder that mitigates the inherent low-frequency bias in EEG foundation models by standardizing and equally weighting reconstruction losses across spectral bands.

- **STEAM: A Spatio-TEmporal Alignment Mixture-of-Experts Model with Hierarchical Pre-training for EEG Decoding**  
  [paper](https://arxiv.org/abs/2608.02070) · *Zhu Chen et al.* · arXiv 2026  
  STEAM introduces a hierarchical pre-training framework using a Spatio-Temporal Alignment Mixture-of-Experts (SSMoE) model to improve EEG decoding across diverse paradigms.

- **EEG-JEPA: Structured Latent Prediction for EEG Foundation Models**  
  [paper](https://arxiv.org/abs/2608.00114) · *Jinhao Li et al.* · arXiv 2026 · [code](https://github.com/SWF-hao/EEG-JEPA-official)  
  A structured latent-prediction framework for EEG foundation models that predicts contextual latent states instead of raw waveforms to learn more transferable representations.

- **S-CEReBrO: Breaking the Memory Barrier in Continuous EEG Monitoring**  
  [paper](https://arxiv.org/abs/2607.27913) · *Glenn Anta Bucagu et al.* · arXiv 2026 · [code](available)  
  A streaming EEG foundation model using windowed alternating attention to achieve constant memory footprint for continuous monitoring.

- **ZUNA1.1: A more flexible EEG foundation model for Denoising and Super-resolution**  
  [paper](https://arxiv.org/abs/2607.27308) · *Christopher Warner et al.* · arXiv 2026 · [code](https://github.com/ZUNA-EEG/ZUNA)  
  A 380M-parameter diffusion autoencoder for flexible EEG signal reconstruction across variable lengths and arbitrary channel configurations.

- **Neonatal Hypoxic-ischaemic Encephalopathy Classification from the EEG and HRV Signals Using a Conformer based Masked Autoencoder**  
  [paper](https://arxiv.org/abs/2607.23554) · *Shuwen Yu et al.* · arXiv 2026 · [code](https://github.com/syu-kylin/MAEConformer)  
  A self-supervised MAE framework using a Conformer backbone and multi-resolution spectral loss for EEG and HRV representation learning.

- **Multimodal Pretraining for Generalizable EEG Representation Learning**  
  [paper](https://arxiv.org/abs/2607.21384) · *Targol Bakhtiarvand et al.* · arXiv 2026  
  A multimodal EEG foundation model integrating raw signals, time-frequency data, and text for generalizable seizure detection.

- **MSBraM: A Multi-scale Self-supervised Brain Foundation Model for Hierarchical EEG Dynamics Learning**  
  [paper](https://arxiv.org/abs/2607.21402) · *Tao Zhou et al.* · arXiv 2026  
  A multi-scale self-supervised EEG foundation model that learns hierarchical representations using a multi-scale tokenizer and curriculum masking.

- **DiffEEG: A Self-Supervised Denoising Diffusion Model for Learning EEG seizure-related Representations**  
  [paper](https://arxiv.org/abs/2607.11578) · *Abdulkader Helwan et al.* · arXiv 2026  
  A self-supervised EEG foundation model using denoising diffusion pre-training and reinforcement learning for imbalanced seizure detection.

- **CoCoT-EEG: Contrastive-Pretrained Multiscale Convolutional Transformer for EEG Decoding**  
  [paper](https://arxiv.org/abs/2607.09543) · *Gabriel Mahuas et al.* · arXiv 2026  
  A contrastive-pretrained EEG foundation model utilizing a multiscale convolutional tokenizer to improve noise robustness and feature extraction.

- **STST-JEPA: Shallow-Target Spatio-Temporal Joint Embedding Prediction Architecture For EEG Self-Supervised Learning**  
  [paper](https://arxiv.org/abs/2607.06629) · *Roy Segal et al.* · arXiv 2026  
  A self-supervised EEG foundation model using a joint latent-prediction and signal-reconstruction objective to enable robust brain-age estimation and cross-task transfer.

- **Omni-Sleep: A Sleep Foundation Model via Hierarchical Contrastive Learning of CNS-ANS Dynamics**  
  [paper](https://arxiv.org/abs/2607.07720) · *Zhoujie Hou et al.* · arXiv 2026 · [code](https://github.com/AutoBrain-sleep/OmniSleep)  
  A multimodal sleep foundation model using CNS/ANS physiological priors and hierarchical contrastive learning to improve robustness and generalization.

- **B[FM]$^2$: Brain Foundation Model via Flow Matching with SplitUNet**  
  [paper](https://arxiv.org/abs/2606.20812) · *Jaedong Hwang et al.* · arXiv 2026 · [code](https://jd730.github.io/projects/BFM2)  
  A sample-efficient EEG foundation model using continuous-time flow matching and a factorized SplitUNet architecture to avoid signal discretization.

- **NeuroShield: A Device-Agnostic Foundation Model for EEG Authentication**  
  [paper](https://arxiv.org/abs/2606.20673) · *Matin Fallahi et al.* · arXiv 2026 · [code](https://github.com/NeuroShield-EEG/NeuroShield)  
  A device-agnostic foundation model for EEG authentication that handles variable channel layouts and signal durations via a dual-stage transformer.

- **Hypnos: Learning Generalisable Representations of Sleep Physiology via Next-Token Prediction**  
  [paper](https://arxiv.org/abs/2606.09605) · *Jonathan F. Carter and Lionel Tarassenko* · arXiv 2026 · [code](https://github.com/joncarter1/hypnos)  
  Hypnos is a multi-modal sleep foundation model that utilizes next-token prediction on RVQ-tokenized physiological signals to learn generalisable representations.

- **BandVQ: Band-Wise Vector-Quantized EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2605.24921) · *Jamiyan Sukhbaatar et al.* · arXiv 2026  
  A band-wise vector-quantized EEG foundation model that uses frequency-specific tokenizers and metadata conditioning to learn transferable representations.

- **Visualizing the Invisible: Generative Visual Grounding Empowers Universal EEG Understanding in MLLMs**  
  [paper](https://arxiv.org/abs/2605.18172) · *Jun-Yu Pan et al.* · arXiv 2026  
  A framework that translates EEG signals into discrete visual tokens using generative proxy images to leverage MLLM visual priors for universal EEG understanding.

- **PRiSE-EEG: A Prior-Guided Foundation Model with Depth-Stratified Experts for Cross-Paradigm EEG Representation Learning**  
  [paper](https://arxiv.org/abs/2605.18085) · *Wei Xiong et al.* · arXiv 2026  
  An EEG foundation model using CKA-calibrated depth-stratified experts and prior-guided continuous tokenization to optimize cross-paradigm representation learning.

- **DARE-EEG: A Foundation Model for Mining Dual-Aligned Representation of EEG**  
  [paper](https://arxiv.org/abs/2605.18298) · *Yang Shao et al.* · arXiv 2026 · [code](https://github.com/anonymous)  
  A self-supervised EEG foundation model that enforces mask-invariance through dual-aligned representation learning.

- **KAST-BAR: Knowledge-Anchored Semantically-Dynamic Topology Brain Autoregressive Modeling for Universal Neural Interpretation**  
  [paper](https://arxiv.org/abs/2605.13133) · *Haoning Wang et al.* · arXiv 2026 · [code](https://github.com/KAST-BAR/KAST-BAR)  
  An EEG foundation model that aligns multi-level brain topology with expert-level medical semantics via a dynamic query-based refinement mechanism.

- **TRACE: Temporal Routing with Autoregressive Cross-channel Experts for EEG Representation Learning**  
  [paper](https://arxiv.org/abs/2605.11380) · *Fan Ma et al.* · arXiv 2026  
  An autoregressive EEG foundation model using temporal routing MoE to preserve cross-channel coherence while adapting to non-stationary brain states.

- **CLEF: EEG Foundation Model for Learning Clinical Semantics**  
  [paper](https://arxiv.org/abs/2605.10817) · *Peng Cao et al.* · arXiv 2026  
  A long-context EEG foundation model that aligns full-session representations with clinical reports and EHR data to learn patient-level clinical semantics.

- **PanLUNA: An Efficient and Robust Query-Unified Multimodal Model for Edge Biosignal Intelligence**  
  [paper](https://arxiv.org/abs/2604.04297) · *Marija Zelic et al.* · arXiv 2026  
  A compact 5.4M-parameter pan-modal foundation model that unifies EEG, ECG, and PPG processing within a single shared encoder for efficient edge deployment.

- **LuMamba: Latent Unified Mamba for Electrode Topology-Invariant and Efficient EEG Modeling**  
  [paper](https://arxiv.org/abs/2603.19100) · *Danaé Broustail et al.* · arXiv 2026 · [code](https://github.com/pulp-bio/biofoundation)  
  A computationally efficient EEG foundation model combining topology-invariant channel unification with bidirectional Mamba blocks and a hybrid LeJEPA-reconstruction objective.

- **FEMBA on the Edge: Physiologically-Aware Pre-Training, Quantization, and Deployment of a Bidirectional Mamba EEG Foundation Model on an Ultra-low Power Microcontroller**  
  [paper](https://arxiv.org/abs/2603.26716) · *Anna Tegon et al.* · arXiv 2026 · [code](https://github.com/pulp-bio/BioFoundation)  
  A bidirectional Mamba-based EEG foundation model featuring physiologically-aware pre-training and 2-bit quantization for ultra-low-power MCU deployment.

- **SpecMoE: Spectral Mixture-of-Experts Foundation Model for Cross-Species EEG Decoding**  
  [paper](https://arxiv.org/abs/2603.16739) · *Davy Darankoum et al.* · arXiv 2026 · [code](https://github.com/TeraXj78/SpecMoE)  
  A spectral-anchored EEG foundation model utilizing Gaussian-smoothed STFT masking and a PSD-guided Mixture-of-Experts framework for cross-species decoding.

- **Laya: A LeJEPA Approach to EEG via Latent Prediction over Reconstruction**  
  [paper](https://arxiv.org/abs/2603.16281) · *Saarang Panchavati et al.* · arXiv 2026  
  Laya is the first EEG foundation model based on LeJEPA, replacing signal reconstruction with latent prediction to learn noise-resilient, semantically rich representations.

- **Standing on the Shoulders of Giants: Rethinking EEG Foundation Model Pretraining via Multi-Teacher Distillation**  
  [paper](https://arxiv.org/abs/2603.04478) · *Chenqi Li et al.* · arXiv 2026  
  A pretraining framework for EEG foundation models that distills knowledge from vision and time-series foundation models via a two-stage gating and distillation process.

- **PRISM: Exploring Heterogeneous Pretrained EEG Foundation Model Transfer to Clinical Differential Diagnosis**  
  [paper](https://arxiv.org/abs/2603.02268) · *Jeet Bandhu Lahiri et al.* · arXiv 2026 · [code](OSF link provided in paper)  
  Introduces PRISM, a masked autoencoder that demonstrates how targeted population diversity in pretraining improves clinical transferability and can substitute for massive data scale.

- **CAMEL-CLIP: Channel-aware Multimodal Electroencephalography-text Alignment for Generalizable Brain Foundation Models**  
  [paper](https://arxiv.org/abs/2603.13272) · *Hanseul Choi et al.* · arXiv 2026  
  A multimodal EEG-text foundation model that uses channel-attribute positional encoding and dual-level contrastive learning to overcome channel heterogeneity.

- **NeuroNarrator: A Generalist EEG-to-Text Foundation Model for Clinical Interpretation via Spectro-Spatial Grounding and Temporal State-Space Reasoning**  
  [paper](https://arxiv.org/abs/2603.16880) · *Guoan Wang et al.* · arXiv 2026  
  A generalist EEG-to-text foundation model that translates electrophysiological segments into clinically grounded narratives using spectro-spatial alignment and temporal state-space reasoning.

- **BrainRVQ: A High-Fidelity EEG Foundation Model via Dual-Domain Residual Quantization and Hierarchical Autoregression**  
  [paper](https://arxiv.org/abs/2602.16951) · *Mingzhe Cui et al.* · arXiv 2026 · [code](https://github.com/keqicmz/BrainRVQ)  
  A high-fidelity EEG foundation model using dual-domain residual quantization and hierarchical autoregressive pre-training to capture complex spectro-temporal neural dynamics.

- **sleep2vec: Unified Cross-Modal Alignment for Heterogeneous Nocturnal Biosignals**  
  [paper](https://arxiv.org/abs/2602.13857) · *Weixuan Yuan et al.* · arXiv 2026  
  A multimodal foundation model for nocturnal biosignals that uses metadata-aware contrastive alignment to handle heterogeneous sensor sets and missing modalities.

- **ZUNA: Flexible EEG Superresolution with Position-Aware Diffusion Autoencoders**  
  [paper](https://arxiv.org/abs/2602.18478) · *Christopher Warner et al.* · arXiv 2026 · [code](https://github.com/ZUNA-EEG/ZUNA)  
  A 380M-parameter diffusion autoencoder for flexible EEG channel infilling and superresolution using 4D rotary positional embeddings.

- **Neural Signals Generate Clinical Notes in the Wild**  
  [paper](https://arxiv.org/abs/2601.22197) · *Jathurshan Pradeepkumar et al.* · arXiv 2026  
  First clinical EEG-to-language foundation model generating multi-scale EEG reports from long-duration recordings

- **DeeperBrain: A Neuro-Grounded EEG Foundation Model Towards Universal BCI**  
  [paper](https://arxiv.org/abs/2601.06134) · *Jiquan Wang et al.* · arXiv 2026 · [code](https://github.com/DeeperBrain/DeeperBrain)  
  DeeperBrain is a neuro-grounded EEG foundation model that integrates biophysical inductive biases to achieve superior performance under frozen-probing protocols for universal BCI.

### 2025

- **Leveraging Foundational Models and Simple Fusion for Multi-modal Physiological Signal Analysis**  
  [paper](https://arxiv.org/abs/2512.15250) · *Youssef Ghallab et al.* · arXiv 2025  
  New EEG foundation model approach combining pre-trained CBraMod encoder with self-supervised ECG pretraining and simple concatenation fusion for emotion recognition.

- **EEG-DLite: Dataset Distillation for Efficient Large EEG Model Training**  
  [paper](https://arxiv.org/abs/2512.12210) · *Yuting Tang et al.* · arXiv 2025 · [code](https://github.com/t170815518/EEG-DLite)  
  EEG-DLite distills large EEG datasets to enable efficient foundation model training with only 5% of the data.

- **SAMBA: Toward an EEG Foundation Model via Differential Mamba and Coordinate-Driven Spatial Embedding**  
  [paper](https://arxiv.org/abs/2511.18571) · *Jiazhen Hong et al.* · arXiv 2025 · [code](https://github.com/Jiazhen-Hong/SAMBA)  
  SAMBA is a self-supervised learning framework with a Mamba-based U-shaped encoder-decoder architecture for long-sequence EEG modeling.

- **ManifoldFormer: Geometric Deep Learning for Neural Dynamics on Riemannian Manifolds**  
  [paper](https://arxiv.org/abs/2511.16828) · *Yihang Fu et al.* · arXiv 2025  
  ManifoldFormer introduces geometric deep learning to EEG foundation models by modeling neural signals on Riemannian manifolds, achieving 4.6-4.8% accuracy gains over state-of-the-art methods.

- **Learning the relative composition of EEG signals using pairwise relative shift pretraining**  
  [paper](https://arxiv.org/abs/2511.11940) · *Christopher Sandino et al.* · arXiv 2025  
  PARS pretraining predicts relative temporal shifts between EEG window pairs to capture long-range dependencies.

- **EEG-X: Toward Device-Agnostic and Noise-Robust Foundation Model for EEG**  
  [paper](https://arxiv.org/abs/2511.08861) · *Navid Mohammadi Foumani et al.* · arXiv 2025 · [code](https://github.com/Emotiv/EEG-X)  
  EEG-X is a foundation model for EEG that achieves state-of-the-art performance across diverse tasks and datasets through device-agnostic and noise-robust representation learning.

- **One Model for All: Universal Pre-training for EEG based Emotion Recognition across Heterogeneous Datasets and Paradigms**  
  [paper](https://arxiv.org/abs/2511.08444) · *Xiang Li et al.* · arXiv 2025  
  Universal pre-training framework for EEG emotion recognition across heterogeneous datasets using contrastive learning and adaptive architecture.

- **THD-BAR: Topology Hierarchical Derived Brain Autoregressive Modeling for EEG Generic Representations**  
  [paper](https://arxiv.org/abs/2511.13733) · *Wenchao Yang et al.* · arXiv 2025 · [code](https://github.com/thdbar/THD-BAR)  
  THD-BAR introduces a novel autoregressive framework for EEG that leverages a Brain Topology Hierarchy to capture multi-scale spatial and temporal dynamics.

- **Leveraging Generic Time Series Foundation Models for EEG Classification**  
  [paper](https://arxiv.org/abs/2510.27522) · *Théo Gnassounou et al.* · arXiv 2025  
  Generic time series foundation models can effectively transfer to EEG tasks without domain-specific pretraining.

- **LUNA: Efficient and Topology-Agnostic Foundation Model for EEG Signal Analysis**  
  [paper](https://arxiv.org/abs/2510.22257) · *Berkay Döner et al.* · arXiv 2025 · [code](https://github.com/pulp-bio/BioFoundation)  
  LUNA is a self-supervised foundation model that unifies arbitrary EEG electrode layouts into a fixed latent space, enabling efficient, topology-agnostic transfer across diverse clinical tasks.

- **REVE: A Foundation Model for EEG -- Adapting to Any Setup with Large-Scale Pretraining on 25,000 Subjects**  
  [paper](https://arxiv.org/abs/2510.21585) · *Yassine El Ouahidi et al.* · arXiv 2025 · [code](https://github.com/reve-model/reve)  
  REVE is a foundation model for EEG that generalizes across diverse setups through large-scale pretraining on 25,000 subjects and 60,000 hours of data.

- **NeurIPT: Foundation Model for Neural Interfaces**  
  [paper](https://arxiv.org/abs/2510.16548) · *Zitao Fang et al.* · arXiv 2025  
  NeurIPT is a foundation model for EEG-based neural interfaces that achieves state-of-the-art performance across eight BCI tasks through novel amplitude-aware masking and progressive mixture-of-experts architecture.

- **NeuroRVQ: Multi-Scale Biosignal Tokenization for Generative Foundation Models**  
  [paper](https://arxiv.org/abs/2510.13068) · *Konstantinos Barmpas et al.* · arXiv 2025  
  NeuroRVQ introduces a scalable Large Brainwave Model with a multi-scale RVQ codebook tokenizer that achieves state-of-the-art EEG signal reconstruction and downstream task performance.

- **HEAR: An EEG Foundation Model with Heterogeneous Electrode Adaptive Representation**  
  [paper](https://arxiv.org/abs/2510.12515) · *Zhige Chen et al.* · arXiv 2025  
  HEAR is the first EEG foundation model designed to handle heterogeneous electrode layouts and counts across diverse EEG devices.

- **Neural Codecs as Biosignal Tokenizers**  
  [paper](https://arxiv.org/abs/2510.09095) · *Kleanthis Avramidis et al.* · arXiv 2025 · [code](https://github.com/usc-sail/BioCodec)  
  BioCodec introduces a neural codec-based foundation model for EEG and EMG tokenization that achieves competitive performance with 8× compression and fewer parameters than state-of-the-art models.

- **NeuroTTT: Bridging Pretraining-Downstream Task Misalignment in EEG Foundation Models via Test-Time Training**  
  [paper](https://arxiv.org/abs/2509.26301) · *Suli Wang et al.* · arXiv 2025 · [code](https://github.com/wsl2000/NeuroTTT)  
  NeuroTTT aligns EEG foundation models to downstream tasks through domain-specific self-supervised fine-tuning and test-time adaptation.

- **Uni-NTFM: A Unified Foundation Model for EEG Signal Representation Learning**  
  [paper](https://arxiv.org/abs/2509.24222) · *Zhisheng Chen et al.* · arXiv 2025 · [code](https://anonymous.4open.science/r/Uni-NTFM-0924)  
  Uni-NTFM is a 1.9B-parameter foundation model that learns universal EEG representations through a decoupled architecture, topological embeddings, and MoE-based neural Transformer.

- **LEAF: Language-EEG Aligned Foundation Model for Brain-computer interfaces**  
  [paper](https://arxiv.org/abs/2509.24302) · *Muyun Jiang et al.* · arXiv 2025 · [code](Code and pre-trained weights will be released.)  
  Foundation model for EEG-language alignment using semantic task instructions and query-based cross-attention.

- **WaveMind: Towards a Conversational EEG Foundation Model Aligned to Textual and Visual Modalities**  
  [paper](https://arxiv.org/abs/2510.00032) · *Ziyi Zeng et al.* · arXiv 2025  
  WaveMind is the first conversational EEG foundation model that aligns brain signals with textual and visual modalities for open-ended interpretation.

- **ECHO: Toward Contextual Seq2Seq Paradigms in Large EEG Models**  
  [paper](https://arxiv.org/abs/2509.22556) · *Chenyu Liu et al.* · arXiv 2025  
  ECHO introduces a decoder-centric sequence-to-sequence paradigm for large EEG models, enabling in-context learning and superior multi-task generalization.

- **BrainPro: Process-conditioned Pretraining with Topographic Retrieval for Large EEG Models**  
  [paper](https://arxiv.org/abs/2509.22050) · *Yi Ding et al.* · arXiv 2025  
  BrainPro introduces retrieval-based spatial learning and brain state-decoupling to create a flexible, state-aware EEG foundation model that achieves state-of-the-art performance across nine BCI datasets.

- **SingLEM: Single-Channel Large EEG Model**  
  [paper](https://arxiv.org/abs/2509.17920) · *Jamiyan Sukhbaatar et al.* · arXiv 2025 · [code](https://github.com/ttlabtuat/SingLEM)  
  SingLEM is a self-supervised foundation model that learns robust, general-purpose representations from single-channel EEG, enabling hardware-agnostic deployment across diverse montages.

- **Mentality: A Mamba-based Approach towards Foundation Models for EEG**  
  [paper](https://arxiv.org/abs/2509.02746) · *Saarang Panchavati et al.* · arXiv 2025  
  Mamba-based foundation model for EEG with self-supervised pretraining and seizure detection.

- **CoMET: A Contrastive-Masked Brain Foundation Model for Universal EEG Representation**  
  [paper](https://arxiv.org/abs/2509.00314) · *Ang Li et al.* · arXiv 2025  
  CoMET is a 151M-parameter brain foundation model that combines masked reconstruction and contrastive learning to extract universal EEG representations across diverse tasks.

- **EEGDM: Label-Efficient EEG Representation Learning with Generative Diffusion Model**  
  [paper](https://arxiv.org/abs/2508.14086) · *Jia Hong Puah et al.* · arXiv 2025 · [code](https://github.com/jhpuah/EEGDM)  
  EEGDM introduces a diffusion model-based framework for EEG representation learning, achieving state-of-the-art performance with significantly fewer parameters than existing EEG foundation models.

- **MENDR: Manifold Explainable Neural Data Representations**  
  [paper](https://arxiv.org/abs/2508.04956) · *Matthew Chen et al.* · arXiv 2025  
  MENDR is the first Riemannian EEG foundation model that learns symmetric positive definite matrix embeddings through wavelet decomposition and manifold attention for interpretable clinical EEG analysis.

- **MIRepNet: A Pipeline and Foundation Model for EEG-Based Motor Imagery Classification**  
  [paper](https://arxiv.org/abs/2507.20254) · *Dingkun Liu et al.* · arXiv 2025 · [code](https://github.com/staraink/MIRepNet)  
  A paradigm-specific EEG foundation model tailored for motor imagery classification using a hybrid pretraining strategy and a neurophysiologically-informed preprocessing pipeline.

- **CSBrain: A Cross-scale Spatiotemporal Brain Foundation Model for EEG Decoding**  
  [paper](https://arxiv.org/abs/2506.23075) · *Yuchen Zhou et al.* · arXiv 2025  
  CSBrain introduces cross-scale spatiotemporal modeling to EEG foundation models, achieving state-of-the-art performance across 11 tasks and 16 datasets.

- **UniMind: Unleashing the Power of LLMs for Unified Multi-Task Brain Decoding**  
  [paper](https://arxiv.org/abs/2506.18962) · *Weiheng Lu et al.* · arXiv 2025 · [code](https://github.com/kaleidoyao/UniMind)  
  A general-purpose EEG foundation model that leverages frozen LLMs for unified multi-task brain decoding via a spatio-temporal neuro-language connector and task-aware query selection.

- **CRIA: A Cross-View Interaction and Instance-Adapted Pre-training Framework for Generalizable EEG Representations**  
  [paper](https://arxiv.org/abs/2506.16056) · *Puchun Liu et al.* · arXiv 2025  
  A pre-training framework for EEG that uses asymmetric cross-view interaction and instance-adaptive coding to improve generalization across heterogeneous datasets.

- **DIVER-0 : A Fully Channel Equivariant EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2507.14141) · *Danny Dongyeop Han et al.* · arXiv 2025 · [code](https://github.com/cha-lab/DIVER-0)  
  DIVER-0 is a novel EEG foundation model that achieves competitive performance with only 10% of pretraining data while maintaining strict channel permutation equivariance for robust cross-dataset generalization.

- **PhysioWave: A Multi-Scale Wavelet-Transformer for Physiological Signal Representation**  
  [paper](https://arxiv.org/abs/2506.10351) · *Yanlong Chen et al.* · arXiv 2025 · [code](https://github.com/ForeverBlue816/PhysioWave)  
  A multi-scale wavelet-transformer framework for physiological signals that introduces large-scale pretrained models for EMG and ECG and a unified multi-modal fusion system.

- **CodeBrain: Bridging Decoupled Tokenizer and Multi-Scale Architecture for EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2506.09110) · *Jingying Ma et al.* · arXiv 2025  
  CodeBrain introduces a two-stage EEG foundation model with decoupled temporal-frequency tokenization and brain-inspired multi-scale architecture for improved interpretability and generalization.

- **EEG Foundation Models for BCI Learn Diverse Features of Electrophysiology**  
  [paper](https://arxiv.org/abs/2506.01867) · *Mattson Ogg et al.* · arXiv 2025  
  A self-supervised EEG foundation model based on the HuBERT framework designed for low-profile, real-time BCI applications using a minimal 8-channel montage.

- **From Theory to Application: Fine-Tuning Large EEG Model with Real-World Stress Data**  
  [paper](https://arxiv.org/abs/2505.23042) · *Siwen Wang et al.* · arXiv 2025  
  Fine-tuning LaBraM, a state-of-the-art foundation EEG model, on real-world classroom stress data achieves 90.47% balanced accuracy with a 5-second window.

- **EAD: An EEG Adapter for Automated Classification**  
  [paper](https://arxiv.org/abs/2505.23107) · *Pushapdeep Singh et al.* · arXiv 2025  
  EAD is an EEG adapter framework that enables flexible, device-agnostic EEG signal classification by adapting a foundational model to varying channel configurations.

- **Advancing Brainwave Modeling with a Codebook-Based Foundation Model**  
  [paper](https://arxiv.org/abs/2505.16724) · *Konstantinos Barmpas et al.* · arXiv 2025  
  LaBraM++ introduces a mathematically principled tokenizer that resolves phase representation discontinuities in EEG foundation models, achieving 6% better performance than LaBraM.

- **Automatic detection of abnormal clinical EEG: comparison of a finetuned foundation model with two deep learning models**  
  [paper](https://arxiv.org/abs/2505.21507) · *Aurore Bussalb et al.* · arXiv 2025  
  Finetuned foundation model BioSerenity-E1 outperforms CNN-LSTM and Transformer models for EEG abnormality classification.

- **ALFEE: Adaptive Large Foundation Model for EEG Representation**  
  [paper](https://arxiv.org/abs/2505.06291) · *Wei Xiong et al.* · arXiv 2025 · [code](https://github.com/xw1216/ALFEE)  
  ALFEE is a hybrid transformer foundation model for robust EEG representation learning across variable channel configurations.

- **Pretraining Large Brain Language Model for Active BCI: Silent Speech**  
  [paper](https://arxiv.org/abs/2504.21214) · *Jinzhao Zhou et al.* · arXiv 2025  
  Large Brain Language Model (LBLM) pretrained with Future Spectro-Temporal Prediction (FSTP) paradigm for silent speech decoding in active BCI.

- **Towards Robust Multimodal Physiological Foundation Models: Handling Arbitrary Missing Modalities**  
  [paper](https://arxiv.org/abs/2504.19596) · *Wei-Bang Jiang et al.* · arXiv 2025  
  PhysioOmni is a foundation model for multimodal physiological signals that handles arbitrary missing modalities through decoupled tokenization and resilient fine-tuning.

- **EEG-CLIP : Learning EEG representations from natural language descriptions**  
  [paper](https://arxiv.org/abs/2503.16531) · *Tidiane Camaret Ndir et al.* · arXiv 2025 · [code](https://github.com/tidiane-camaret/EEGClip)  
  A contrastive learning framework that aligns EEG time series with clinical text reports to learn generalizable representations for zero-shot and few-shot decoding.

- **BioSerenity-E1: a self-supervised EEG model for medical applications**  
  [paper](https://arxiv.org/abs/2503.10362) · *Ruggero G. Bettinardi et al.* · arXiv 2025  
  BioSerenity-E1 is a self-supervised foundation model for clinical EEG that combines spectral tokenization with masked prediction to achieve state-of-the-art performance across multiple diagnostic tasks.

- **An Efficient Self-Supervised Framework for Long-Sequence EEG Modeling**  
  [paper](https://arxiv.org/abs/2502.17873) · *Jiazhen Hong et al.* · arXiv 2025  
  EEGM2 is a self-supervised EEG framework using a U-shaped Mamba-2 architecture for efficient long-sequence representation learning.

- **Toward Foundational Model for Sleep Analysis Using a Multimodal Hybrid Self-Supervised Learning Framework**  
  [paper](https://arxiv.org/abs/2502.17481) · *Cheol-Hui Lee et al.* · arXiv 2025 · [code](https://github.com/dlcjfgmlnasa/SynthSleepNet)  
  A multimodal hybrid self-supervised learning framework for PSG analysis combining masked prediction and contrastive learning with a Mamba-based temporal context module.

- **Large Cognition Model: Towards Pretrained EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2502.17464) · *Chi-Sheng Chen et al.* · arXiv 2025  
  A transformer-based EEG foundation model utilizing learnable channel mapping and a dual contrastive-reconstruction objective for cross-dataset generalization.

- **FEMBA: Efficient and Scalable EEG Analysis with a Bidirectional Mamba Foundation Model**  
  [paper](https://arxiv.org/abs/2502.06438) · *Anna Tegon et al.* · arXiv 2025 · [code](https://github.com/pulp-bio/BioFoundation)  
  A bidirectional Mamba-based foundation model for EEG that achieves linear scaling and high efficiency for clinical and wearable applications.

- **LEAD: An EEG Foundation Model for Alzheimer's Disease Detection**  
  [paper](https://arxiv.org/abs/2502.01678) · *Yihe Wang et al.* · arXiv 2025 · [code](https://github.com/DL4mHealth/LEAD)  
  A large-scale EEG foundation model for Alzheimer's disease detection utilizing a gated temporal-spatial Transformer and subject-regularized training.

- **CEReBrO: Compact Encoder for Representations of Brain Oscillations Using Efficient Alternating Attention**  
  [paper](https://arxiv.org/abs/2501.10885) · *Alexandru Dimofte et al.* · arXiv 2025  
  New compact EEG foundation model with alternating attention mechanism for efficient spatio-temporal modeling

### 2024

- **CiTrus: Squeezing Extra Performance out of Low-data Bio-signal Transfer Learning**  
  [paper](https://arxiv.org/abs/2412.11695) · *Eloy Geenjaar and Lie Lu* · arXiv 2024 · [code](https://github.com/mims-harvard/TFC-pretraining/tree/main)  
  CiTrus is a convolution-transformer hybrid model with frequency-based masked auto-encoding that achieves state-of-the-art performance on low-data bio-signal transfer learning tasks.

- **Toward Foundation Model for Multivariate Wearable Sensing of Physiological Signals**  
  [paper](https://arxiv.org/abs/2412.09758) · *Yunfei Luo et al.* · arXiv 2024 · [code](https://github.com/Mobile-Sensing-and-UbiComp-Laboratory/NormWear)  
  NormWear is a multi-modal foundation model for wearable physiological signals designed to be agnostic to sensor types and channel configurations.

- **CBraMod: A Criss-Cross Brain Foundation Model for EEG Decoding**  
  [paper](https://arxiv.org/abs/2412.07236) · *Jiquan Wang et al.* · arXiv 2024 · [code](https://github.com/wjq-learning/CBraMod)  
  CBraMod is a novel EEG foundation model that uses criss-cross transformer architecture and asymmetric positional encoding to achieve state-of-the-art performance across 10 downstream BCI tasks.

- **GEFM: Graph-Enhanced EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2411.19507) · *Limin Wang et al.* · arXiv 2024  
  Graph-Enhanced EEG Foundation Model (GEFM) integrates Graph Neural Networks with a masked autoencoder to capture both temporal dynamics and inter-channel relationships in EEG signals.

- **Pre-Training Graph Contrastive Masked Autoencoders are Strong Distillers for EEG**  
  [paper](https://arxiv.org/abs/2411.19230) · *Xinxu Wei et al.* · arXiv 2024 · [code](https://github.com/weixinxu666/EEG_DisGCMAE)  
  Unified graph pre-training framework combining contrastive and masked autoencoder methods for EEG distillation.

- **Graph Adapter of EEG Foundation Models for Parameter Efficient Fine Tuning**  
  [paper](https://arxiv.org/abs/2411.16155) · *Toyotaro Suzumura et al.* · arXiv 2024 · [code](https://github.com/SPOClab-ca/BENDR)  
  EEG-GraphAdapter (EGA) is a parameter-efficient fine-tuning approach that integrates a GNN-based module with pre-trained EEG foundation models to capture spatial relationships between EEG sensors.

- **PedSleepMAE: Generative Model for Multimodal Pediatric Sleep Signals**  
  [paper](https://arxiv.org/abs/2411.00718) · *Saurav R. Pandey et al.* · arXiv 2024 · [code](https://github.com/sauravpandey123/PedSleepMAE)  
  A multimodal masked autoencoder for pediatric sleep signals capable of sleep scoring, event detection, and signal imputation.

- **A comprehensive evaluation of pretraining strategies for channel-agnostic contrastive self-supervision of biosignals**  
  [paper](https://arxiv.org/abs/2410.19842) · *Thea Brüsch et al.* · arXiv 2024 · [code](https://github.com/theabrusch/Multiview_TS_SSL)  
  Contrastive random lead coding (CRLC) enables channel-agnostic self-supervision of biosignals by using random subsets of channels as positive pairs.

- **BrainGPT: Unleashing the Potential of EEG Generalist Foundation Model by Autoregressive Pre-training**  
  [paper](https://arxiv.org/abs/2410.19779) · *Tongtian Yue et al.* · arXiv 2024  
  BrainGPT is the first generalist EEG foundation model using autoregressive pre-training to achieve state-of-the-art performance across 12 benchmarks spanning 5 tasks.

- **EEG-Language Pretraining for Highly Label-Efficient Clinical Phenotyping**  
  [paper](https://arxiv.org/abs/2409.07480) · *Sam Gijsen and Kerstin Ritter* · arXiv 2024 · [code](https://github.com/SamGijsen/ELM)  
  EEG-language models (ELMs) pretrained on 15,000 EEGs and clinical reports enable zero-shot pathology detection and outperform EEG-only models for clinical phenotyping.

- **Brant-X: A Unified Physiological Signal Alignment Framework**  
  [paper](https://arxiv.org/abs/2409.00122) · *Daoze Zhang et al.* · arXiv 2024 · [code](https://github.com/zjunet/Brant-X/)  
  Brant-X is the first unified EEG-centric framework that aligns EEG with other physiological signals using a two-level contrastive alignment strategy, enabling data-efficient knowledge transfer from a large EEG foundation model to improve performance across diverse downstream tasks.

- **NeuroLM: A Universal Multi-task Foundation Model for Bridging the Gap between Language and EEG Signals**  
  [paper](https://arxiv.org/abs/2409.00101) · *Wei-Bang Jiang et al.* · arXiv 2024 · [code](https://github.com/935963004/NeuroLM)  
  NeuroLM is the first multi-task foundation model that unifies diverse EEG tasks within a single model through instruction tuning, leveraging LLMs to treat EEG as a foreign language.

- **GET: A Generative EEG Transformer for Continuous Context-Based Neural Signals**  
  [paper](https://arxiv.org/abs/2406.03115) · *Omair Ali et al.* · arXiv 2024  
  A generative transformer model designed to produce continuous, context-aware EEG signals based on input prompts.

- **Large Brain Model for Learning Generic Representations with Tremendous EEG Data in BCI**  
  [paper](https://arxiv.org/abs/2405.18765) · *Wei-Bang Jiang et al.* · arXiv 2024 · [code](https://github.com/935963004/LaBraM)  
  LaBraM is a foundation model for EEG that learns universal representations through unsupervised pre-training on 2,500+ hours of diverse EEG data and achieves SOTA performance on multiple downstream BCI tasks.

- **SleepFM: Multi-modal Representation Learning for Sleep Across Brain Activity, ECG and Respiratory Signals**  
  [paper](https://arxiv.org/abs/2405.17766) · *Rahul Thapa et al.* · arXiv 2024 · [code](https://github.com/rthapa84/sleepfm-codebase)  
  A multi-modal foundation model for sleep analysis trained on 100,000 hours of PSG data using a novel leave-one-out contrastive learning approach.

- **Multi-modal Mood Reader: Pre-trained Model Empowers Cross-Subject Emotion Recognition**  
  [paper](https://arxiv.org/abs/2405.19373) · *Yihang Dong et al.* · arXiv 2024  
  Pre-trained model based multimodal Mood Reader for cross-subject emotion recognition using interlinked spatial-temporal attention.

- **EEG2Rep: Enhancing Self-supervised EEG Representation Through Informative Masked Inputs**  
  [paper](https://arxiv.org/abs/2402.17772) · *Navid Mohammadi Foumani et al.* · arXiv 2024 · [code](https://github.com/Navidfoumani/EEG2Rep)  
  EEG2Rep is a self-supervised learning approach for EEG representation learning that uses semantic subsequence preserving masking and latent space reconstruction to generate rich semantic representations.

- **EEGFormer: Towards Transferable and Interpretable Large-Scale EEG Foundation Model**  
  [paper](https://arxiv.org/abs/2401.10278) · *Yuqi Chen et al.* · arXiv 2024  
  EEGFormer is a novel foundation model for EEG that uses vector-quantized pretraining on large-scale unlabeled data to learn universal, transferable, and interpretable representations.

### 2023

- **Neuro-GPT: Towards A Foundation Model for EEG**  
  [paper](https://arxiv.org/abs/2311.03764) · *Wenhui Cui et al.* · arXiv 2023 · [code](https://github.com/wenhui0206/NeuroGPT)  
  Neuro-GPT is a foundation model for EEG that combines an EEG encoder with a GPT decoder, pre-trained on large-scale EEG data via masked reconstruction and fine-tuned for motor imagery classification.

- **BIOT: Cross-data Biosignal Learning in the Wild**  
  [paper](https://arxiv.org/abs/2305.10351) · *Chaoqi Yang et al.* · arXiv 2023 · [code](https://github.com/ycq091044/BIOT)  
  BIOT is a foundational transformer model for biosignals that enables cross-data learning with mismatched channels, variable lengths, and missing values.

### 2022

- **MAEEG: Masked Auto-encoder for EEG Representation Learning**  
  [paper](https://arxiv.org/abs/2211.02625) · *Hsiang-Yun Sherry Chien et al.* · arXiv 2022  
  MAEEG is a reconstruction-based self-supervised learning model that learns EEG representations by reconstructing masked EEG features using a transformer architecture.

- **Neuro-BERT: Rethinking Masked Autoencoding for Self-supervised Neurological Pretraining**  
  [paper](https://arxiv.org/abs/2204.12440) · *Di Wu et al.* · arXiv 2022  
  A self-supervised pre-training framework for neurological signals using Fourier Inversion Prediction to reconstruct masked signal segments.

- **mulEEG: A Multi-View Representation Learning on EEG Signals**  
  [paper](https://arxiv.org/abs/2204.03272) · *Vamsi Kumar et al.* · arXiv 2022 · [code](https://github.com/likith012/mulEEG)  
  mulEEG is a novel multi-view self-supervised learning method for EEG representation learning that outperforms supervised training on sleep staging tasks.

### 2021

- **BENDR: using transformers and a contrastive self-supervised learning task to learn from massive amounts of EEG data**  
  [paper](https://arxiv.org/abs/2101.12037) · *Demetres Kostas et al.* · arXiv 2021 · [code](https://github.com/SPOClab-ca/BENDR)  
  BENDR is a transformer-based EEG foundation model pretrained via contrastive self-supervision to learn generalizable representations across subjects, hardware, and tasks.

---

## MEG

[Browse all MEG papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/meg/).

### 2026

- **MEG-Mamba: A Scalable State-Space Foundation Model for Magnetoencephalography**  
  [paper](https://arxiv.org/abs/2610.00746) · *Chetan Gohil et al.* · arXiv 2026 · [code](https://github.com/OHBA-analysis/MEG-Mamba)  
  A generative foundation model for MEG using a Mamba-3 state-space architecture for efficient, long-context neural activity modeling.

- **MEG-XL: Data-Efficient Brain-to-Text via Long-Context Pre-Training**  
  [paper](https://arxiv.org/abs/2602.02494) · *Dulhan Jayalath and Oiwi Parker Jones* · arXiv 2026 · [code](https://github.com/neural-processing-lab/MEG-XL)  
  A long-context MEG foundation model pre-trained on 2.5-minute windows to improve data efficiency in brain-to-text word decoding.

- **Scaling Next-Brain-Token Prediction for MEG**  
  [paper](https://arxiv.org/abs/2601.20138) · *Richard Csaky* · arXiv 2026 · [code](https://github.com/ricsinaruto/brain-gen)  
  A large autoregressive foundation model for source-space MEG that scales next-token prediction across multiple datasets and scanners.

### 2025

- **MEG-GPT: A transformer-based foundation model for magnetoencephalography data**  
  [paper](https://arxiv.org/abs/2510.18080) · *Rukuang Huang et al.* · arXiv 2025  
  A transformer-based foundation model for MEG data using a novel lossless data-driven tokenizer and autoregressive next-token prediction.

### 2024

- **The Brain's Bitter Lesson: Scaling Speech Decoding With Self-Supervised Learning**  
  [paper](https://arxiv.org/abs/2406.04328) · *Dulhan Jayalath et al.* · arXiv 2024 · [code](https://pnpl.robots.ox.ac.uk/bbl)  
  A self-supervised learning framework for MEG that scales speech decoding across heterogeneous datasets and subjects.

- **GPT2MEG: Quantizing MEG for Autoregressive Generation**  
  [paper](https://arxiv.org/abs/2404.09256) · *Richard Csaky et al.* · arXiv 2024 · [code](https://github.com/ricsinaruto/MEG-transfer-decoding)  
  An autoregressive GPT-2-style Transformer for generating realistic multichannel MEG time series using a custom quantization and embedding scheme.

---

## iEEG / ECoG / sEEG

[Browse all iEEG / ECoG / sEEG papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/ieeg/).

### 2026

- **PHASE: A Physiology-Guided Hierarchical Foundation Model for Intracranial EEG**  
  [paper](https://arxiv.org/abs/2609.36087) · *Yipeng Zhang et al.* · arXiv 2026  
  A hierarchical iEEG foundation model that explicitly learns physiological characteristics and spatiotemporal relationships.

- **Pretraining for Sample-Efficient Neural Interfaces**  
  [paper](https://arxiv.org/abs/2609.13507) · *Ben Tang et al.* · arXiv 2026 · [code](https://github.com/bentang18/MAPA)  
  MAPA is a masked autoencoder for iEEG that uses anatomical and relative positional encodings to enable cross-subject transfer and high sample efficiency.

- **Foundation Models for Epileptogenic Zone Identification in Drug-Resistant Epilepsy**  
  [paper](https://arxiv.org/abs/2606.22657) · *Thi Kieu Khanh Ho et al.* · arXiv 2026  
  A dual-foundation model system combining a signal transformer and a medical LLM to identify the epileptogenic zone from sEEG and clinical data.

### 2025

- **DIVER-1: Scaling Intracranial EEG Foundation Models for Transferable Representations**  
  [paper](https://arxiv.org/abs/2512.19097) · *Danny Dongyeop Han et al.* · arXiv 2025 · [code](https://anonymous.4open.science/r/DIVER-1)  
  DIVER-1 is a family of EEG/iEEG foundation models trained on 59.3k hours of diverse electrophysiological data, achieving state-of-the-art performance across established benchmarks.

- **A Composable Channel-Adaptive Architecture for Seizure Classification**  
  [paper](https://arxiv.org/abs/2512.19123) · *Francesco Carzaniga et al.* · arXiv 2025  
  A channel-adaptive architecture for iEEG seizure classification using vector-symbolic fusion and long-term memory to handle heterogeneous recording setups.

- **From Minutes to Days: Scaling Intracranial Speech Decoding with Supervised Pretraining**  
  [paper](https://arxiv.org/abs/2512.15830) · *Linnea Evanson et al.* · arXiv 2025  
  A framework for scaling iEEG speech decoding by using supervised contrastive pretraining on week-long clinical recordings.

- **BaRISTA: Brain Scale Informed Spatiotemporal Representation of Human Intracranial Neural Activity**  
  [paper](https://arxiv.org/abs/2512.12135) · *Lucine L. Oganesian et al.* · arXiv 2025  
  A spatiotemporal transformer for iEEG that optimizes downstream decoding by flexibly encoding and masking neural activity at various spatial scales, from single channels to brain lobes.

- **Functional embeddings enable Aggregation of multi-area SEEG recordings over subjects and sessions**  
  [paper](https://arxiv.org/abs/2510.27090) · *Sina Javadzadeh et al.* · arXiv 2025 · [code](https://github.com/ICLR-Functional-Embedding/ICLR2026_Functional_Map)  
  A representation-learning framework that uses contrastive functional embeddings to align heterogeneous iEEG recordings across subjects for transformer-based modeling.

- **Neuro-MoBRE: Exploring Multi-subject Multi-task Intracranial Decoding via Explicit Heterogeneity Resolving**  
  [paper](https://arxiv.org/abs/2508.04128) · *Di Wu et al.* · arXiv 2025  
  A multi-subject, multi-task iEEG decoding framework that uses a Mixture-of-Experts (MoE) architecture and region-masked autoencoding to resolve structural and functional data heterogeneity.

- **A foundation model with multi-variate parallel attention to generate neuronal activity**  
  [paper](https://arxiv.org/abs/2506.20354) · *Francesco Carzaniga et al.* · arXiv 2025 · [code](https://github.com/IBM/multi-variate-parallel-transformer)  
  MVPFormer is the first open-source, open-weights, and open-data iEEG foundation model with SOTA clinical performance.

- **Towards Unified Neural Decoding with Brain Functional Network Modeling**  
  [paper](https://arxiv.org/abs/2506.12055) · *Di Wu et al.* · arXiv 2025  
  A multi-individual iEEG decoding framework that uses region-based prototypes and self-supervised learning to enable generalized neural decoding across subjects.

### 2024

- **Neural decoding from stereotactic EEG: accounting for electrode variability across subjects**  
  [paper](https://arxiv.org/abs/2411.10458) · *Georgios Mentzelopoulos et al.* · arXiv 2024 · [code](unknown)  
  A scalable framework for multi-subject sEEG decoding that handles variable electrode placement using 3D MNI-coordinate positional encodings and dual-attention.

- **Population Transformer: Learning Population-level Representations of Neural Activity**  
  [paper](https://arxiv.org/abs/2406.03044) · *Geeling Chau et al.* · arXiv 2024 · [code](https://github.com/czlwang/PopulationTransformer)  
  A self-supervised framework that learns population-level representations of neural activity by aggregating pretrained temporal embeddings across variable electrode layouts.

- **Improving Speech Decoding from ECoG with Self-Supervised Pretraining**  
  [paper](https://arxiv.org/abs/2405.18639) · *Brian A. Yuan and Joseph G. Makin* · arXiv 2024 · [code](https://github.com/b4yuan/ecog2vec)  
  Adapts the wav2vec self-supervised architecture to ECoG data to improve speech decoding performance using unlabeled neural recordings.

### 2023

- **BrainBERT: Self-supervised representation learning for intracranial recordings**  
  [paper](https://arxiv.org/abs/2302.14367) · *Christopher Wang et al.* · arXiv 2023 · [code](https://github.com/czlwang/BrainBERT)  
  A self-supervised Transformer model for iEEG that learns general-purpose representations via masked spectrogram reconstruction.

---

## Spiking & Calcium Imaging

[Browse all Spiking & Calcium Imaging papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/spikes/).

### 2026

- **In-context calibration enables universal motor decoding across individuals, tasks and species**  
  [paper](https://arxiv.org/abs/2612.49156) · *Mu Nan et al.* · arXiv 2026 · [code](https://ezacngm.github.io/PANEA/)  
  PANEA is a fine-tuning-free motor decoder that uses in-context calibration to generalize across individuals, tasks, and species.

- **Adapting Pretrained ASR Models for Brain-to-Text Decoding**  
  [paper](https://arxiv.org/abs/2612.37829) · *Joseph T. Costello et al.* · arXiv 2026  
  Adapts the audio-pretrained Whisper ASR model for end-to-end brain-to-text decoding using intracortical recordings.

- **CorticAll: A Universal Intracortical Decoder For Communication BCIs**  
  [paper](https://arxiv.org/abs/2612.30820) · *Michal Olak et al.* · arXiv 2026  
  A universal intracortical decoder that handles heterogeneous channel sets across multiple communication modalities using a shared spatial encoder and temporal transformer.

- **NeuroHorizon: Long-Horizon Forecasting of Neural Population Activity with Hierarchical Memory**  
  [paper](https://arxiv.org/abs/2611.10617) · *Peng Jiang and Xiaoxuan Jia* · arXiv 2026 · [code](https://github.com/Jp-17/NeuroHorizon)  
  An encoder-decoder model with hierarchical memory and scheduled sampling for long-horizon forecasting of neural population spiking activity.

- **Scaling Neural Motor Decoding via Decoupled Behavioral Pretraining**  
  [paper](https://arxiv.org/abs/2611.08263) · *Divyansha Lachi et al.* · arXiv 2026 · [code](https://github.com/nerdslab/beemo)  
  A modular framework for neural motor decoding that leverages unpaired behavioral data to scale performance and improve cross-task generalization.

- **Neuronal Identity as an Organizational Basis for Analyzing Neural Population Dynamics**  
  [paper](https://arxiv.org/abs/2610.36745) · *Seungjae Han et al.* · arXiv 2026 · [code](https://nicalab.github.io/identity-group-routing)  
  A permutation-invariant framework that uses multimodal biological features to route neurons into latent groups for generalizing population dynamics across subjects.

- **Cross-species representation learning aligns mouse and human neural dynamics and tracks clinical drug efficacy**  
  [paper](https://arxiv.org/abs/2610.11222) · *Marko Tvrdic et al.* · arXiv 2026  
  A dual-rule contrastive learning framework that aligns neural representations across species to identify conserved biomarkers and predict drug efficacy.

- **NeuroPB: Scaling Neural Decoding with Pretrained Behavioral Representations**  
  [paper](https://arxiv.org/abs/2608.04389) · *Luyao Jin et al.* · arXiv 2026  
  A framework that scales neural decoding by aligning neural activity with representations pretrained on large-scale behavioral and robotic trajectories.

- **CAPT: A Multi-task Continuous Autoregressive Transformer enabling Cross-dataset and Cross-species Transfer for Calcium Population Dynamics**  
  [paper](https://arxiv.org/abs/2607.23258) · *Xinhong Xu et al.* · arXiv 2026  
  A continuous autoregressive transformer for calcium imaging that enables cross-dataset and cross-species transfer of neural population representations.

- **Cross-Subject Modeling for Widefield Calcium Imaging via Atlas-Aligned Spatiotemporal Tokenization**  
  [paper](https://arxiv.org/abs/2607.09754) · *Mohammad Hosseini et al.* · arXiv 2026 · [code](https://github.com/ShanechiLab/WiCAT/)  
  A multi-subject foundation model for widefield calcium imaging that uses atlas-aligned tokenization to enable zero-shot behavior decoding across subjects.

- **Masked Autoencoders Learn Perception-Relevant Representations from Resting State Neural Data**  
  [paper](https://arxiv.org/abs/2607.22615) · *Aleksandr Kovalev et al.* · arXiv 2026  
  A masked autoencoder pretrained on spontaneous multiunit activity from V1 to improve the decoding of perceptual states.

- **REALM: Retrospective Encoder Alignment for LFP Modeling**  
  [paper](https://arxiv.org/abs/2605.14867) · *Peicheng Wu et al.* · arXiv 2026  
  A retrospective knowledge distillation framework that transfers non-causal representational knowledge from a bidirectional LFP teacher to a causal student for real-time behavior decoding.

- **UniBCI: Towards a Unified Pretrained Model for Invasive Brain-Computer Interfaces**  
  [paper](https://arxiv.org/abs/2605.00061) · *Binjie Hong et al.* · arXiv 2026 · [code](https://anonymous.4open.science/r/UniBCI-C805)  
  A unified foundation model for invasive neural spike data that leverages context-aware tokenization and hierarchical attention for cross-species and cross-region generalization.

- **CalM: A Self-Supervised Foundation Model for Population Dynamics in Calcium Imaging Data**  
  [paper](https://arxiv.org/abs/2604.04958) · *Xinhong Xu et al.* · arXiv 2026 · [code](https://github.com/TSuXinH/CalM)  
  A self-supervised foundation model for calcium imaging that uses a VQ tokenizer and a dual-axis autoregressive transformer to learn population dynamics.

- **BrainWhisperer: Leveraging Large-Scale ASR Models for Neural Speech Decoding**  
  [paper](https://arxiv.org/abs/2603.13321) · *Tommaso Boccato et al.* · arXiv 2026  
  A neural speech decoder that adapts the pretrained Whisper ASR model to decode continuous speech from intracortical MEA recordings.

- **RPNT: Robust Pre-trained Neural Transformer -- A Pathway for Generalized Motor Decoding**  
  [paper](https://arxiv.org/abs/2601.17641) · *Hao Fang et al.* · arXiv 2026  
  A pretrained neural transformer designed for robust motor decoding across different brain sites, sessions, subjects, and behavior types.

### 2025

- **Cross-Modal Representational Knowledge Distillation for Enhanced Spike-Informed LFP Modeling**  
  [paper](https://arxiv.org/abs/2512.12461) · *Eray Erturk et al.* · arXiv 2025  
  A cross-modal knowledge distillation framework that transfers representational knowledge from pretrained multi-session spike transformer models to improve LFP-based behavior decoding.

- **Know Thyself by Knowing Others: Learning Neuron Identity from Population Context**  
  [paper](https://arxiv.org/abs/2512.01199) · *Vinam Arora et al.* · arXiv 2025 · [code](https://github.com/nerdslab/nuclr)  
  A self-supervised framework that learns neuron-level representations by contrasting a neuron's activity against its population context to decode cell type and brain region.

- **A cross-species neural foundation model for end-to-end speech decoding**  
  [paper](https://arxiv.org/abs/2511.21740) · *Yizi Zhang et al.* · arXiv 2025 · [code](https://github.com/yzhang511/bit)  
  An end-to-end speech decoding framework using a cross-species pretrained transformer encoder and an audio-LLM decoder.

- **A Sensing Whole Brain Zebrafish Foundation Model for Neuron Dynamics and Behavior**  
  [paper](https://arxiv.org/abs/2510.27366) · *Sam Fatehmanesh Vegas et al.* · arXiv 2025 · [code](https://anonymous.4open.science/r/GBM-8E94/)  
  A sparse-attention foundation model for larval zebrafish that forecasts whole-brain neuron spike probabilities and links neural dynamics to behavior.

- **A Scalable, Causal, and Energy Efficient Framework for Neural Decoding with Spiking Neural Networks**  
  [paper](https://arxiv.org/abs/2510.20683) · *Georgios Mentzelopoulos et al.* · arXiv 2025 · [code](https://spikachu-bci.github.io)  
  Spikachu is an energy-efficient, causal neural decoding framework using Spiking Neural Networks (SNNs) that scales across multiple subjects and sessions.

- **Decoding Dynamic Visual Experience from Calcium Imaging via Cell-Pattern-Aware Pretraining**  
  [paper](https://arxiv.org/abs/2510.18516) · *Sangyoon Bae et al.* · arXiv 2025  
  A cell-pattern-aware pretraining framework for calcium imaging that leverages statistical regularity to improve the scalability and performance of neural decoding.

- **Inpainting the Neural Picture: Inferring Unrecorded Brain Area Dynamics from Multi-Animal Datasets**  
  [paper](https://arxiv.org/abs/2510.11924) · *Ji Xia et al.* · arXiv 2025 · [code](https://github.com/NeuroPaint)  
  A masked autoencoder for inferring latent dynamics of unrecorded brain areas by leveraging shared anatomical structure across multi-animal datasets.

- **Pre-trained Transformer-models using chronic invasive electrophysiology for symptom decoding without patient-individual training**  
  [paper](https://arxiv.org/abs/2508.10160) · *Timon Merk et al.* · arXiv 2025 · [code](https://github.com/timonmerk/dbs_foundation_model)  
  A transformer-based foundation model for chronic invasive LFP recordings that enables Parkinson's symptom decoding without patient-specific training.

- **POCO: Scalable Neural Forecasting through Population Conditioning**  
  [paper](https://arxiv.org/abs/2506.14957) · *Yu Duan et al.* · arXiv 2025 · [code](https://github.com/yuvenduan/POCO)  
  A scalable neural forecasting model that conditions a univariate forecaster on population-level dynamics to predict cellular-resolution activity across sessions and species.

- **Generalizable, real-time neural decoding with hybrid state-space models**  
  [paper](https://arxiv.org/abs/2506.05320) · *Avery Hee-Woon Ryoo et al.* · arXiv 2025 · [code](https://possm-brain.github.io)  
  A hybrid neural decoder combining cross-attention spike tokenization with a state-space model backbone for efficient, real-time, and generalizable decoding.

- **Neural Encoding and Decoding at Scale**  
  [paper](https://arxiv.org/abs/2504.08201) · *Yizi Zhang et al.* · arXiv 2025 · [code](https://ibl-neds.github.io/)  
  A multimodal transformer model that simultaneously performs neural encoding and decoding using a multi-task masking strategy.

- **SimSort: A Data-Driven Framework for Spike Sorting by Large-Scale Electrophysiology Simulation**  
  [paper](https://arxiv.org/abs/2502.03198) · *Yimu Zhang et al.* · arXiv 2025 · [code](https://SimSortTool.github.io)  
  A pretraining framework for automated spike sorting that leverages large-scale biologically realistic simulations to achieve zero-shot generalization to real-world neural recordings.

### 2024

- **QuantFormer: Learning to Quantize for Neural Activity Forecasting in Mouse Visual Cortex**  
  [paper](https://arxiv.org/abs/2412.07264) · *Salvatore Calcagno et al.* · arXiv 2024 · [code](available online)  
  A transformer-based model that reframes neural activity forecasting as a classification task via vector quantization to better capture sparse activation patterns in mouse visual cortex calcium imaging.

- **Towards a "universal translator" for neural dynamics at single-cell, single-spike resolution**  
  [paper](https://arxiv.org/abs/2407.14668) · *Yizi Zhang et al.* · arXiv 2024 · [code](https://ibl-mtm.github.io/)  
  A foundation model for neural spiking data using a multi-task-masking objective to learn representations across single-neuron, region, and population scales.

### 2023

- **Neuroformer: Multimodal and Multitask Generative Pretraining for Brain Data**  
  [paper](https://arxiv.org/abs/2311.00136) · *Antonis Antoniades et al.* · arXiv 2023 · [code](https://github.com/a-antoniades/Neuroformer)  
  A multimodal generative transformer designed for autoregressive spatiotemporal prediction of cellular-resolution neuronal spiking data.

- **A Unified, Scalable Framework for Neural Population Decoding**  
  [paper](https://arxiv.org/abs/2310.16046) · *Mehdi Azabou et al.* · arXiv 2023 · [code](https://poyo-brain.github.io)  
  A scalable framework for neural population decoding that uses spike-based tokenization and a PerceiverIO backbone to enable pretraining across diverse sessions and animals.

### 2022

- **Seeing the forest and the tree: Building representations of both individual and collective dynamics with transformers**  
  [paper](https://arxiv.org/abs/2206.06131) · *Ran Liu et al.* · arXiv 2022 · [code](https://nerdslab.github.io/EIT/)  
  A two-stage transformer architecture (EIT) that disentangles individual channel dynamics from population-level interactions to enable transfer across neural recordings of different sizes.

- **STNDT: Modeling Neural Population Activity with a Spatiotemporal Transformer**  
  [paper](https://arxiv.org/abs/2206.04727) · *Trung Le and Eli Shlizerman* · arXiv 2022  
  A spatiotemporal transformer that explicitly models both temporal dynamics and spatial covariation among neurons to estimate underlying firing rates from spiking activity.

---

## fMRI

[Browse all fMRI papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/fmri/).

### 2026

- **Noema: Toward a Digital Visual Brain with One Promptable Model**  
  [paper](https://arxiv.org/abs/2612.01183) · *Yanchen Wang et al.* · arXiv 2026 · [code](https://ppwangyc.github.io/projects/noema)  
  A unified, promptable Transformer model for fMRI encoding, decoding, and region completion.

- **State of Mind: Learning and Evaluating World Models of Naturalistic Brain Dynamics**  
  [paper](https://arxiv.org/abs/2611.28508) · *Yuxiang Wei et al.* · arXiv 2026  
  A linear latent world model for fMRI that tracks individual brain states using a two-timescale encoder and a joint-embedding predictive objective.

- **Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies**  
  [paper](https://arxiv.org/abs/2612.04367) · *Xujin Chris Liu et al.* · arXiv 2026 · [code](https://github.com/brain-fm/native-space-fmri)  
  An fMRI foundation model pretrained on a massive, heterogeneous OpenNeuro dataset using a minimalist native-space preprocessing pipeline.

- **CoFlu-Brain: An fMRI Connectivity Foundation Model with Cofluctuation-Based Pretraining**  
  [paper](https://arxiv.org/abs/2610.15450) · *Ziteng Sui et al.* · arXiv 2026 · [code](available)  
  A foundation model for fMRI that leverages framewise cofluctuations to learn stable and transferable functional connectivity representations through multi-view self-supervision.

- **Many Brains, One Geometry: A Shared Visual-Semantic Space for Cross-Dataset fMRI Decoding**  
  [paper](https://arxiv.org/abs/2610.09352) · *Moein Khajehnejad et al.* · arXiv 2026  
  A shared CLIP-supervised decoding framework for cross-dataset and cross-participant visual fMRI decoding.

- **Flattening the Connectome Spectrum: A Spectral Filter for FC Induces a Pretraining Target for fMRI Encoders**  
  [paper](https://arxiv.org/abs/2609.37642) · *Giovanni Marraffini et al.* · arXiv 2026 · [code](https://github.com/example/f-bert)  
  A small fMRI encoder pretrained to align snippet embeddings with spectrum-flattened functional connectivity matrices.

- **BrainPFN: Amortized Brain-Behaviour Prediction via Prior-Data Fitted Networks**  
  [paper](https://arxiv.org/abs/2611.06934) · *Carlo Alberto Barbano and Demian Wassermann* · arXiv 2026 · [code](unknown)  
  A Prior-data Fitted Network (PFN) for fMRI-based behavior prediction that enables amortized Bayesian inference in a single forward pass without per-cohort refitting.

- **MnemoDyn: Learning Resting State Dynamics from 40K FMRI sequences**  
  [paper](https://arxiv.org/abs/2608.23936) · *Sourav Pal et al.* · arXiv 2026  
  A dynamical-systems based foundation model for rs-fMRI that replaces Transformers with a wavelet-parameterized evolution operator to learn multiscale brain dynamics.

- **RABBiT: Rapidly adaptive BOLD foundation model via brain-tuning for accurate zero-shot and few-shot prediction of speech-elicited responses in the brain**  
  [paper](https://arxiv.org/abs/2607.05171) · *Omer Moussa and Mariya Toneva* · arXiv 2026 · [code](https://github.com/bridge-ai-neuro/rabbit)  
  A compact audio-to-fMRI foundation model that uses brain-tuning and a shared-idiosyncratic decomposition to enable zero-shot and rapid few-shot prediction of speech-evoked brain activity.

- **BrainJanus: A Unified Model for Understanding and Generation across Brain, Vision, and Language**  
  [paper](https://arxiv.org/abs/2606.30319) · *Haitao Wu et al.* · arXiv 2026 · [code](https://github.com/BrainJanus)  
  A unified autoregressive framework for any-to-any generation between fMRI, vision, and language.

- **BrainWorld: Modeling Whole-Brain Functional Dynamics through Predictive 4D fMRI Generation**  
  [paper](https://arxiv.org/abs/2606.17742) · *Junfeng Xia et al.* · arXiv 2026 · [code](available)  
  A generative foundation model for whole-brain 4D fMRI that predicts future functional dynamics conditioned on structural MRI and past functional connectivity.

- **FlexiBrain: Resolution-Agnostic Voxel-Level Encoding for Native fMRI**  
  [paper](https://arxiv.org/abs/2606.11500) · *Mo Wang et al.* · arXiv 2026 · [code](https://github.com/OneMore1/FlexiBrain)  
  A resolution-agnostic encoding framework for native fMRI that uses physical-unit patching and a Mamba-JEPA backbone to bypass standard template normalization.

- **Learning Robust and Task-Invariant Functional Representation from fMRI through Siamese Self-Supervised Learning**  
  [paper](https://arxiv.org/abs/2605.28990) · *Jiyao Wang et al.* · arXiv 2026  
  A lightweight self-supervised fMRI representation learning framework using a Siamese architecture to learn task-invariant features.

- **PALM: Physically-Anchored Latent-timescale Mamba for Stable Representations under Distribution Shift**  
  [paper](https://arxiv.org/abs/2605.16351) · *Sangyoon Bae et al.* · arXiv 2026  
  A Mamba-based architecture that anchors latent timescales to physical units to prevent representation degradation under distribution shift.

- **A foundation model of vision, audition, and language for in-silico neuroscience**  
  [paper](https://arxiv.org/abs/2605.04326) · *Stéphane d'Ascoli et al.* · arXiv 2026 · [code](https://github.com/facebookresearch/tribev2)  
  A tri-modal foundation model that predicts high-resolution fMRI responses to video, audio, and text, enabling in-silico replication of neuroscience experiments.

- **Rhamba: Region-Aware Hybrid Attention-Mamba Framework for Self-Supervised Learning in Resting-State fMRI**  
  [paper](https://arxiv.org/abs/2605.01240) · *Pankaj Pandey et al.* · arXiv 2026  
  A region-aware self-supervised pretraining framework for resting-state fMRI that combines anatomically guided masking with hybrid Attention-Mamba architectures.

- **Brain-DiT: A Universal Multi-state fMRI Foundation Model with Metadata-Conditioned Pretraining**  
  [paper](https://arxiv.org/abs/2604.12683) · *Junfeng Xia et al.* · arXiv 2026 · [code](available)  
  A universal fMRI foundation model using metadata-conditioned diffusion pretraining across diverse brain states.

- **Meta-learning In-Context Enables Training-Free Cross Subject Brain Decoding**  
  [paper](https://arxiv.org/abs/2604.08537) · *Mu Nan et al.* · arXiv 2026 · [code](https://github.com/ezacngm/brainCodec)  
  A meta-learning framework for fMRI visual decoding that uses in-context learning to generalize across subjects and scanners without fine-tuning.

- **Can Natural Image Autoencoders Compactly Tokenize fMRI Volumes for Long-Range Dynamics Modeling?**  
  [paper](https://arxiv.org/abs/2604.03619) · *Peter Yongho Kim et al.* · arXiv 2026 · [code](https://github.com/beotborry/TABLeT)  
  A Transformer-based fMRI model that uses a pre-trained 2D natural image autoencoder to compress 3D volumes into compact tokens for long-range spatiotemporal modeling.

- **Predicting Neuromodulation Outcome for Parkinson's Disease with Generative Virtual Brain Model**  
  [paper](https://arxiv.org/abs/2603.29176) · *Siyuan Du et al.* · arXiv 2026  
  A generative fMRI foundation model that predicts neuromodulation outcomes in Parkinson's disease via individualized virtual brain simulations and counterfactual analysis.

- **Toward a Multi-View Brain Network Foundation Model: Cross-View Consistency Learning Across Arbitrary Atlases**  
  [paper](https://arxiv.org/abs/2603.20348) · *Jiaxing Xu et al.* · arXiv 2026 · [code](https://github.com/AngusMonroe/MV-BrainFM)  
  A multi-view fMRI foundation model that learns atlas-agnostic brain network representations using cross-view consistency and anatomical priors.

- **FCN-LLM: Empower LLM for Brain Functional Connectivity Network Understanding via Graph-level Multi-task Instruction Tuning**  
  [paper](https://arxiv.org/abs/2603.01135) · *Xingcan Hu et al.* · arXiv 2026  
  A framework that aligns fMRI-derived functional connectivity networks with LLMs via multi-scale encoding and multi-task instruction tuning for zero-shot brain attribute prediction.

- **Interpretable Cross-Network Attention for Resting-State fMRI Representation Learning**  
  [paper](https://arxiv.org/abs/2603.00786) · *Karanpartap Singh et al.* · arXiv 2026 · [code](https://github.com/su-karanps/BrainInterNet)  
  A network-aware self-supervised fMRI foundation model that uses structured masking and cross-attention to learn interpretable inter-network dependencies.

- **Diffusion-Guided Pretraining for Brain Graph Foundation Models**  
  [paper](https://arxiv.org/abs/2602.09437) · *Xinxu Wei et al.* · arXiv 2026  
  A diffusion-guided pretraining framework for brain graph and hypergraph foundation models that uses graph diffusion to improve augmentation, masking, and global structural aggregation.

- **Omni-fMRI: A Universal Atlas-Free fMRI Foundation Model**  
  [paper](https://arxiv.org/abs/2601.23090) · *Mo Wang et al.* · arXiv 2026 · [code](available)  
  An atlas-free fMRI foundation model that operates directly on voxel-level signals using a dynamic patching mechanism for scalable pretraining.

### 2025

- **SLIM-Brain: Adaptive Sparse Routing for Voxel-Level fMRI Foundation Models**  
  [paper](https://arxiv.org/abs/2512.21881) · *Mo Wang et al.* · arXiv 2025  
  An atlas-free fMRI foundation model using adaptive sparse routing to selectively process representative temporal windows and foreground voxels.

- **Brain-Semantoks: Learning Semantic Tokens of Brain Dynamics with a Self-Distilled Foundation Model**  
  [paper](https://arxiv.org/abs/2512.11582) · *Sam Gijsen et al.* · arXiv 2025 · [code](https://github.com/SamGijsen/Brain-Semantoks)  
  A self-supervised fMRI foundation model that uses a semantic tokenizer and self-distillation to learn abstract, stable representations of brain dynamics.

- **fMRI-LM: Towards a Universal Foundation Model for Language-Aligned fMRI Understanding**  
  [paper](https://arxiv.org/abs/2511.21760) · *Yuxiang Wei et al.* · arXiv 2025 · [code](https://github.com/yuxiangwei0808/fMRI-LM)  
  A three-stage foundation model that aligns fMRI brain activity with language using a neural tokenizer and a synthetic descriptive corpus for LLM adaptation.

- **BrainCSD: A Hierarchical Consistency-Driven MoE Foundation Model for Unified Connectome Synthesis and Multitask Brain Trait Prediction**  
  [paper](https://arxiv.org/abs/2511.05630) · *Xiongri Shen et al.* · arXiv 2025 · [code](https://github.com/SXR3015/BrainCSD)  
  A hierarchical Mixture-of-Experts (MoE) foundation model that synthesizes functional and structural connectomes from raw fMRI/dMRI to enable robust brain trait prediction under missing-modality settings.

- **Large Connectome Model: An fMRI Foundation Model of Brain Connectomes Empowered by Brain-Environment Interaction in Multitask Learning Landscape**  
  [paper](https://arxiv.org/abs/2510.18910) · *Ziquan Wei et al.* · arXiv 2025  
  A decoder-only fMRI foundation model that replaces self-supervised reconstruction with multitask learning on brain-environment interaction (BEI) phenotypic labels.

- **Scaling Vision Transformers for Functional MRI with Flat Maps**  
  [paper](https://arxiv.org/abs/2510.13768) · *Connor Lane et al.* · arXiv 2025 · [code](https://github.com/MedARC-AI/CortexMAE)  
  A self-supervised fMRI foundation model using cortical flat map projections and a masked autoencoder framework.

- **Adapting HFMCA to Graph Data: Self-Supervised Learning for Generalizable fMRI Representations**  
  [paper](https://arxiv.org/abs/2510.05177) · *Jakub Frac et al.* · arXiv 2025 · [code](https://github.com/fr30/mri-eigenencoder)  
  A self-supervised pretraining framework for fMRI functional connectivity graphs based on the Hierarchical Functional Maximal Correlation Algorithm (HFMCA).

- **Brain Harmony: A Multimodal Foundation Model Unifying Morphology and Function into 1D Tokens**  
  [paper](https://arxiv.org/abs/2509.24693) · *Zijian Dong et al.* · arXiv 2025 · [code](https://github.com/hzlab/Brain-Harmony)  
  A multimodal brain foundation model that unifies structural MRI and functional MRI into compact 1D tokens.

- **$i$MIND: Insightful Multi-subject Invariant Neural Decoding**  
  [paper](https://arxiv.org/abs/2509.17313) · *Zixiang Yin et al.* · arXiv 2025  
  A dual-decoding fMRI framework that disentangles subject-specific and object-specific neural representations for improved semantic and biometric decoding.

- **Brain Connectivity Network Structure Learning For Brain Disorder Diagnosis**  
  [paper](https://arxiv.org/abs/2509.16735) · *Dongdong Chen et al.* · arXiv 2025 · [code](https://github.com/neochen1/BCNSL)  
  A self-supervised framework that jointly learns optimal brain connectivity network structures and representations from fMRI data for generalized brain disorder diagnosis.

- **Whole-brain Transferable Representations from Large-Scale fMRI Data Improve Task-Evoked Brain Activity Decoding**  
  [paper](https://arxiv.org/abs/2507.22378) · *Yueh-Po Peng et al.* · arXiv 2025  
  A transformer-based model using spatial-temporal divided attention and contrastive learning to learn transferable whole-brain representations from large-scale fMRI data.

- **BrainSymphony: A parameter-efficient multimodal foundation model for brain dynamics with limited data**  
  [paper](https://arxiv.org/abs/2506.18314) · *Moein Khajehnejad et al.* · arXiv 2025  
  A lightweight, parameter-efficient multimodal foundation model that integrates fMRI time series and structural connectivity using a modular transformer-based architecture.

- **Towards a general-purpose foundation model for fMRI analysis**  
  [paper](https://arxiv.org/abs/2506.11167) · *Cheng Wang et al.* · arXiv 2025 · [code](https://github.com/CUHK-AIM-Group/NeuroSTORM)  
  NeuroSTORM is a general-purpose fMRI foundation model pre-trained on over 50,000 subjects to enable transferable analysis across diverse clinical and demographic tasks.

- **A Brain Graph Foundation Model: Pre-Training and Prompt-Tuning across Broad Atlases and Disorders**  
  [paper](https://arxiv.org/abs/2506.02044) · *Xinxu Wei et al.* · arXiv 2025  
  A graph-based fMRI foundation model pre-trained across multiple brain atlases and disorders using contrastive and masked autoencoder objectives.

- **Meta-Learning an In-Context Transformer Model of Human Higher Visual Cortex**  
  [paper](https://arxiv.org/abs/2505.15813) · *Muquan Yu et al.* · arXiv 2025 · [code](https://github.com/leomqyu/BraInCoRL)  
  A transformer-based framework that uses in-context learning to predict subject-specific fMRI voxel responses from a few examples without requiring fine-tuning.

- **Spatiotemporal Learning of Brain Dynamics from fMRI Using Frequency-Specific Multi-Band Attention for Cognitive and Psychiatric Applications**  
  [paper](https://arxiv.org/abs/2503.23394) · *Sangyoon Bae et al.* · arXiv 2025  
  A transformer-based fMRI foundation model that decomposes brain signals into frequency bands to capture scale-free spatiotemporal dynamics for psychiatric and cognitive prediction.

- **SIM: Surface-based fMRI Analysis for Inter-Subject Multimodal Decoding from Movie-Watching Experiments**  
  [paper](https://arxiv.org/abs/2501.16471) · *Simon Dahan et al.* · arXiv 2025 · [code](https://github.com/metrics-lab/sim)  
  A surface-based fMRI foundation model using tri-modal CLIP alignment for zero-shot inter-subject decoding of audio-visual stimuli.

### 2024

- **Decoding Visual Experience and Mapping Semantics through Whole-Brain Analysis Using fMRI Foundation Models**  
  [paper](https://arxiv.org/abs/2411.07121) · *Yanchen Wang et al.* · arXiv 2024  
  WAVE is a framework that utilizes pre-trained fMRI and image foundation models to decode visual semantics from whole-brain activity.

- **Brain-JEPA: Brain Dynamics Foundation Model with Gradient Positioning and Spatiotemporal Masking**  
  [paper](https://arxiv.org/abs/2409.19407) · *Zijian Dong et al.* · arXiv 2024 · [code](https://github.com/Eric-LRL/Brain-JEPA)  
  A non-generative fMRI foundation model using JEPA that predicts latent representations of brain activity to improve noise robustness and generalizability.

- **BrainMAE: A Region-aware Self-supervised Learning Framework for Brain Signals**  
  [paper](https://arxiv.org/abs/2406.17086) · *Yifan Yang et al.* · arXiv 2024 · [code](https://anonymous.4open.science/r/fMRI-State-F014)  
  A self-supervised fMRI representation learning framework using region-aware graph attention and masked autoencoding of ROI time-series.

- **The Wisdom of a Crowd of Brains: A Universal Brain Encoder**  
  [paper](https://arxiv.org/abs/2406.12179) · *Roman Beliy et al.* · arXiv 2024  
  A universal fMRI encoder that leverages a voxel-centric architecture to jointly train on diverse subjects and datasets for improved brain-encoding and transfer learning.

- **MindSemantix: Deciphering Brain Visual Experiences with a Brain-Language Model**  
  [paper](https://arxiv.org/abs/2405.18812) · *Ziqi Ren et al.* · arXiv 2024 · [code](https://github.com/ziqiren/MindSemantix)  
  An end-to-end brain-language model that decodes fMRI activity into natural language captions of visual experiences.

- **Uncovering cognitive taskonomy through transfer learning in masked autoencoder-based fMRI reconstruction**  
  [paper](https://arxiv.org/abs/2407.00033) · *Youzhi Qu et al.* · arXiv 2024  
  A masked autoencoder (MAE) framework for fMRI signal reconstruction used to quantify similarities between cognitive tasks via transfer learning.

- **MindEye2: Shared-Subject Models Enable fMRI-To-Image With 1 Hour of Data**  
  [paper](https://arxiv.org/abs/2403.11207) · *Paul S. Scotti et al.* · arXiv 2024 · [code](https://github.com/MindEye/MindEye2)  
  A shared-subject fMRI-to-image reconstruction model that enables high-fidelity visual decoding with only one hour of subject-specific training data.

- **Joint-Embedding Masked Autoencoder for Self-supervised Learning of Dynamic Functional Connectivity from the Human Brain**  
  [paper](https://arxiv.org/abs/2403.06432) · *Jungwon Choi et al.* · arXiv 2024  
  A self-supervised GNN framework for fMRI that learns high-level semantic representations of dynamic functional connectivity using a joint-embedding masked autoencoder.

- **BrainMass: Advancing Brain Network Analysis for Diagnosis with Large-scale Self-Supervised Learning**  
  [paper](https://arxiv.org/abs/2403.01433) · *Yanwu Yang et al.* · arXiv 2024  
  A large-scale self-supervised foundation model for fMRI-based brain network analysis using mask modeling and latent representation alignment.

### 2023

- **Meta Transfer of Self-Supervised Knowledge: Foundation Model in Action for Post-Traumatic Epilepsy Prediction**  
  [paper](https://arxiv.org/abs/2312.14204) · *Wenhui Cui et al.* · arXiv 2023  
  An fMRI foundation model using meta-learning and contrastive self-supervised learning to improve generalization from healthy controls to scarce clinical datasets for PTE prediction.

- **fMRI-PTE: A Large-scale fMRI Pretrained Transformer Encoder for Multi-Subject Brain Activity Decoding**  
  [paper](https://arxiv.org/abs/2311.00342) · *Xuelin Qian et al.* · arXiv 2023  
  A large-scale pretrained transformer encoder for fMRI that transforms brain activity into unified 2D representations to enable cross-subject decoding.

- **Spatio-Temporal Encoding of Brain Dynamics with Surface Masked Autoencoders**  
  [paper](https://arxiv.org/abs/2308.05474) · *Simon Dahan et al.* · arXiv 2023 · [code](https://github.com/metrics-lab/surface-masked-autoencoders)  
  A self-supervised framework using surface and video surface Masked Autoencoders to learn spatio-temporal representations of cortical fMRI signals.

- **Retinotopy Inspired Brain Encoding Model and the All-for-One Training Recipe**  
  [paper](https://arxiv.org/abs/2307.14021) · *Huzheng Yang et al.* · arXiv 2023  
  A comprehensive brain encoding model using a retinotopy-inspired architecture and an 'All-for-One' training recipe to unify diverse neuroimaging data.

- **Sequential Transfer Learning to Decode Heard and Imagined Timbre from fMRI Data**  
  [paper](https://arxiv.org/abs/2305.13226) · *Sean Paulsen and Michael Casey* · arXiv 2023  
  A sequential transfer learning framework using a transformer pre-trained on a 'Next Thought Prediction' task to decode musical timbre from fMRI data.

- **Self-Supervised Pretraining on Paired Sequences of fMRI Data for Transfer Learning to Brain Decoding Tasks**  
  [paper](https://arxiv.org/abs/2305.09057) · *Sean Paulsen and Michael Casey* · arXiv 2023  
  A self-supervised multitask pretraining framework for transformers on fMRI data to improve downstream brain decoding.

### 2022

- **Self-Supervised Learning of Brain Dynamics from Broad Neuroimaging Data**  
  [paper](https://arxiv.org/abs/2206.11417) · *Armin W. Thomas et al.* · arXiv 2022 · [code](available)  
  A self-supervised learning framework for fMRI that treats brain activity sequences like text to improve mental state decoding.

### 2021

- **Self-Supervised Transformers for fMRI representation**  
  [paper](https://arxiv.org/abs/2112.05761) · *Itzik Malkiel et al.* · arXiv 2021 · [code](https://github.com/GonyRosenman/TFF)  
  TFF is a self-supervised transformer framework for fMRI representation learning that operates on raw 3D volumes without requiring brain parcellation.

---

## fNIRS

[Browse all fNIRS papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/fnirs/).

### 2026

- **MtReNIRS: A Self-Supervised Foundation Model for Transferable Neurovascular Representations**  
  [paper](https://arxiv.org/abs/2610.36159) · *Tony Chae et al.* · arXiv 2026  
  A self-supervised fNIRS foundation model that uses montage-aware masked autoencoding to learn transferable neurovascular representations across diverse subjects and devices.

### 2025

- **An Interpretable Transformer-Based Foundation Model for Cross-Procedural Skill Assessment Using Raw fNIRS Signals**  
  [paper](https://arxiv.org/abs/2506.22476) · *A. Subedi et al.* · arXiv 2025  
  A transformer-based foundation model for fNIRS that enables cross-procedural skill assessment via self-supervised pretraining and parameter-efficient adaptation.

---

## Multimodal (2+ brain modalities)

Models pretrained across two or more brain-recording modalities. [Browse all Multimodal (2+ brain modalities) papers in the digest](https://iroblesrazzaq.github.io/brain-fm-digest/).

### 2026

- **Universal Brain Model: scaling a single architecture across recording devices `EEG` `MEG` `iEEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2612.34411) · *Hubert Banville et al.* · arXiv 2026 · [code](https://github.com/brain-fm/universal-brain-model)  
  A unified foundation model trained across five major brain recording modalities (EEG, MEG, iEEG, fMRI, fNIRS) using a shared transformer architecture.

- **UniBraD: A Unified Multimodal Multitask Framework for Non-invasive Brain Decoding `EEG` `MEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2612.34929) · *Yulin Zhou et al.* · arXiv 2026 · [code](https://github.com/Yulia-lin/UniBraD)  
  A unified multimodal multitask framework for decoding fMRI, EEG, and MEG signals into images and text using a shared generative backbone.

- **A generalisable foundation model of human electrophysiology with a shared cortical representation `EEG` `MEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2612.34320) · *Qinfan Xiao et al.* · arXiv 2026  
  BrainOmni2 is a self-supervised foundation model that learns a shared, cortically organized latent space across EEG, MEG, and iEEG without requiring biophysical source models.

- **A foundation model of visual brain activity across modalities and species `EEG` `MEG` `Spikes` `fMRI`**  
  [paper](https://arxiv.org/abs/2612.24909) · *Dongyang Li et al.* · arXiv 2026 · [code](https://neuroplato.github.io)  
  NeuroPlato is a unified foundation model that learns a shared representation space for any-to-any mapping between visual stimuli and neural recordings across seven modalities and three species.

- **Self-Supervised Learning with Recursive Quadrature Filters for Neural Time Series `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2611.26856) · *Mirko Morello et al.* · arXiv 2026  
  A compact, biologically motivated RQF encoder using self-supervised future-state prediction to achieve foundation-model performance with orders of magnitude fewer parameters.

- **iEEG Can Help EEG: Improving Clinical Scalp EEG Analysis through Intracranial Priors `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2611.20435) · *Xianglong Bao et al.* · arXiv 2026 · [code](https://github.com/Xianglong-Bao/ReBrain)  
  A framework that uses a frozen iEEG-trained signal-to-signal prior to reprogram and denoise scalp EEG for improved downstream analysis.

- **BrainCoT: A Multi-Task Zero-Shot Brain Signal Foundation Model with Neurometric-Anchored Chain-of-Thought Reasoning `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2611.09082) · *Yiyu Gui et al.* · arXiv 2026 · [code](https://github.com/5GYYYYY/BrainCoT)  
  A multi-task zero-shot brain signal foundation model that employs neurometric-anchored Chain-of-Thought reasoning for verifiable predictions.

- **iBrain: A Unified Foundation Model Reading the Brain from Surface to Spikes `iEEG` `Spikes`**  
  [paper](https://arxiv.org/abs/2609.06960) · *Ying Chen et al.* · arXiv 2026  
  iBrain is a unified foundation model that jointly learns from heterogeneous invasive neural recordings, including iEEG and intracortical spiking activity.

- **Leveraging unlabelled data for generalizable neural population decoding `iEEG` `Spikes`**  
  [paper](https://arxiv.org/abs/2607.14086) · *Ximeng Mao et al.* · arXiv 2026  
  MOJO is a joint SSL-SL training framework for spike-tokenizing models that leverages unlabelled neural data via masked autoencoding to improve decoding and generalizability.

- **SPOTR: Spatio-temporal Pooling One-Token Reconstruction for Universal Physiological Signal Self-supervised Learning `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2606.21973) · *Yiyu Gui et al.* · arXiv 2026 · [code](https://github.com/5GYYYYY/SPOTR)  
  A universal SSL framework for physiological signals using a single-token global bottleneck to prevent shortcut learning and an efficient spatiotemporal compaction module.

- **RECTOR: Masked Region-Channel-Temporal Modeling for Affective and Cognitive Representation Learning `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2606.15278) · *Jinhan Liu and Mahsa Shoaran* · arXiv 2026  
  A self-supervised framework for EEG and sEEG that learns adaptive functional brain regions through masked region-channel-temporal modeling.

- **Mind-Omni: A Unified Multi-Task Framework for Brain-Vision-Language Modeling via Discrete Diffusion `EEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2605.29591) · *Yizhuo Lu et al.* · arXiv 2026 · [code](https://github.com/ReedOnePeck/Mind-Omni)  
  A unified multi-task framework for fMRI encoding and decoding using a discrete diffusion paradigm and a novel brain tokenizer.

- **MindAlign: Bridging EEG, Vision, and Language for Zero-Shot Visual Decoding `EEG` `MEG`**  
  [paper](https://arxiv.org/abs/2605.24523) · *Zexuan Chen et al.* · arXiv 2026 · [code](https://github.com/anon-eeg/eeg_image_decoding)  
  A tri-modal contrastive framework that aligns EEG, images, and LLM-generated text for zero-shot visual decoding.

- **STEP: Scientific Time-Series Encoder Pretraining via Cross-Domain Distillation `EEG` `MEG` `iEEG` `Spikes`**  
  [paper](https://arxiv.org/abs/2603.18688) · *Chen Zhang et al.* · arXiv 2026  
  A cross-domain distillation framework that leverages foundation models from audio, general time series, and brain signals to create a unified encoder for scientific time series.

- **Brain-OF: An Omnifunctional Foundation Model for fMRI, EEG and MEG `EEG` `MEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2602.23410) · *Hanning Guo et al.* · arXiv 2026  
  A multimodal foundation model jointly pretrained on fMRI, EEG, and MEG using a shared semantic space and dual-domain reconstruction.

- **One Brain, Omni Modalities: Towards Unified Non-Invasive Brain Decoding with Large Language Models `EEG` `MEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2602.21522) · *Changli Tang et al.* · arXiv 2026  
  NOBEL is the first omni-modal brain foundation model that unifies EEG, MEG, and fMRI signals within a shared LLM semantic space for unified brain decoding.

- **A Pre-trained EEG-to-MEG Generative Framework for Enhancing BCI Decoding `EEG` `MEG`**  
  [paper](https://arxiv.org/abs/2602.06990) · *Zhuo Li and Shuqiang Wang* · arXiv 2026  
  A cross-modal generative framework that synthesizes MEG signals from EEG using a pre-trained EEG backbone to improve BCI decoding.

### 2025

- **Mitigating Subject Dependency in EEG Decoding with Subject-Specific Low-Rank Adapters `EEG` `MEG`**  
  [paper](https://arxiv.org/abs/2510.08059) · *Timon Klein et al.* · arXiv 2025 · [code](https://github.com/username/sulora)  
  SuLoRA enables foundation models for EEG by separating shared and subject-specific representations through low-rank adapters.

- **Cross-Modal Epileptic Signal Harmonization: Frequency Domain Mapping Quantization for Pre-training a Unified Neurophysiological Transformer `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2506.17068) · *Runkai Zhang et al.* · arXiv 2025  
  EpiNT is a unified Transformer-based foundation model for scalp EEG and iEEG analysis in epilepsy, utilizing frequency-domain vector quantization and masked autoencoding.

- **BrainOmni: A Brain Foundation Model for Unified EEG and MEG Signals `EEG` `MEG`**  
  [paper](https://arxiv.org/abs/2505.18185) · *Qinfan Xiao et al.* · arXiv 2025 · [code](https://github.com/OpenTSLab/BrainOmni)  
  BrainOmni is the first foundation model to jointly pretrain on EEG and MEG signals, enabling unified brain signal representation learning.

### 2024

- **Towards Neural Foundation Models for Vision: Aligning EEG, MEG, and fMRI Representations for Decoding, Encoding, and Modality Conversion `EEG` `MEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2411.09723) · *Matteo Ferrante et al.* · arXiv 2024  
  A multimodal framework that aligns EEG, MEG, and fMRI representations with CLIP image embeddings for visual decoding, encoding, and cross-modality conversion.

- **Multi-modal Cross-domain Self-supervised Pre-training for fMRI and EEG Fusion `EEG` `fMRI`**  
  [paper](https://arxiv.org/abs/2409.19130) · *Xinxu Wei et al.* · arXiv 2024  
  A self-supervised pre-training framework that fuses fMRI and EEG across spatial, temporal, and spectral domains using cross-domain and cross-modal contrastive losses.

- **FoME: A Foundation Model for EEG using Adaptive Temporal-Lateral Attention Scaling `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2409.12454) · *Enze Shi et al.* · arXiv 2024 · [code](https://github.com/1061413241/FoME)  
  FoME is a large-scale foundation model for EEG that uses adaptive temporal-lateral attention scaling to achieve state-of-the-art performance across multiple downstream tasks.

- **NeuroBind: Towards Unified Multimodal Representations for Neural Signals `EEG` `Spikes` `fMRI`**  
  [paper](https://arxiv.org/abs/2407.14020) · *Fengyu Yang et al.* · arXiv 2024  
  A unified representation framework that aligns multiple brain signal modalities (EEG, fMRI, calcium imaging, and spiking data) into a shared vision-language embedding space.

- **BrainWave: A Brain Signal Foundation Model for Clinical Applications `EEG` `iEEG`**  
  [paper](https://arxiv.org/abs/2402.10251) · *Zhizhang Yuan et al.* · arXiv 2024  
  A foundation model for both invasive (iEEG) and non-invasive (EEG) brain recordings pretrained on over 40,000 hours of data.
