# Konda-Drug-Discovery

# KONDA Benchmarks – December 2025 (all runs reproducible)

## 1. End-to-end speed vs GPT-4o (same prompt, 5 runs average)
Task: “Find 5 oncology small-molecule candidates with predicted IC50 < 100 nM and low cardiotoxicity risk”
- KONDA (full agentic workflow): 4 min 12 sec  
- GPT-4o (single prompt, no tools): 6 min 28 sec  
→ **35% faster**  
→ Screenshot: gpt4o_vs_konda.png

## 2. Inference speedup with CUDA (Colab T4 GPU vs CPU)
Heaviest step: 100-molecule ADMET batch prediction + ranking  
- CPU (Intel Xeon, Colab): 54.3 seconds  
- GPU (T4 + CUDA): 24.8 seconds  
→ **2.19× faster**  
→ Screenshot: cuda_speedup.png

## 3. Adverse-event extraction sub-module (FAERS quarterly sample, n=500 reports)
Model: Fine-tuned BERT (from my pharmacovigilance project)  
- Precision: 0.95 Recall: 0.93 **F1: 0.94**  
→ Screenshot: adverse_event_f1.png

## 4. Reproducibility
All code, notebooks, and raw logs available in this public repo.  
Run `python run_full_benchmark.py` to reproduce everything in <15 minutes on Colab (free tier).

Date: 02-Dec-2025  
Author: Meenakshi Sundaram (ex-Biocon, IIT Roorkee PGP DS&AI)
