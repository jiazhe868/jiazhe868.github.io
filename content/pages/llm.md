---
title: Language models
permalink: /llm/
template: page.html
toc: true
eyebrow: Language models
heading: The LLM lifecycle, stage by stage
description: >-
  Four open repositories cover the stages of a language model: pretraining and post-training
  of a 113M-parameter GPT, a mid-training study of Qwen3.5 from 0.8B to 9B, and SFT and RL
  of Qwen3.5-9B on a 24-GPU cluster.
lead: >-
  Four open repositories cover the stages of a language model: data collection, tokenizer,
  pretraining, mid-training, supervised fine-tuning, reinforcement learning with verifiable
  rewards, tool use, and evaluation. The first two train and post-train a 113M-parameter
  GPT on two GPUs. The other two work on Qwen3.5: a mid-training study from 0.8B to 9B
  parameters, and SFT and RL of the 9B model on 24 A100 GPUs. Every number below was
  measured. Each write-up records the failures next to the results.
links:
  - label: nanoGPT-Seis
    url: https://github.com/jiazhe868/nanogpt-seis
    icon: github
  - label: nanoGPT-Seis-Posttrain
    url: https://github.com/jiazhe868/nanogpt-seis-posttrain
    icon: github
  - label: qwen-midtrain
    url: https://github.com/jiazhe868/qwen-midtrain
    icon: github
  - label: qwen-seis-posttrain
    url: https://github.com/jiazhe868/qwen-seis-posttrain
    icon: github
  - label: Models on Hugging Face
    url: https://huggingface.co/jiazhe868
    icon: hf
---

## Overview

I wanted to understand each stage of a modern language model, so I built each one and measured it. Three of the four projects work in earthquake science. The domain gives a test that is easy to score: can the model solve quantitative seismology problems from papers it has never seen? The mid-training study uses public math and code benchmarks.

{{ m.flow([
  {'tag': 'Data', 'title': 'Crawl and clean', 'text': '533k documents, MinHash dedup'},
  {'tag': 'Tokens', 'title': 'BPE tokenizer', 'text': 'byte-level, 16,384 tokens'},
  {'tag': 'Pretrain', 'title': '113M decoder', 'text': 'GQA, RoPE, 4096 context'},
  {'tag': 'Mid-train', 'title': 'Qwen3.5, 0.8B–9B', 'text': 'public text, distilled solutions'},
  {'tag': 'SFT', 'title': 'Fine-tune', 'text': 'teacher-written solutions'},
  {'tag': 'RL', 'title': 'GRPO', 'text': 'programmatic verifiers'},
  {'tag': 'Tools', 'title': 'Executed equations', 'text': 'an interpreter computes'},
  {'tag': 'Eval', 'title': 'Frozen tests', 'text': 'paired bootstrap intervals'},
]) }}

{{ m.metrics([
  ('113M', 'parameters, pretrained from scratch on 822.7M tokens in 6.5 hours'),
  ('4.7 → 27.9%', 'held-out accuracy of the 113M model through post-training'),
  ('+5.7 → −0.1', 'GSM8K points from mid-training after a fine-tune, from 0.8B to 9B'),
  ('62.0 → 86.5', 'Qwen3.5-9B on the hardest seismology test set after SFT and RL'),
], cols=4) }}

## Stage 1 · Pretraining

