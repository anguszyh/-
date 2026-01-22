# SYSU Computational Complexity Review / 中山大学计算复杂性复习资料

本仓库整理了中山大学计算机学院**计算复杂性 (Computational Complexity)** 课程的期末复习资料、证明题解析及往年真题汇总。

> **Update (2025 Fall):** 2025年秋季学期期末考试新增考点提示。

## 📂 仓库内容 | Content

仓库包含以下核心复习文档：

### 1. 计算复杂性证明题汇编 
主要包含历年期末/期中考试中的核心大题与交互式证明系统设计：
* **交互式证明 (IP) 协议设计**：
    * 模合数 $n$ 的二次非剩余问题 (QNR $\in$ IP)
    * 模 $n$ 的 $e$ 次方根问题 (Zero-Knowledge)
    * RSA 问题的交互式零知识证明
    * 图同构与非同构 (GNI/GI)
* **BPP 问题**：常数轮交互式证明系统（完备性与健壮性分析）。
* **PSPACE 与 IP**：QBF (真量词布尔公式) 的交互式证明思路 (Shamir定理)。
* **NPC 归约证明**：
    * Vertex Cover $\le_p$ Clique
    * 3-SAT $\le_p$ Clique
    * Double-SAT 的 NPC 证明

### 2. 期末复习笔记与概念整理 
基于课程 PPT 和复习重点整理的知识点：
* **知识图谱**：计算模型、时间/空间复杂度、随机性、交互证明的思维导图。
* **核心定义**：P, NP, NPC, BPP, RP, ZPP, IP, PCP, P/poly 等复杂性类的形式化定义。
* **常考填空与判断**：
    * Savitch 定理、Immerman-Szelepcsényi 定理 (NL=co-NL)。
    * Cook-Levin 定理、PCP 定理。
    * 常见的 P 类、NPC 类、NL 完备问题实例。

## ⚠️ 2025 秋季期末考点提示 | Exam Tips (Fall 2025)

根据 2025 年秋季学期（2026年1月考试）的反馈，新增了如下内容：

* **哈密顿图的零知识证明系统 (Zero-Knowledge Proof for Hamiltonian Cycles)**：
    * 考察如何构建协议使得验证者零知识地确信图 $G$ 包含哈密顿回路。
    * 需掌握协议的三个阶段：承诺 (Commitment)、挑战 (Challenge)、响应 (Response)。
    * 需能够分析其完备性 (Completeness)、可靠性 (Soundness) 和零知识性 (Zero-Knowledge)。

## 📚 参考资料 | References

本资料整理过程中参考了以下资源，特此致谢：
* 往届师兄师姐的复习传承：https://github.com/ysyisyourbrother/SYSU_Notebook/tree/master/%E8%AF%BE%E7%A8%8B%E8%B5%84%E6%96%99/%E8%AE%A1%E7%AE%97%E5%A4%8D%E6%9D%82%E6%80%A7

---

**Disclaimer**: 本仓库资料仅供个人学习交流使用，请勿用于商业用途。如有错误，欢迎提交 Issue 或 Pull Request 指正。
