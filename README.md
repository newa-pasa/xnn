# 🚀 AI Across Languages: Python vs Rust vs Go

**AI Across Languages** is a comparative study of how different programming languages handle AI and machine learning workloads.  
While Python dominates the AI ecosystem with libraries like PyTorch and TensorFlow, emerging languages such as **Rust** and **Go** are gaining attention for their performance, safety, and concurrency features.  

This project re-implements the **same neural network models** across three languages — **Python, Rust, and Go** — and benchmarks them side by side.  
The goal is not only to measure raw performance, but also to explore **developer experience, ecosystem maturity, and trade-offs** when building AI systems beyond Python.  

---

## 📖 Key Questions
- How fast is training and inference across Python, Rust, and Go?  
- What are the differences in memory usage?  
- How mature and user-friendly are the ML ecosystems in each language?  
- Can Rust or Go realistically challenge Python in AI development?  

---

## 🌍 Why This Project Matters
- **For Researchers** → Provides real-world benchmarks across languages.  
- **For Developers** → Highlights trade-offs in performance vs. productivity.  
- **For the Community** → Contributes to the growing conversation on AI beyond Python.  

The final output will include:  
- Code implementations in all three languages.  
- Benchmark results (training time, inference latency, memory usage).  
- Developer experience notes.  
- A written report: *“Rust vs Go vs Python for AI: A Benchmark Study”*.  

---

## 🗺️ Roadmap

### Phase 1 – Setup (Week 1)
- [ ] Define the benchmark task (e.g., Logistic Regression / MLP on MNIST).  
- [ ] Collect datasets (MNIST, Iris, CIFAR-10 for later).  
- [ ] Decide benchmarking metrics (speed, memory, inference).  
- [ ] Set up repo structure:

XNN/
├── python/
├── rust/
├── go/
└── benchmarks/

### Phase 2 – Python Baseline (Week 2)
- [ ] Implement chosen model in Python using **NumPy** (manual) and **PyTorch** (framework).  
- [ ] Train & evaluate on dataset.  
- [ ] Record performance (training time, inference speed).  
- [ ] Save results as baseline for comparison.  

### Phase 3 – Rust Implementation (Weeks 3–4)
- [ ] Implement model using `ndarray` (manual version).  
- [ ] Try with `burn` or `tch-rs` for framework-based version.  
- [ ] Benchmark against Python baseline.  
- [ ] Document Rust developer experience (memory safety, verbosity, speed).  

### Phase 4 – Go Implementation (Weeks 5–6)
- [ ] Implement model using **Gorgonia**.  
- [ ] Explore simpler implementation with `goml`.  
- [ ] Benchmark against Python & Rust.  
- [ ] Document Go developer experience (simplicity, concurrency, ecosystem gaps).  

### Phase 5 – Benchmarking & Analysis (Week 7)
- [ ] Standardize experiments (same dataset, hyperparameters, seeds).  
- [ ] Use `hyperfine` or language-specific profilers for runtime & memory.  
- [ ] Plot results (Python `matplotlib` / `seaborn`).  
- [ ] Compare:  
- Training time per epoch.  
- Inference latency.  
- Memory usage.  
- Lines of code / ease of implementation.  

### Phase 6 – Publish & Share (Week 8)
- [ ] Clean up repo with clear instructions for each language.  
- [ ] Write documentation & results in `RESULTS.md`.  
- [ ] Publish blog post / Medium / arXiv preprint.  
- [ ] Share on GitHub, Reddit, Hacker News, etc.  

---

## 📊 Expected Deliverables
- **Codebase**: `/python`, `/rust`, `/go` implementations.  
- **Benchmarks**: scripts + plots comparing languages.  
- **Documentation**: developer notes, trade-offs, and learnings.  
- **Results**: Final comparison table + performance graphs.  

---

## 🔮 Future Extensions
- Extend to larger datasets (CIFAR-10, NLP).  
- GPU acceleration (CUDA in Rust & Go).  
- Parallelism / concurrency benchmarks.  
- Explore distributed training in each language.  

---

## 🤝 Contributions
PRs and suggestions welcome! Feel free to open issues with ideas for additional benchmarks or frameworks.  

