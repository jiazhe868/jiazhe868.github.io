---
permalink: /
template: home.html
head_title: Zhe Jia · AI scientist and seismologist
description: >-
  Zhe Jia is a Research Assistant Professor at UT Austin. Research: language models from
  pretraining to reinforcement learning, sim-to-real models for sensor arrays, and the
  rupture of large earthquakes.

hero:
  eyebrow: AI scientist · Seismologist · UT Austin
  lead: >-
    I train machine learning models end to end, from data pipelines and pretraining to
    fine-tuning, reinforcement learning, and evaluation. I also build models for physical
    sensor data and study how large earthquakes rupture. I am a Research Assistant Professor
    at the [Institute for Geophysics](https://ig.utexas.edu), The University of Texas at Austin.
  buttons:
    - {label: The LLM lifecycle, url: /llm/}
    - {label: Earthquake gallery, url: /earthquakes/}
  photo: /assets/img/zhe_jia_portrait.webp
  photo_caption: At the University of Texas Institute for Geophysics.
  trace_caption: Ground motion at station IU.MAJO in Japan, 76° from the 2023 Mw 7.8 Turkey earthquake
  trace_note: vertical · 40 samples/s · 80 minutes · 0.05–8 Hz

llm:
  label: Language models
  title: The LLM lifecycle in four open repositories
  text: >-
    Four repositories cover pretraining, mid-training, fine-tuning, and reinforcement
    learning. The work starts with a 113M-parameter GPT on two GPUs and ends with Qwen3.5-9B
    on a 24-GPU cluster. Every number is measured, and each write-up records its failures
    with the evidence.
  stages:
    - label: Stage 1 · Pretraining
      title: nanoGPT-Seis
      repo: jiazhe868/nanogpt-seis
      url: /llm/#stage-1-pretraining
      text: >-
        A 113M-parameter GPT, pretrained from scratch on earthquake science and general
        text. The repository holds the crawler, MinHash deduplication, a BPE tokenizer, a
        GQA and RoPE decoder, two-GPU DDP training, and a scaling-law sweep.
      facts:
        - [Parameters, 113M]
        - [Corpus, 822.7M tokens]
        - [Hardware, "2× A30, 6.5 h"]
        - [Optimal size, "N ∝ C<sup>0.69</sup>"]
      links:
        - {label: Code, url: "https://github.com/jiazhe868/nanogpt-seis", icon: github}
        - {label: Model, url: "https://huggingface.co/jiazhe868/nanogpt_seis", icon: hf}
        - {label: Write-up, url: "/llm/#stage-1-pretraining", icon: arrow}
    - label: Stage 2 · Post-training at 113M
      title: nanoGPT-Seis-Posttrain
      repo: jiazhe868/nanogpt-seis-posttrain
      url: /llm/#stage-2-post-training-at-113m
      text: >-
        SFT and GRPO-style RL with programmatic verifiers, followed by executed equations:
        the model writes the derivation and an interpreter does the arithmetic. Held-out
        accuracy on numerical seismology questions rose from 4.7% to 27.9%.
      facts:
        - [Held-out accuracy, 4.7% → 27.9%]
        - [Lead over Qwen3.5-2B, +10.4 points]
        - [Teacher, Qwen3.8-27B on 2 GPUs]
        - [Pitfalls documented, "15"]
      links:
        - {label: Code, url: "https://github.com/jiazhe868/nanogpt-seis-posttrain", icon: github}
        - {label: Model, url: "https://huggingface.co/jiazhe868/nanogpt_seis_posttrain", icon: hf}
        - {label: Write-up, url: "/llm/#stage-2-post-training-at-113m", icon: arrow}
    - label: Stage 3 · Mid-training
      title: qwen-midtrain
      repo: jiazhe868/qwen-midtrain
      url: /llm/#stage-3-mid-training-qwen35
      text: >-
        A study of mid-training on the Qwen3.5 base models from 0.8B to 9B. Public text
        improved no model. Worked solutions from a 27B teacher raised few-shot scores at
        every size, and the gain after a fine-tune shrank as the model grew.
      facts:
        - [Model sizes, "0.8B, 2B, 4B, 9B"]
        - [Teacher solutions kept, "45,177"]
        - ["GSM8K gain, few-shot", "+6.8, +4.3, +1.4, +5.3"]
        - ["GSM8K gain, fine-tuned", "+5.7, +5.6, +2.4, −0.1"]
      links:
        - {label: Code, url: "https://github.com/jiazhe868/qwen-midtrain", icon: github}
        - {label: Data, url: "https://huggingface.co/datasets/jiazhe868/qwen-midtrain-data", icon: data}
        - {label: Checkpoints, url: "https://huggingface.co/jiazhe868/qwen-midtrain-checkpoints", icon: hf}
        - {label: Write-up, url: "/llm/#stage-3-mid-training-qwen35", icon: arrow}
    - label: Stage 4 · Post-training at 9B
      title: qwen-seis-posttrain
      repo: jiazhe868/qwen-seis-posttrain
      url: /llm/#stage-4-post-training-qwen35-9b
      text: >-
        Full-parameter SFT and multi-task RL of Qwen3.5-9B with verl, Megatron, and vLLM on
        8 nodes of 3 A100 GPUs. The first RL run collapsed after step 20. A redesigned run
        trained for 110 steps and raised the hardest test set from 68.1 to 86.5.
      facts:
        - [D-Num-hard, 62.0 → 86.5]
        - [GPQA Diamond, 56.6 → 77.5]
        - [Tokens per answer, −65%]
        - [Cluster, 24 × A100-40GB]
      links:
        - {label: Code, url: "https://github.com/jiazhe868/qwen-seis-posttrain", icon: github}
        - {label: Model, url: "https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-RL-v2", icon: hf}
        - {label: Write-up, url: "/llm/#stage-4-post-training-qwen35-9b", icon: arrow}
  more: {label: Read the full write-up, url: /llm/}

features:
  - id: sensoformer
    label: Scientific machine learning
    title: Sensoformer
    text: >-
      Sensoformer is a set transformer. It reads seismograms from any set of stations and
      returns an earthquake's magnitude and focal mechanism in one forward pass.
      Physics-structured domain randomization lets it learn from 100,000 simulations and
      transfer to real data.
    points:
      - "**19.7°** median error on held-out real earthquakes, equal to the uncertainty of the catalog labels"
      - "**78%** smaller gap between simulated and real embeddings after domain randomization"
      - "**10%** of the real labels beat a model trained from scratch on all of them"
      - "**+31.8%** more reliable focal mechanisms across the Southern California catalog"
    image: /assets/img/sensoformer/architecture.webp
    image_caption: The Sensoformer architecture and its two-stage training pipeline.
    links:
      - {label: Project page, url: /sensoformer/}
      - {label: arXiv, url: "https://arxiv.org/abs/2601.06320"}
      - {label: Code, url: "https://github.com/jiazhe868/Sensoformer"}
  - id: submit
    flip: true
    label: Earthquake source inversion
    title: SubMIT
    text: >-
      SubMIT describes a large earthquake as a few subevents and finds them with Bayesian
      sampling. It is the method behind my studies of the Fiji, Ridgecrest, South Sandwich
      Islands, Noto, and Calama earthquakes. One command goes from downloaded waveforms to
      subevent models with uncertainties.
    points:
      - "**Parallel MCMC** over the time, location, depth, and duration of each subevent, with moment tensors solved exactly"
      - "**The Akaike criterion** selects the number of subevents. An extra subevent must lower the misfit by about 5%."
      - "**Teleseismic and regional** waveforms, with exact timing for each subevent"
    image: /assets/img/submit/concept.webp
    image_caption: The 2025 Kamchatka earthquake as seven subevents, and how stations in different directions see them.
    links:
      - {label: About SubMIT, url: /submit/}
      - {label: Code, url: "https://github.com/jiazhe868/SubMIT"}

quakes:
  label: Earthquake research
  title: How large earthquakes break
  text: >-
    The gallery summarizes my earthquake studies in plain language, from the 2023 Turkey
    doublet to deep earthquakes 600 km below Fiji. Each entry shows figures from the paper.
  ids: [turkey2023, calama2024, deepeq2025, sandwich2021, fiji2018, ridgecrest2020, noto2024, ridgecrest2019]
  more: Open the earthquake gallery

code:
  label: Open source
  title: Code and models
  text: >-
    All of the code is public on [GitHub](https://github.com/jiazhe868). Model weights and
    datasets are on [Hugging Face](https://huggingface.co/jiazhe868).
  repos:
    - name: nanogpt-seis
      url: https://github.com/jiazhe868/nanogpt-seis
      area: Language models
      text: A 113M-parameter GPT for earthquake science, pretrained from scratch, with every step from the crawler to a scaling-law sweep.
    - name: nanogpt-seis-posttrain
      url: https://github.com/jiazhe868/nanogpt-seis-posttrain
      area: Language models
      text: SFT, GRPO-style RL, and executed equations for the 113M model, with 15 documented pitfalls.
    - name: qwen-midtrain
      url: https://github.com/jiazhe868/qwen-midtrain
      area: Language models
      text: A mid-training study of the Qwen3.5 base models from 0.8B to 9B, on public text and on distilled solutions.
    - name: qwen-seis-posttrain
      url: https://github.com/jiazhe868/qwen-seis-posttrain
      area: Language models
      text: SFT and multi-task RL of Qwen3.5-9B on a 24-GPU cluster with verl, Megatron, and vLLM.
    - name: Sensoformer
      url: https://github.com/jiazhe868/Sensoformer
      area: Machine learning
      text: A set transformer for earthquake magnitude and focal mechanism, pretrained on simulations.
    - name: SubMIT
      url: https://github.com/jiazhe868/SubMIT
      area: Earthquake sources
      text: Bayesian subevent inversion of large earthquakes from teleseismic and regional waveforms.
    - name: EGF-Directivity-Analysis
      url: https://github.com/jiazhe868/EGF-Directivity-Analysis
      area: Earthquake sources
      text: Rupture directivity of small earthquakes from energy envelopes and empirical Green's functions.
    - name: source_time_function_deconvolution
      url: https://github.com/jiazhe868/source_time_function_deconvolution
      area: Earthquake sources
      text: Source time functions from empirical Green's functions by non-negative deconvolution.

about_title: Research and background
news_title: Recent
news_limit: 6
---

I am a Research Assistant Professor at the University of Texas Institute for Geophysics (UTIG). My group works on machine learning for physical systems and on earthquake physics. I joined UT Austin in 2024. Before that, I was a Cecil H. and Ida M. Green Postdoctoral Fellow at Scripps Institution of Oceanography, UC San Diego. I received my PhD in geophysics from Caltech in 2022. My BS and MS are from the University of Science and Technology of China, where I studied in the School for the Gifted Young.

My current work is on language models and scientific machine learning. It covers the pretraining, mid-training, and post-training of LLMs, sim-to-real learning for sensor arrays, and neural surrogates for physical simulations. My earthquake research uses Bayesian inversion, high-performance computing, and dynamic rupture simulation to work out how large earthquakes start, grow, and stop. My publications include 23 papers and preprints, two of them in *Science*, with more than 1,300 citations.

I teach Environmental and Earthquake Seismology and Frontiers in Earthquake Physics at UT Austin, and I advise PhD students and postdocs. [Teaching and mentoring](/teaching/) · [Publications](/publications/) · [CV](/assets/pdf/CV_Zhe.pdf)
