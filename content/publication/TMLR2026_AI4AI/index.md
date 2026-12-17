---
title: 'AI4AI at Test-Time: Strong-to-Weak Capability Transfer through Agent Harness'

authors:
  - Cheng Qian
  - Wenting Zhao
  - admin
  - Heng Wang
  - Jielin Qiu
  - Heng Ji
  - Silvio Savarese
  - Huan Wang
  - Shelby Heinecke

date: '2026-11-01T00:00:00Z'

publication_types: ['2']

publication: 'Transactions on Machine Learning Research'
publication_short: 'In TMLR 2026'

abstract: |
  Recent work on distillation transfers the capabilities of large models to smaller ones often by updating the latter’s parameters, through teacher forcing, on-policy distillation, and related training-time methods. In this paper, we ask whether such transfer can instead occur at test time. We study strong-to-weak scaffolding: whether a stronger builder model can construct inference-time harnesses that help a weaker target model solve tasks more reliably without any parameter updates. Using four representative Theory-of-Mind benchmarks, each builder model uses 5% of the data as a builder-visible development set to iteratively refine its harness over multiple rounds, after which the finalized harness is evaluated on the full 3,900-question suite. Empirically, across 56 audited eligible builds, the mean full-suite macro accuracy improves from 0.488 to 0.763; a scaffold selected solely by development-set accuracy reaches 0.912. We use “capability transfer” to mean this system-level performance improvement: the target model’s weights and underlying capabilities remain unchanged. Our analysis shows that controlled comparisons isolate complementary contributions from target-side structuring, local computation, and target-model fallback; the builder-created systems outperform fixed prompting, routing, and repeated-sampling baselines. We further find that builder-model reasoning effort improves harness quality monotonically, platform effects are modest relative to the builder model’s own capability, and weaker target models receive the largest gains. These results suggest that inference-time harness design is an important complement to conventional training-time distillation, enabling strong models to transfer cognitive structure to weaker models without retraining.

tags: ['Agent', 'Test-Time Inference', 'Model Distillation']
---
