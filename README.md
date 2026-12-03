# Hi there, I'm Petar 👋

**Exploring how the universe works through physics, mathematics and AI**

<div align="center">
  

[![University](https://img.shields.io/badge/🎓_MSc-Leiden_University-orange?style=flat-square)](https://www.universiteitleiden.nl/)
[![Field](https://img.shields.io/badge/🌌_Field-Astronomy-purple?style=flat-square)](#)
[![AI](https://img.shields.io/badge/🤖_AI-Machine_Learning-blue?style=flat-square)](#)
[![CV](https://img.shields.io/badge/👁️_Computer_Vision-green?style=flat-square)](#)

</div>

---

## 🔭 About Me

I'm an **Astronomy MSc student** at **Leiden University** with a strong foundation in physics, mathematics, and programming — and a deep passion for **artificial intelligence** and **machine learning**.

During my BSc in Astronomy (Physics), I pursued a personal minor in AI and complemented it with multiple extracurricular courses in machine learning and deep learning. This interdisciplinary focus has enabled me to bridge the gap between astrophysics and modern data-driven methods, combining astronomy with machine learning to tackle complex problems in astrophysics research.

## 🚀 Research & Projects
My undergraduate thesis involved a **computer vision project** using image-to-image translation to isolate AGN contributions from host galaxy light — essentially developing a deep learning alternative to GALFIT to better understand supermassive black hole feedback mechanisms. This work evolved into [**DRAGN**](https://github.com/Aureusa/DRAGN) 🐲, a modular deep learning framework for AGN subtraction.

My first MSc project was a **computer vision research project**, tackling **component association** in LOFAR radio survey data: the task of automatically reassembling radio components that source-finding software fragments into separate catalogue entries, back into their true parent sources. This work resulted in [**RaCUN**](https://github.com/Aureusa/racun) 🌀, an end-to-end Mask R-CNN-based pipeline that reframes component association as an image segmentation problem, along with a novel, model-agnostic evaluation framework for the task.

I am now starting my MSc thesis focused on **characterizing galaxy mergers directly from imaging data** using Deep Learning, targeting the Euclid survey. Mergers are a primary driver of galaxy evolution — reshaping morphology, triggering star formation, and fueling black hole growth — but robustly placing a galaxy along the merger process from imaging alone remains challenging due to projection effects, varying mass ratios, and observational noise. The project uses mock-Euclid images generated from the COLIBRE cosmological simulation to exploit its resolved merger histories for ground-truth labels, and proceeds in two stages: a discrete classifier sorting galaxies into merger-stage categories (pre-merger/pair, coalescence, post-merger, non-merging), and a continuous regression model estimating finer-grained merger progression (e.g. time-to/since-coalescence), alongside an investigation into estimating interaction disruptiveness — the degree of morphological perturbation caused by the merger.

Alongside my research I build open-source tools for doing this kind of work. [**skyhound**](https://github.com/Aureusa/skyhound) lets AI agents fetch astronomical data reliably and reproducibly, and I measured how much it helps with a graded evaluation of agent runs. [**optastra**](https://github.com/Aureusa/optastra) is the computer vision framework I wanted for my own projects: one where trying a new architecture or a new self-supervised pretraining method takes a new component, not a new training pipeline.

### Featured Projects
- 🔭 [**skyhound**](https://github.com/Aureusa/skyhound): an open-source toolbox (Python library, CLI and MCP server) that lets Claude and other AI agents retrieve astronomical data (cutouts, catalogues, PSFs) from Euclid, Gaia, MAST (HST, JWST, TESS), Pan-STARRS, the Legacy Surveys, VizieR, SIMBAD and any HiPS survey, with provenance and citation for every file. Released on [PyPI](https://pypi.org/project/skyhound/). In an evaluation on 19 realistic astronomy data tasks, Claude Code with skyhound scored 89/100 on average vs 62 without it.
- 🧩 [**optastra**](https://github.com/Aureusa/optastra): a modular PyTorch computer vision framework for research, where models are composed from backbones, necks, decoders and heads. It includes ResNet, ConvNeXt, EfficientNet and ViT backbones; Fast/Faster/Mask R-CNN and the DETR family (DETR, Conditional DETR, DAB-DETR); SimCLR and BYOL self-supervised pretraining; and multi-GPU training. Motivated by astronomy (survey-specific pretraining, e.g. for Euclid), but general-purpose.
- 🌀 [**RaCUN**](https://github.com/Aureusa/racun): Radio Component Unification via Neural networks, an end-to-end Mask R-CNN pipeline for automated radio component association on the LOFAR Two-metre Sky Survey, with a model-agnostic evaluation framework for the task
- 📷 [**dashcam-detector**](https://github.com/Aureusa/dashcam-detector): real-time object detection on a live dashcam feed with RT-DETRv2 (PyTorch/CUDA), streamed to a browser over the LAN, with benchmarks and a full test suite
- 🐲 [**DRAGN**](https://github.com/Aureusa/DRAGN): Deep Removal of AGN, a configuration-driven framework for AGN subtraction from galaxy images

### Other projects
- 🔬 [StatSigPy](https://github.com/Aureusa/StatSigPy): parameter estimation from noisy data with JAX (MLE, Fisher information, Cramér-Rao bound)
- 🤖 [llama-telegram-assistant](https://github.com/Aureusa/llama-telegram-assistant): Telegram assistant for email and calendar, built on Llama 3.3
- 📈 [Forecasting_Telegram_Bot](https://github.com/Aureusa/Forecasting_Telegram_Bot): cryptocurrency forecasting bot (discontinued after I found a backtesting error; kept public as a learning project)

## 💻 Technical Skills

- **Languages:** Python (advanced), with experience in scientific computing and ML frameworks
- **ML/DL:** PyTorch, JAX, scikit-learn, Detectron2; computer vision (detection, segmentation, image-to-image translation, transformers/DETR), self-supervised learning (SimCLR, BYOL)
- **AI agents:** MCP servers, agent skills, evaluating agents (task rubrics, automated grading checked against human scores)
- **Software engineering:** packaging and releasing to PyPI, testing (pytest, recorded HTTP responses), CI with GitHub Actions, type checking (mypy), Docker, Linux, Slurm/HPC
- **Astronomy data:** Euclid, Gaia, MAST (HST/JWST/TESS), LoTSS, VizieR/SIMBAD, TAP/ADQL, FITS/WCS, PSF modelling
- **Domains:** Computer vision, astronomical data processing, signal processing, AI model development

## 🌌 Interests

I enjoy working on complex scientific challenges where **data, code, and theory meet** — particularly interested in:
- Applying deep learning to astronomical data and large-scale surveys
- Computer vision for scientific image analysis
- Physics simulations and computational modeling
- Building robust, scalable ML pipelines for research
- Exploring new AI techniques across interdisciplinary domains
- Building AI-agent tools that make scientific data work faster and reproducible

## 🤝 Let's Connect!

I'm always open to **collaboration, internships, or research roles** that sit at the intersection of machine learning, physics, and space science. Feel free to explore my repositories or reach out!

📍 **Location:** The Hague, the Netherlands  
🎓 **Current:** MSc Astronomy @ Leiden University       
📫 **Email:** petarpenchev02@gmail.com
