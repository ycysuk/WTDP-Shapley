# Why Predecessor Averaging Works: WTDP-Shapley Theory & Interactive Visual Explorer

> **Theoretical Analysis & Interactive Visualization Companion** for *"Why Predecessor Averaging Works: Fixed-Point Structure, Harmonic-Number Collapse, and Size-Weighted Extensions of WTDP-Shapley"* — Chengyi Yang (Digital Research Institute, ENN Group).
>
> **Scope Notice:** This repository hosts **theoretical analysis and interactive visual demonstrations only**. It does **not** distribute the WTDP-Shapley algorithm implementation, training code, or proprietary source code.

---

## Live Interactive Demo (English / 中文)

Open `index.html` directly in any modern browser, or enable **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / root`) to publish the interactive explorer online. The interface defaults to **English** and includes a one-click **`EN | 中文`** toggle in the top-right header.

### What You Can Explore

1. **Fixed Point & 4-Client Boolean Lattice**
   - Click any coalition $C$ on the Hasse diagram to inspect its exact utility $V(C)$, surrogate $\hat{V}(C)$, pointwise error, and local DP innovation $E(C) = \hat{V}(C) - T\hat{V}(C)$.
   - Verify **Theorem 1 & Proposition 1** (equal-weight affine FedAvg fixed points on $|C| \ge 2$ and identical cancellation of internal layer shifts $g(|C|)$) and **Theorem 5** (size-weighted P-WTDP exactness under unequal client sizes).
2. **Harmonic-Number Collapse, Housman Uniqueness & U-Shaped Layer Reopening**
   - Interactively vary the number of clients $n$ and cutoff layer $k$ to inspect the collapsed cutoff weight $b_k = k(H_{n-1} - H_{k-1})$, the exact centered-quadratic bias scaling $S(n,k) \sim \log(n/k)/(nk)$ (**Corollary 1**), and why the U-shaped triggering weight $w_{r-1} = [n\binom{n-1}{r-1}]^{-1}$ causes adaptive WTDP-Shapley to skip middle layers and reopen high-cardinality layers (**Theorem 4 & Eq. 18**).
3. **Verified Round-0 MNIST Replay & Post-Hoc $\ell_2$ Diagnostic**
   - Inspect verified Round-0 MNIST ($n=10$) replay curves (validated to $\le 2.78 \times 10^{-17}$ against historical `SV_G` and `SV_GW` records), comparing Fixed-$k$ Harmonic Collapse, Same-Budget Reduced Shapley ($k=2$, 57 calls), and Adaptive WTDP-S.
   - Visualize the layer-wise vector cosine alignment $\cos(D_r, \frac{2}{r}D_2)$ and the exact post-hoc $\ell_2$ diagnostic criterion $\langle R, x \rangle / \|x\|_2^2 > a/2$ (threshold `1.329` at $n=10$: `+3.289` on MNIST-IID vs. `-0.862` on MNIST-NonIID).
4. **Size-Weighted P-WTDP under Imbalance & Asymptotic Scaling**
   - Toggle between the **500-seed paired confirmation** (`2.18×` mean-error reduction at $\rho=50, k=2$; P-WTDP lower error in `482/500` paired trials; 95% CI `[2.085, 2.274]`) and the **5-seed benchmark across $k=1,2,3$** (`3.14×` at $\rho=50, k=2$), alongside pure-affine ($H=0$) and pure-quadratic ($g=0$) ablations and $O(n\cdot 2^n)$ vs. $O(n^k)$ aggregation overhead scaling.
5. **Method Comparison: Exact MR vs. MC / TMC vs. GTG-Shapley vs. WT-Shapley vs. WTDP & P-WTDP**
   - **Conceptual Taxonomy Matrix**: Side-by-side comparison of estimation mechanisms, within-round truncation criteria, sampling variance, efficiency conservation ($\sum \hat{\phi}_i = v_N - v_0$), and size-imbalance robustness.
   - **Interactive Stochastic vs. Deterministic Lab**: Adjust permutation budget $M$, truncation threshold $\epsilon$, client imbalance $\rho \in \{1, 10, 50\}$, and re-sample random seeds live to observe MC sampling variance, GTG/TMC efficiency leakage, and WTDP / P-WTDP zero-variance exact conservation.
   - **Published IEEE TBD 2024 Benchmarks**: Interactive comparison of GTG-S, WT-S, and WTDP-S across 10-client MNIST (Tables 2 & 3: `54` vs. `921` calls on MNIST-IID) and real-world 3-company household gas safety inspection (YOLOv4-tiny, Sec. 5.2: `0.096%` vs. `2.66%` on V1).

---

## Citation

If you reference the theoretical results or visualizations in academic work, please cite the original WTDP-Shapley paper and this theoretical companion preprint:

```bibtex
@article{yang2024wtdp,
  author  = {Yang, Chengyi and Liu, Jia and Sun, Hao and Li, Tongzhi and Li, Zengxiang},
  title   = {WTDP-Shapley: Efficient and Effective Incentive Mechanism in Federated Learning for Intelligent Safety Inspection},
  journal = {IEEE Transactions on Big Data},
  volume  = {10},
  number  = {6},
  pages   = {1028--1037},
  year    = {2024},
  doi     = {10.1109/TBDATA.2022.3198733}
}
```

---

## Patent Notice & License

See the repository [`LICENSE`](./LICENSE) file for full terms.

- **Patent Rights Reservation (No Patent License):** The underlying WTDP-Shapley federated learning contribution evaluation method is protected by patent rights. **Nothing in this repository—including any text, mathematical exposition, diagrams, or interactive visualizations—grants any express or implied license under any patent or patent application.** Commercial or production implementation requires separate written authorization from the patent holder.
- **Content License (`CC BY-NC-ND 4.0`):** Subject to the Patent Rights Reservation above, the written exposition and interactive visualizations in this repository are licensed under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)**, which explicitly excludes patent grants (Section 2(b)(2)).

---

## 中文简介

本仓库为论文 *Why Predecessor Averaging Works: Fixed-Point Structure, Harmonic-Number Collapse, and Size-Weighted Extensions of WTDP-Shapley*（作者：Chengyi, Yang）的**理论分析与交互式可视化配套页面**。

- **内容边界**：仅包含数学理论解析、方法机制对比（精确 MR / MC / TMC / GTG-Shapley / WT-Shapley / 原 WTDP-Shapley / P-WTDP）与交互式可视化展示（`index.html`，默认英文，右上角支持一键切换 **`EN | 中文`**），**不包含**算法本体实现或工程源码。
- **GitHub Pages 部署**：建仓时 License 选 `None`，将本目录下的 `index.html`、`README.md` 与 `LICENSE` 上传至 GitHub 仓库后，在 `Settings → Pages` 中选择从 `main` 分支根目录部署即可在线访问。
- **专利与许可声明**：WTDP-Shapley 相关算法受专利保护。本仓库内容采用 **CC BY-NC-ND 4.0 + 专利权利保留**（详见 [`LICENSE`](./LICENSE)），**不构成任何明示或默示的专利许可**；任何商业或生产环境实施需另行获得专利权人书面授权。