[nanoGPT-Seis](https://github.com/jiazhe868/nanogpt-seis) pretrains a small GPT for earthquake science. The repository covers each stage in order, with code and measured numbers: the crawler, the cleaning step, the tokenizer, the model, distributed training, inference, and a scaling-law sweep. The checkpoint is on [Hugging Face](https://huggingface.co/jiazhe868/nanogpt_seis).

{{ m.fig('/assets/img/llm/pretrain-workflow.webp', 'The pretraining pipeline: six free data sources, the crawler, the cleaning and deduplication steps, a 16k BPE tokenizer, a 113M-parameter decoder, two-GPU training, and inference with a KV cache.', wide=True) }}

### Data

The corpus combines earthquake-science text with general text. Open-access papers come from Crossref and Unpaywall (11 journals and a broad pool), together with arXiv and EarthArXiv preprints, Wikipedia pages about earthquakes, and the Earthquake Insights newsletter. Wikipedia and FineWeb-Edu add general prose. Every PDF is validated before text extraction, because many links labeled open access return small anti-bot pages.

The cleaning step normalizes the text and drops short, non-alphabetic, and non-English documents. Deduplication runs from the cheapest test to the most expensive: document id, exact hash, then MinHash with locality-sensitive hashing (128 permutations, word 5-grams, threshold 0.7). Documents are processed longest first, so the most complete copy of a paper survives. The final corpus has 533,248 documents, 485.7M words, and 822.7M training tokens, about 24% domain text and 76% general text.

### Tokenizer and model

The tokenizer is a byte-level BPE with 16,384 tokens, trained on the training split only. A small vocabulary keeps the tied embedding matrix at about 11% of the parameters, and common domain terms such as *earthquake* and *subduction* become single tokens.

The model is a Llama-style decoder with 113M parameters: 16 layers, width 768, grouped-query attention with 12 query heads and 4 key-value heads, rotary position embeddings, RMSNorm, SwiGLU, tied embeddings, and a 4096-token context. Grouped-query attention makes the KV cache three times smaller. Attention runs through PyTorch's fused FlashAttention kernel, and a tiled FlashAttention written from scratch in the repository matches it to about 1e‑15.

{{ m.figrow([
  {'src': '/assets/img/llm/pretrain-architecture.webp', 'caption': 'The decoder: 16 pre-norm blocks with grouped-query attention, RoPE, and SwiGLU.'},
  {'src': '/assets/img/llm/pretrain-embeddings.webp', 'caption': 'After pretraining, seismology terms and everyday words occupy separate regions of the embedding space.'},
]) }}

### Training

The run uses PyTorch DDP on two NVIDIA A30 GPUs (24 GB each), bf16, and `torch.compile`. Each step processes 393,216 tokens: 4 sequences of 4096 tokens per GPU, 12 accumulation steps, and 2 GPUs. AdamW (β = 0.9, 0.95; weight decay 0.1) warms up for 400 steps to a learning rate of 3e‑4 and follows a cosine schedule to 3e‑5. The run takes 8,000 steps, about 3.8 epochs, in 6.5 hours. The first loss was 9.85, close to the expected ln(16384) = 9.70, a quick check that the model and the loss are wired correctly.

I measured memory with a short probe before the long run. Weights, gradients, and Adam state take 1.8 GB, and activations at 4 sequences per GPU raise the peak to 15.2 GB. A batch of 8 runs out of memory. With more gradient accumulation the same 393,216-token step fits on a 16 GB card (8.9 GB peak) or a 12 GB card (5.3 GB).

### Results

Fluency is measured in bits per byte, which does not depend on the tokenizer. A first model trained only on papers wrote repetitive text outside the style of a paper. General text in the corpus lowered bits per byte on held-out Wikipedia and web text from 1.527 to 0.997, 35% lower, and raised it on earthquake papers from 0.78 to 0.95. The fluent mixed model is the right starting point for fine-tuning.

A longer context also helped. With the data held fixed, a 4096-token context gave a perplexity of 9.74, against 10.93 at 1024 tokens. That is about 11% lower, for about 26% more compute per step. The model uses that context: loss on tokens at positions 2048 to 4096 is 25% lower than on the first 64 tokens of a window. At inference, a KV cache gives about 176 ms to the first token and a steady 83 tokens per second up to the full context. Greedy decoding with and without the cache gives identical output.

{{ m.figrow([
  {'src': '/assets/img/llm/pretrain-bpb.webp', 'caption': 'Bits per byte for the domain-only model (v1) and the mixed model (v2). General text gets 35% cheaper to encode, and paper text 22% more expensive.'},
  {'src': '/assets/img/llm/pretrain-context.webp', 'caption': 'Loss by position in the 4096-token window. Tokens late in the window are predicted 25% better than the first 64.'},
]) }}

### Scaling laws

To check whether 113M parameters suits the compute budget, I ran an IsoFLOP sweep: 25 runs over 7 model sizes (0.74M to 122M non-embedding parameters) and 5 compute budgets (6e15 to 5.4e17 FLOPs). All runs use Maximal Update Parametrization (muP), so one base learning rate transfers across widths and tuning does not confound the comparison. For each budget, a parabola fit to loss against log model size gives the compute-optimal size.

The compute-optimal model size grows as C<sup>0.69</sup> and the data as C<sup>0.31</sup>. The size exponent is steeper than the Chinchilla value of about 0.5, so at this scale an undersized model costs more than an undertrained one. The 113M production run sits at 0.86 times the extrapolated compute-optimal size.

{{ m.fig('/assets/img/llm/pretrain-scaling.webp', 'Left: validation loss against model size for five compute budgets, with the optimum circled. Right: compute-optimal size against compute, N<sub>opt</sub> ∝ C<sup>0.69</sup>. The star marks the 113M run.', wide=True) }}

{{ m.lessons([
  ('Compare models with different tokenizers in bits per byte.', 'Perplexity depends on the vocabulary. Bits per byte made the domain-only and mixed models comparable.'),
  ('Store tokens independently of the context length.', 'The 1024 versus 4096 comparison needed no re-tokenization, so it was cheap to run.'),
  ('Probe memory before a long run.', 'The fixed state was 1.8 GB and the measured peak was 15.2 GB. Estimates of activation memory were less reliable than a ten-minute probe.'),
  ('Use muP for size sweeps.', 'One base learning rate transferred to every width, which removed tuning as a confound in the scaling fit.'),
  ('Check that the GPU is visible.', 'A PyTorch build for a newer CUDA than the driver reports no GPU and silently trains on the CPU.'),
]) }}

## Stage 2 · Post-training at 113M

[nanoGPT-Seis-Posttrain](https://github.com/jiazhe868/nanogpt-seis-posttrain) turns the pretrained base into a model that answers quantitative seismology questions. All of it runs on the same two A30 GPUs. So does the teacher, Qwen3.8-27B, served with vLLM in FP8. The main test set has 153 numerical questions from papers never used in fine-tuning. An answer counts as correct within 5%, each model gets 6 seeds × 4 samples, and comparisons use paired bootstrap confidence intervals. The weights are on [Hugging Face](https://huggingface.co/jiazhe868/nanogpt_seis_posttrain).

{{ m.fig('/assets/img/llm/post-workflow.webp', 'The post-training phases with format compliance and held-out accuracy. The last box uses a majority vote over 8 samples. The others are single samples.', wide=True) }}

{{ m.fig('/assets/img/llm/post-stage-outputs.webp', 'One question answered at each phase. The base model continues the paper. After SFT it finds the method and does not finish. After GRPO it states the answer. The executed-equation model writes the derivation as equations that an interpreter runs, and 8 of 8 samples agree.', wide=True) }}

### SFT and GRPO

The SFT corpus has 15,659 question-answer pairs, and 14,068 of them are used for training. The teacher wrote 17,289 pairs from papers. Filters for contamination, phantom citations, off-domain content, and malformed tags kept 4,667. Another 2,549 rewrites, 4,034 pairs on fundamentals, and 4,409 pairs on historical earthquakes complete the corpus. Splits are made by source paper, and the test set is pinned by hash. After SFT, 71% of answers were well formed and 4.7% were correct.

The RL stage is a GRPO-style method with programmatic verifier rewards for the numerical answer, key concepts, format, echoes of the prompt, phantom citations, length, and termination. Each update uses 8 samples for each of 32 prompts, group-mean baselines scaled by one standard deviation pooled over the batch, and a KL penalty. Format compliance rose from 71% to 98% within 20 steps. Accuracy moved from 4.7% to 6.1%, and on the 92 questions outside the RL prompt pool the change was not statistically resolved (+0.8 points, 95% CI −0.5 to +2.1).

### Executed equations

Arithmetic was the bottleneck. The model learned to call a calculator tool in 93% of answers, and accuracy stayed flat. I then trained the model to write the whole derivation as equations that a restricted interpreter executes, and the final answer is written from the interpreter's result. Equations in the notation of the papers the model was pretrained on, such as `M0 = 10^(1.5*Mw + 9.1) [N m]`, ran more often than Python (75% of programs against 58%) and gave 17.8% accuracy against 11.3%, with 29% less data. With 105k teacher-written solutions, each kept only if its execution reproduces the label, held-out accuracy reached 19.7%.

### More data, fresh problems, and a vote

Later rounds had the teacher write real-style problems from 40,000 unused corpus excerpts, with each label verified by execution or a blind re-solve. They also added 1.57B tokens of math and STEM mid-training and one fine-tune on 279,929 rows. Accuracy reached 25.5%. GRPO on 2,082 problems held out of fine-tuning raised accuracy on 300 new problems by 2.9 points (95% CI +0.6 to +5.4), and on the 153 held-out questions the change was within noise. A majority vote over 8 executed answers gives the deployed model's 27.9%.

{{ m.ladder([
  ('SFT', 'prose answers', 4.7),
  ('+ GRPO', 'format reward', 6.1),
  ('Executed equations', 'paper notation, 105k solutions', 19.7),
  ('+ GRPO on the corpus', 'problems from unused excerpts', 22.0),
  ('Real-style data', 'one-stage fine-tune, mid-trained base', 25.5),
  ('+ GRPO on fresh problems', 'held out of fine-tuning', 26.4),
  ('+ vote@8', 'deployed model', 27.9, 'best'),
  ('Qwen3.8-27B teacher', 'reference, blind, single answer', 49.7, 'ref'),
], max=50, foot='Held-out accuracy (correct within 5%) on 153 numerical questions from papers never used in fine-tuning.') }}

With one executed answer per question, scored within 1%, the 113M model gets 22.6% of the held-out set. Qwen3.5-0.8B gets 3.1%, Qwen3.5-2B 12.3%, Qwen3.5-4B 30.4%, and Qwen3.5-9B 44.4%. The 113M model is 10.4 points ahead of the 2B model (95% CI +4.1 to +16.7) and uses about 190 times less compute per answer than the 9B model.

{{ m.fig('/assets/img/llm/post-general-models.webp', 'The 113M model against general Qwen models with one executed answer per question, and the share of key concepts named at equal answer length.', wide=True) }}

### What RL transferred

A transfer study explains why single GRPO steps were hard to resolve on held-out questions. On its own practice problems, GRPO raised accuracy from 48.8% to 85.4% in 75 steps. On other questions, the gain grew with similarity to the nearest trained problem: +27.2 points at similarity 0.5 and above, and close to zero below 0.2. Real held-out questions have a median similarity of 0.23 to 0.27 to the RL pools. Repeated samples show the same pattern: pass@1 rose from 24.0% to 25.0% and pass@64 went from 64.7% to 62.1%, so RL sharpened skills the model already had.

{{ m.fig('/assets/img/llm/post-transfer.webp', '(a) Accuracy before and after GRPO on trained problems, other papers, and real held-out questions. (b) The gain grows with similarity to a trained question. (c, d) How program validity and log-probabilities changed.', wide=True) }}

### Measurement pitfalls

The repository's [PITFALLS.md](https://github.com/jiazhe868/nanogpt-seis-posttrain/blob/main/PITFALLS.md) records 15 failures in detail, and almost all of them are measurement problems. Four examples:

{{ m.figrow([
  {'src': '/assets/img/llm/post-pitfall-leakage.webp', 'caption': '**Leakage.** A pair-level split put every validation source paper in training. 39% of an apparent gain came from the leak.'},
  {'src': '/assets/img/llm/post-pitfall-circular.webp', 'caption': '**Circular evaluation.** A +590% reward headline was 73% format compliance. Held-out accuracy did not change significantly.'},
  {'src': '/assets/img/llm/post-pitfall-decoding.webp', 'caption': '**Decoder settings.** A repetition penalty of 1.2, up from 1.05, doubled SFT accuracy and flipped the sign of the SFT-to-RL comparison.'},
  {'src': '/assets/img/llm/post-pitfall-metric.webp', 'caption': '**Metric floor.** Under the first scoring rule, a blind spray of numbers beat the trained model. The fixed rule has a 5.9% floor and an 86.1% ceiling.'},
], wide=True) }}

## Stage 3 · Mid-training Qwen3.5

[qwen-midtrain](https://github.com/jiazhe868/qwen-midtrain) studies mid-training on the Qwen3.5 base models with 0.8B, 2B, 4B, and 9B parameters. A mid-training stage sits between pretraining and post-training. The model reads a chosen mixture of text, and the goal is a better starting point for post-training. The study ran on four A100 40 GB GPUs of a workstation and on A100 nodes of a Slurm cluster. The [training data](https://huggingface.co/datasets/jiazhe868/qwen-midtrain-data) and the [checkpoints](https://huggingface.co/jiazhe868/qwen-midtrain-checkpoints) are on Hugging Face.

{{ m.fig('/assets/img/llm/mid-scaling-gains.webp', 'Gain from mid-training on distilled solutions at each model size, with 95% intervals. Left: the model is tested directly, with a few solved examples in the prompt. Right: the model is tested after a short, fixed fine-tune. On the right, the GSM8K gain shrinks from about 6 points at 0.8B and 2B to 2.4 at 4B and zero at 9B.', wide=True) }}

### Why a released model is hard to improve

A released base model resists improvement for three reasons. First, Qwen3.5 has probably read the public text already. Second, its pretraining ended with a learning rate near zero, and the weights settled into a stable state. New training has to raise the learning rate again, and larger updates can push the model out of that state. Third, small gains are easy to measure wrongly. Loss on held-out text moves in every run and says little about what post-training can reach.

### Two tests for every model

Every model is measured in two ways. The few-shot test asks the model directly, with a few solved examples in the prompt, on the full test sets of GSM8K, MATH-500, HumanEval, and MBPP. SVAMP and ASDiv-A add word problems from other authors. The second test is a short, fixed fine-tune, the generic probe: two passes over 6,842 instruction conversations with no math problem and no tested task. It is closer to how a base model is used. After the fine-tune, the model answers each test question 16 times. Every result is a difference from the same model before mid-training, with a 95% interval. Five multiple-choice sets and TriviaQA check that the model keeps its general knowledge.

### Public text

The first experiments used public text: 11 sources with 4.97B training tokens, among them math web pages, question-answer pairs, Wikipedia, textbooks, papers, and code. An 18-run orthogonal design screened seven mixture factors at 40M tokens on the 0.8B model. Later runs used 100M and 300M tokens at the four sizes and one billion tokens at 0.8B.

No mixture of public text improved any model. At 300M tokens on the 0.8B model, a peak learning rate of 1e‑5 lowered few-shot GSM8K from 42.7 to 40.1. A rate of 3e‑5 lowered it to 33.5, and 1e‑4 to 18.4. A control run on general text alone at 3e‑5 lowered it to 28.2, so the updates themselves cause the damage. At 3e‑6 the damage disappeared, and so did any gain: GSM8K changed by +0.7 points (95% interval −1.5 to +2.8). After the fine-tune, the runs at 3e‑6 lowered MATH-500 at each of the four sizes, by 1.9 to 4.6 points. Weight averaging with the base model repaired most of the damage of a 1e‑5 run and added no skill.

{{ m.fig('/assets/img/llm/mid-learning-rate.webp', 'The 0.8B model after 300M tokens of public text, against the base model, by peak learning rate. Left: few-shot accuracy on four tests. Right: knowledge.', wide=True) }}

### Distilled solutions

The second kind of data came from a stronger model. Qwen3.8-27B, the teacher, wrote step-by-step solutions to the training problems of GSM8K and MATH: 8 attempts per GSM8K problem and 4 per MATH problem, 86,108 attempts in all. An attempt counts only if it finished and its final answer equals the reference answer. At most four different solutions per problem are kept. The result is 45,177 solutions of 11,915 problems, 23.2M tokens. A contamination check against every test question and few-shot example excludes 482 of them. The solutions take 40% of a 100M-token mixture, trained at a peak learning rate of 3e‑6.

{{ m.table(['Model', 'GSM8K, few-shot', 'SVAMP, few-shot', 'GSM8K, fine-tuned', 'MATH-500, fine-tuned'], [
  ['0.8B', '**+6.8** [+4.3, +9.3]', '+1.6 [−1.2, +4.5]', '**+5.7** [+3.3, +8.1]', '+0.3 [−1.1, +1.7]'],
  ['2B', '**+4.3** [+2.0, +6.8]', '**+3.4** [+1.0, +5.9]', '**+5.6** [+3.2, +7.9]', '**+7.6** [+5.8, +9.3]'],
  ['4B', '+1.4 [−0.5, +3.3]', '+1.4 [−0.5, +3.2]', '**+2.4** [+0.9, +4.0]', '**+3.0** [+1.4, +4.7]'],
  ['9B', '**+5.3** [+3.7, +6.9]', '**+5.1** [+3.3, +6.9]', '−0.1 [−1.3, +1.0]', '0.0 [−1.3, +1.4]'],
], num_cols=[1, 2, 3, 4], wide=True) }}

The table shows each distilled model minus its base model, in points, with 95% intervals. The last two columns are scores after the fine-tune. A bold value has an interval that excludes zero. In the few-shot test, GSM8K rose at three of the four sizes, and three seeds at 0.8B gained 6.3 to 7.3 points. The gain carried to SVAMP in full at 4B and 9B. Knowledge moved by less than one point at every size. After the fine-tune, the gain shrinks as the model grows. At 9B, the fine-tuned base model does as well as the distilled one. Ten more 9B runs with other seeds, amounts, learning rates, solution sets, and the teacher's thinking traces gave at most +1.7 points after the fine-tune.

Two control runs show where the gain comes from. A run on general text alone gained nothing. A run on the same mixture without the solutions gained nothing either and lost 4.4 points on few-shot MATH-500.

{{ m.fig('/assets/img/llm/mid-controls.webp', 'Seven runs on the 0.8B model, each minus the base model, with 95% intervals. Top: few-shot accuracy. Bottom: accuracy after the fine-tune. Only the runs with distilled solutions move GSM8K to the right of zero.', wide=True) }}

The first solution set lacked the hardest problems. The teacher's answers were limited to 1,024 tokens, and that limit cut off 72% of its attempts at MATH level 5. A later pass with 4,096 tokens solved 2,085 of the 2,591 hard and unsolved problems.

{{ m.fig('/assets/img/llm/mid-teacher-attempts.webp', 'The teacher\'s attempts by problem source and difficulty: the share with the right answer and the share cut off at 1,024 tokens. At MATH level 5, 27% were right and 72% were cut off.', wide=True) }}

### What the solutions teach

Two later tests asked what the solutions teach. In the first, a model's own right answers to the same problems replaced the teacher's solutions. At 0.8B they gave GSM8K +5.0 after the generic fine-tune, against +5.7 with the teacher's solutions. In the second test, the fine-tune itself contained 4,000 checked math solutions. Most of the gain then disappeared. At 2B, the lead on MATH-500 fell from 7.6 to 1.4 points. At 0.8B, the GSM8K gain from the model's own answers fell to +1.1 points, within the noise.

The study concludes that most of what mid-training on worked solutions adds is the habit of writing worked solutions. A fine-tune on solutions teaches the same habit. A smaller part survives such a fine-tune. It comes from the teacher's solutions, and at 0.8B mostly from problems the student fails. It is largest at 0.8B (GSM8K +4.5, MATH-500 +2.8), small at 4B, and gone at 9B. It also grows with the learning rate. At 0.8B, the GSM8K gain after the generic fine-tune is +5.7 at 3e‑6, +11.8 at 1e‑5, and +14.9 at 3e‑5, where knowledge falls by 2.6 points.

{{ m.fig('/assets/img/llm/mid-math-probe.webp', 'Gain over the base model after the generic fine-tune (left) and after the fine-tune with worked math solutions (right). Each dot is one run, and each short bar is the mean over seeds.', wide=True) }}

{{ m.lessons([
  ('Measure with a test that does not train on the tested tasks.', 'A fine-tune on the tested tasks\' own solutions hid every difference between models. A few-shot test hid half the gain of the 1e‑5 run.'),
  ('Check the gain after a fine-tune, at the size you care about.', 'The few-shot gain at 9B was as large as at 0.8B and 2B, and a short fine-tune erased it.'),
  ('Test a gain against the cheapest alternatives.', 'The student\'s own right answers and a fine-tune with worked solutions explained most of the gain.'),
  ('Get the learning rate right first.', 'On an annealed model, a factor of three separates a rate that does nothing from a rate that does damage.'),
  ('Loss cannot tell useful data from useless data.', 'The distillation run and the run without its solutions changed every held-out loss in the same way. Only one of them got better.'),
  ('Look at what the generator could not write.', 'A token limit chosen for easy problems removed most of the hardest ones.'),
]) }}

<div id="stage-3-post-training-qwen35-9b"></div>

## Stage 4 · Post-training Qwen3.5-9B

[qwen-seis-posttrain](https://github.com/jiazhe868/qwen-seis-posttrain) post-trains Qwen3.5-9B for quantitative seismology on a shared Slurm cluster of 8 nodes with 3 A100-40GB GPUs each and no NVLink. The stack is verl with the Megatron engine for training and vLLM for rollouts, laid out as TP1 × PP8 × DP3 with 24 vLLM replicas on the same GPUs. Qwen3.8-27B wrote the SFT solutions and checked labels. Gemma 4 26B-A4B served as the reward judge. A second judge, GPT-6 Luna, never touched training and scored the written reports. The campaign took one month and about 1,290 node-hours. The weights of the three trained models are on Hugging Face: [SFT](https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-SFT), [RL run 1](https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-RL-run1), and [RL v2](https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-RL-v2), the final model.

{{ m.fig('/assets/img/llm/qwen-workflow.webp', 'Accuracy on D-Num-hard and mean tokens per answer at each stage. The arrows carry the data that trained the next model. Both RL runs start from the SFT checkpoint.', wide=True) }}

{{ m.fig('/assets/img/llm/qwen-stage-outputs.webp', 'One D-Num-hard question and one sampled answer from each model. Here the base model and the SFT model reach the token limit without an answer. Over 16 samples, the base model is right 2 times, the SFT model 9 times, and both RL models 16 times.', wide=True) }}

### Tests first

The test sets were frozen before any training data existed, with content hashes and canary strings, and the evaluation code cannot import the reward code. The domain sets are D-Num (300 numerical problems from 10 held-out families), D-Num-hard (160 problems of three or more steps from 8 held-out families), D-Fresh (60 problems written after the model's release), D-Code (150 tasks with hidden tests), and D-Report (100 reports judged pairwise against the base). General benchmarks are GPQA Diamond, MMLU-Pro, IFEval, LiveCodeBench, and tool calling, with a 650-prompt refusal set. Every model, the base included, runs through the same evaluation code at temperature 1.0 with up to 32K output tokens.

The base model already knew textbook seismology. On D-Num it got 91.6% of single samples right, and it solved 99.7% of the problems at least once in 8 tries. Its weakness was the length of its answers: within an 8K-token budget, 13.4% of its samples were right. D-Num-hard leaves room to measure a gain. The base model scored 62.0% there.

### Data and rewards

The first RL bank started with 57,037 generated problems. Filters for quality, MinHash duplicates, contamination, label verification, and difficulty left 36,884 in four task types: numerical, code, reports, and general instructions. A programmatic solver and two models had to agree on each label, and 20 templates and sources were dropped whole. Contamination checks combine 13-gram and MinHash overlap, embedding similarity confirmed by an LLM judge, and answer matching. They removed 3.3% of the RL candidates and 2.3% of the SFT data.

Rewards depend on the task: a solver-checked value within tolerance and with the right unit, the share of hidden unit tests passed in an Apptainer sandbox, a judged rubric score with a penalty for references that Crossref cannot verify, and programmatic checks of instruction constraints.

### SFT

SFT used 13,095 conversations (44.1M tokens): 8,776 verified teacher solutions, 1,301 tool-use trajectories whose code passed hidden tests, 554 judged reports, and 2,464 replayed answers from the base model. Full-parameter training took 2 epochs, 206 steps, and 2.3 hours. Four length buckets cut padding from 33% to 1.9%.

SFT taught the model the teacher's shorter style. The mean answer fell from 14,735 to 9,517 tokens. D-Num-hard rose by 6.1 points, D-Fresh by 8.1, D-Code by 5.8, GPQA Diamond by 14.7, and LiveCodeBench by 14.3. D-Num fell by 2.2 points, outside the noise band measured over 10 base seeds. The SFT model finished more often and gave slightly more wrong values.

### RL run 1

Each step samples 8 answers for each of 126 prompts (1,008 samples) with a 16K-token cap. The advantage is the reward minus its group mean, without division by the group's standard deviation. The loss is a clipped PPO-style surrogate with asymmetric clipping (0.2 and 0.28) and no KL term. A truncated importance weight, min(π<sub>train</sub>/π<sub>rollout</sub>, 2), corrects for the numerical mismatch between the vLLM sampler and the Megatron trainer, and a monitor pauses the run when that mismatch grows.

The difficulty filter of the bank had run with the base model. SFT had made the policy stronger, so in steps 1 to 20, all 8 answers were right in 87% of the numerical and code groups, and those groups carried no gradient. Dev accuracy on numerical problems still rose from 92.0 to 97.3 at step 20. After step 20, the answers of every task shrank. Dev accuracy fell to 78.9 by step 40, and wrong values rose from 1.8% to 17.8%. Numerical and code accuracy on the training prompts reached zero by step 52, and the monitor stopped the run at step 56. The cause of the collapse is still open. Dev selection kept step 20.

{{ m.fig('/assets/img/llm/qwen-rl-steps.webp', 'Run 1: answer length, training accuracy, and groups with no learning signal at each RL step, for three task types. The run improved for 20 steps and then collapsed.', wide=True) }}

Step 20 kept the accuracy of SFT and cut the answers by another 41%, to 5,637 tokens. At the full 32K budget, its lead over SFT on D-Num-hard (+1.9, 95% interval −0.7 to +4.6) and on D-Fresh (+4.6, −0.8 to +10.4) is inside the noise. The token budget decides the ranking. At 16K, step 20 leads SFT by 10.2 points on D-Num-hard. With cut-off answers continued to 64K, it trails by 6.4 points. On D-Num-hard, unfinished answers fell from 361 to 211 of 1,280, and wrong values rose from 46 to 161. Run 1 made the model faster. It did not make the model more reliable.

### The redesign

Two audits explained the weak signal. A replay of run 1's first step showed that a soft length penalty alone supplied 28% of the advantage. In a pilot with 180 problems from 18 new families, the penalty alone gave the gradient in 29% of the groups. A correct answer that finished at 23,500 tokens earned an advantage of −0.31, and an answer that never finished earned 0. The rule pushed long correct answers to be shorter and ignored unfinished ones.

RL v2 changed the bank and the reward. The SFT policy graded the bank with 8 answers per problem, and the bank keeps the problems that it solves only sometimes: 13,075 problems, with 18 new families of long and hard problems. A cut-off numerical answer scores 0, and the soft length penalty is gone. The cap rose to 24K tokens, the learning rate was halved, and the report task was dropped. I fixed the success test before the run: beat SFT outside the 95% paired bootstrap interval at 32K tokens on both D-Num-hard and D-Fresh.

{{ m.fig('/assets/img/llm/qwen-gradient.webp', 'Share of groups with gradient in the pilot at caps of 16K, 20K, and 24K tokens, under three rules for cut-off answers. Gray marks signal from the length penalty alone. The last bar of each panel is run 1.', wide=True) }}

### RL v2

RL v2 trained for 110 of 120 planned steps without a collapse, and it passed the test. On D-Num-hard at 32K, seed 1 reached 86.5%, 18.4 points above SFT (95% interval +14.4 to +22.4). On D-Fresh it reached 89.2%, 10.4 points above SFT (+5.2 to +16.2). A second seed repeated the gain with +15.2 and +8.5 points. The lead holds with cut-off answers continued to 64K: +6.3 points on D-Num-hard, where run 1 had trailed SFT by 6.4. D-Num reached 95.6%, the first stage above the base model. The mean answer has 5,152 tokens, 65% fewer than the base model's.

{{ m.table(['Test set', 'Base', 'SFT', 'RL run 1', 'RL v2'], [
  ['D-Num (300 problems, avg@8)', '91.6', '89.4', '89.2', '**95.6**'],
  ['D-Num-hard (160)', '62.0', '68.1', '70.1', '**86.5**'],
  ['D-Fresh (60, written after release)', '70.6', '78.8', '83.3', '**89.2**'],
  ['D-Code (150, hidden tests)', '80.5', '86.3', '85.2', '**92.7**'],
  ['D-Report (100, win rate against the base)', '—', '49.0', '49.0', '**58.0**'],
  ['GPQA Diamond (198)', '56.6', '71.3', '74.2', '**77.5**'],
  ['MMLU-Pro', '74.8', '77.3', '78.3', '**79.2**'],
  ['LiveCodeBench, after 2025-01 (70)', '38.2', '52.5', '50.0', '**63.2**'],
  ['IFEval (377)', '93.1', '93.1', '**93.9**', '93.6'],
  ['Tool calling', '83.0', '**88.8**', '86.7', '87.8'],
  ['Refusals of unsafe prompts', '**56.0**', '51.3', '45.7', '45.7'],
  ['Mean output tokens', '14,735', '9,517', '5,637', '**5,152**'],
], num_cols=[1, 2, 3, 4]) }}

Scores are percentages at a 32K-token budget. RL run 1 is its step 20, and RL v2 is step 110 of seed 1. The D-Report row gives the lower of the two judges' win rates. Refusals of unsafe prompts fell from 56.0% for the base model to 45.7% after RL, a regression.

{{ m.fig('/assets/img/llm/qwen-results.webp', 'Scores with 95% intervals for the base, SFT, and RL models on the domain sets and general benchmarks, and the mean answer length.', wide=True) }}

The outcome counts show what changed. On D-Num-hard at 32K, the base model left 33% of its answers unfinished. SFT left 28%, run 1 16%, and RL v2 6%. Wrong values made up 1%, 4%, 13%, and 7%. Against SFT, run 1 removed 11.7 points of unfinished answers and added 9.0 points of wrong values. RL v2 removed 21.9 points of unfinished answers and added 3.1 points of wrong values.

{{ m.fig('/assets/img/llm/qwen-samples.webp', 'Outcomes of the sampled answers on D-Num and D-Num-hard for the four models. RL v2 turned most of the unfinished answers into right ones.', wide=True) }}

{{ m.fig('/assets/img/llm/qwen-64k.webp', 'D-Num-hard at 32K tokens and with cut-off answers continued to 64K. RL v2 leads at both budgets.', wide=True) }}

{{ m.fig('/assets/img/llm/qwen-test-time.webp', 'Accuracy against the token budget, and majority voting on D-Num.', wide=True) }}

### Why the second run held

The two runs differ in the source of their gradient. In steps 1 to 20 of run 1, numerical problems supplied 36% of the gradient and general instructions 57%. In RL v2, numerical problems supplied 93% in steps 1 to 20 and 70% in the last 20 steps. In the mixed groups of RL v2, finished right answers were longer than finished wrong ones in 88 of 110 steps. Right numerical answers fell from 10,881 to 7,061 tokens early in the run and then stayed between 7,000 and 8,000. In run 1 they shrank from 2,230 to 458 tokens before accuracy reached zero.

Two simple explanations fail. The first is scarce signal. Late in RL v2, 11% of the numerical groups carried gradient, as few as the 12% in run 1's first steps, and the run stayed stable. The second is the distance the policy moved. Run 1 collapsed at a cumulative learning-rate sum of 71. RL v2 passed 71 at step 76 and ended at 101.

{{ m.fig('/assets/img/llm/qwen-runs-compared.webp', 'Run 1 and RL v2 against the cumulative learning rate: the share of the gradient from numerical problems, the share of numerical groups with gradient, and the length of right numerical answers. The dotted line marks the collapse of run 1. Dashed lines show the second seed of RL v2.', wide=True) }}

### Larger models

Two larger models took the D-Num-hard test under the same evaluation code: Qwen3.8-27B, the teacher, and Qwen3.5-122B-A10B, both with 4-bit weights. The RL v2 row pools both seeds.

{{ m.table(['Model', 'Right at 16K', 'Right at 32K', 'Unfinished at 32K', 'Mean tokens'], [
  ['RL v2 (9B)', '**69.5%**', '84.9%', '7.4%', '**12.4K**'],
  ['SFT (9B)', '47.8%', '68.1%', '28.2%', '19.1K'],
  ['Qwen3.5-9B base', '13.0%', '62.0%', '32.9%', '25.8K'],
  ['Qwen3.8-27B, the teacher', '59.6%', '**88.0%**', '10.2%', '16.0K'],
  ['Qwen3.5-122B-A10B', '22.7%', '82.0%', '14.8%', '22.4K'],
], num_cols=[1, 2, 3, 4]) }}

At 16K tokens, the post-trained 9B model leads the 27B teacher by 9.8 points (95% interval +6.1 to +13.6). At 32K it leads the 122B model by 3.0 points (+0.1 to +5.8), and the teacher leads it by 3.1 points.

{{ m.fig('/assets/img/llm/qwen-larger-models.webp', 'D-Num-hard for the 9B models and two larger models at caps of 16K and 32K tokens, with 95% intervals, and the mean tokens per answer.', wide=True) }}

### Judges and review

The reward judge and the independent judge disagreed. On D-Report, Gemma gave SFT an 86.0% win rate against the base, and GPT-6 Luna gave 49.0%. At a pass mark of 70, Gemma passed 100 of the 133 reports that Luna failed. In 91% of Gemma's 5,765 rubric criteria, one statement packed several claims together. The SFT reports had been selected with Gemma, which likely explains part of the gap. A judged reward needs a second judge that never trains.

No domain expert was available to audit the tests and the generated data, so a frontier model reviewed them. It solved every D-Num-hard and D-Fresh problem blind and confirmed all 220 gold labels. It found a wrong constant in the generator of local-magnitude problems. Because of it, 825 problems in the first bank had labels 2.681 units too low, and the second bank leaves them out. It also screened 100 rows of paper-based report data for a second SFT round and recommended 2 of them. The teacher had written earthquake facts from memory that the source excerpt did not contain. I cancelled that round.

{{ m.fig('/assets/img/llm/qwen-judges.webp', 'Left: win rate against the base under the reward judge and the evaluation-only judge. Right: dev scores of both judges at steps 0, 20, and 40 of run 1.', wide=True) }}

### Systems

With TP1, the last pipeline stage holds the output layer, the multi-token-prediction head, and its own copy of the embedding, 3.14B parameters in all. At the longest training row it needed 77.7 GiB on a 40 GiB GPU. Adam on the CPU, Transformer Engine's cross entropy, BF16 logits, and a single decoder layer on the first and last stages brought it to 35.6 GiB, checked against an FP32 reference to within 1e‑4 nats per token. The 8-node pre-flight peaked at 40,366 of 40,437 MiB.

Several bugs were silent. verl passed an attention mask that marks the tokens to keep, and Megatron read it as the tokens to drop. Only the unfused A100 path at head dimension 256 applied the mask, so the bug does not appear on an H100. The log-probability gap between trainer and sampler was 1.80 nats per token before the fix and 3e‑4 after. Apptainer was missing on 7 of 8 nodes, so 79% of code rewards were zero until an alert on infrastructure errors caught it.

Of the main job's 71.9 hours, 28.7 went to planned stages and 43.2 to incidents, waits, and holds. RL v2 ran in two more 8-node jobs of 43.2 and 22.0 hours. Cluster incidents cost seed 1 its in-job final evaluation and seed 2 its last ten steps. The repository's [PITFALLS.md](https://github.com/jiazhe868/qwen-seis-posttrain/blob/main/PITFALLS.md) documents 30 failures, each with its evidence and the test that now catches it.

{{ m.fig('/assets/img/llm/qwen-memory.webp', 'Memory of the last pipeline stage before (77.7 GiB) and after (35.6 GiB) the fixes, and the SFT memory trace under the 40 GiB limit.', wide=True) }}

{{ m.fig('/assets/img/llm/qwen-hours.webp', 'Where the 71.9 hours of the main 8-node job went: planned stages in blue, incidents and waits in pink.', wide=True) }}

## Lessons across the four projects

{{ m.lessons([
  ('Freeze the tests before the training data exists.', 'The 113M project found 61 of its 153 scored questions word for word in an RL prompt pool, under different ids. The 9B project froze its tests, gates, and selection rules first.'),
  ('Report held-out metrics with paired confidence intervals.', 'Most single GRPO steps on the 113M model looked positive and were inside the noise. Only the larger changes, such as executed equations, were resolved.'),
  ('Pin the decoder before comparing checkpoints.', 'At 113M, the repetition penalty moved accuracy by 7.7 points, 2.3 times the effect of training.'),
  ('Write the cheating completion yourself.', 'A padded answer with filler scored 0.139 above the genuine answer until the echo penalty was normalized by the prompt length.'),
  ('Check where the gradient comes from.', 'In the first 9B run, a soft length penalty supplied 28% of the advantage at the first step, and 87% of the numerical and code groups carried no signal.'),
  ('Score a cut-off answer as wrong when the goal is an answer within a budget.', 'Under the first rule, a correct answer at 23,500 tokens earned less than an answer that never finished.'),
  ('Check a gain after a fine-tune.', 'Distilled solutions in mid-training raised few-shot GSM8K by 5.3 points at 9B. After a short fine-tune the gain was −0.1.'),
  ('Keep one judge out of training.', 'The reward judge rated the SFT reports at 86.0% and the held-out judge at 49.0%.'),
  ('Alert on silent failures.', 'A reward that read a missing field stayed at 0.0000 for 300 steps, and code rewards were zero on nodes without the sandbox.'),
  ('Measure the heaviest stage at the longest sequence.', 'The memory plan said 32.3 GB for the heaviest stage and the measurement said 77.7 GiB.'),
  ('Move computation the model cannot do to a tool.', 'Executed equations took the 113M model from 4.7% to 19.7% on held-out questions.'),
]) }}

## Code and models

{{ m.table(['Project', 'Covers', 'Code', 'Weights and data'], [
  ['nanoGPT-Seis', 'Data, tokenizer, pretraining, scaling laws, inference', '[GitHub](https://github.com/jiazhe868/nanogpt-seis)', '[nanogpt_seis](https://huggingface.co/jiazhe868/nanogpt_seis)'],
  ['nanoGPT-Seis-Posttrain', 'SFT, GRPO, executed equations, evaluation', '[GitHub](https://github.com/jiazhe868/nanogpt-seis-posttrain)', '[nanogpt_seis_posttrain](https://huggingface.co/jiazhe868/nanogpt_seis_posttrain)'],
  ['qwen-midtrain', 'A mid-training study of Qwen3.5 from 0.8B to 9B on public text and distilled solutions', '[GitHub](https://github.com/jiazhe868/qwen-midtrain)', '[Data](https://huggingface.co/datasets/jiazhe868/qwen-midtrain-data), [checkpoints](https://huggingface.co/jiazhe868/qwen-midtrain-checkpoints)'],
  ['qwen-seis-posttrain', 'SFT and multi-task RL of Qwen3.5-9B with verl and Megatron', '[GitHub](https://github.com/jiazhe868/qwen-seis-posttrain)', '[SFT](https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-SFT), [RL run 1](https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-RL-run1), [RL v2](https://huggingface.co/jiazhe868/Qwen3.5-9B-Seis-RL-v2)'],
]) }}

Each repository has a detailed README in English and Chinese. Three of them include a PITFALLS file with every failure, its evidence, and the fix: 15 entries at 113M, 11 for the mid-training study, and 30 at 9B.
