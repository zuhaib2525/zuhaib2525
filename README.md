<img src="art/banner.svg" width="100%" alt="Zuhaib Iqbal. I rebuild the engines under AI.">

### I rebuild the engines under AI.

**PyTorch was wasting memory, so I replaced its allocator.** Same ResNet-50, same results to the last bit, 29% less
memory.

**DuckDB was slow at finding triangles, so I wrote my own query engine.** It is 13 times faster on a graph with
819,090 edges.

**AI agents obey whoever writes to them, so I built a runtime where that doesn't matter.** I let 609 attacks take
over the model completely. None of them got a single action through.

**Servers crash and disks lie, so I built a database core that survives both.** I simulated more than a million
crashes to prove it to myself.

I'm Zuhaib. I write C++ close to the metal, train models, and build AI products on top. When I want to relax, I
solve hard problems on Codeforces as [ShadowSlayer1](https://codeforces.com/profile/ShadowSlayer1). I graduate in
2027.

**Got something slow, huge or supposedly impossible? [Send it my way](https://www.linkedin.com/in/zuhaibiqbal25/).**

<p align="center">
<a href="https://www.linkedin.com/in/zuhaibiqbal25/"><img src="art/link-linkedin.svg" width="49%" alt="LinkedIn: connect with me"></a>
<a href="https://codeforces.com/profile/ShadowSlayer1"><img src="art/link-codeforces.svg" width="49%" alt="Codeforces: see my profile"></a>
</p>

## Featured

<a href="https://zuhaib2525.github.io/bulkhead/"><img src="art/heist.webp" width="100%" alt="bulkhead: a thief fools the AI, and the payment is still blocked"></a>

**[Try to rob it](https://zuhaib2525.github.io/bulkhead/)**, live in your browser.
**[bulkhead](https://github.com/zuhaib2525/bulkhead)** runs AI employees that stay safe even when the model has been
hijacked by a poisoned email or web page. It follows where every piece of data came from, so an attacker's words can
never choose a recipient or an amount. On the AgentDojo benchmark, 0 of 609 attacks got an action through and all 97
tasks still get done, 52 of them without asking a person. A search through 1.4 million strategies found no way around
it.

<a href="https://zuhaib2525.github.io/parley/"><img src="art/storm.webp" width="100%" alt="parley: lightning strikes a server, and nothing is lost"></a>

**[Strike it with lightning](https://zuhaib2525.github.io/parley/)**, live in your browser.
**[parley](https://github.com/zuhaib2525/parley)** is a replicated key-value store in C++20 that keeps its promises
through crashes, network splits and rotting disks. A simulator replays any disaster from a single number, and it
catches all 18 bugs I planted, including the famous one from Figure 8 of the Raft paper.

<a href="https://github.com/zuhaib2525/stowage"><img src="art/stowage.svg" width="100%" alt="stowage"></a>

**[stowage](https://github.com/zuhaib2525/stowage)** runs PyTorch training and inference inside one block of memory
planned in advance. It cuts the memory of a ResNet-50 training step by 29% with bit-identical results. On eleven
hard placement problems published by Google, its solver is faster than theirs in the median on every one.

<img src="art/memory.svg" width="100%" alt="One ResNet-50 training step takes 1,163 MiB with PyTorch and 827 MiB with stowage, 29% less">

<a href="https://github.com/zuhaib2525/wedge"><img src="art/wedge.svg" width="100%" alt="wedge"></a>

**[wedge](https://github.com/zuhaib2525/wedge)** is a query engine in C++20 for joins that form a cycle, such as
finding triangles and cliques in a graph. On a graph with 819,090 edges it counts every triangle in 109 ms, where
DuckDB takes 1,463 ms and Kùzu 1,277 ms. DuckDB is still faster on simple lookups.

<img src="art/race.svg" width="100%" alt="Counting 2,273,700 triangles: wedge takes 109 ms, Kùzu 1,277 ms and DuckDB 1,463 ms">

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zuhaib2525/RankIIT-cognitive-tutor"><img src="art/rankiit.svg" width="100%" alt="RankIIT"></a>

**[RankIIT Cognitive Engine](https://github.com/zuhaib2525/RankIIT-cognitive-tutor)** predicts whether a student
will get the next question right, from the answers they gave before it. Built in PyTorch and tested on simulated
learners.

</td>
<td width="50%" valign="top">
<a href="https://github.com/zuhaib2525/churn_project_ml"><img src="art/churnlens.svg" width="100%" alt="ChurnLens"></a>

**[ChurnLens](https://github.com/zuhaib2525/churn_project_ml)** finds the customers most likely to leave and shows
what drove each prediction. XGBoost and SHAP behind a Streamlit dashboard.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zuhaib2525/creative-growth-studio"><img src="art/growth-studio.svg" width="100%" alt="Growth Studio"></a>

**[Creative Growth Studio](https://github.com/zuhaib2525/creative-growth-studio)** is a studio website that opens as
one full-screen film. Visitors can scrub through it or jump between chapters. Built with Next.js.

</td>
<td width="50%" valign="top">
<a href="https://github.com/zuhaib2525/currency-fraud-detection"><img src="art/banknotes.svg" width="100%" alt="Banknotes"></a>

**[Banknote classifier](https://github.com/zuhaib2525/currency-fraud-detection)** is a learning project that tells
genuine notes from counterfeits, using OpenCV features and three models that vote.

</td>
</tr>
</table>

<img src="art/orbit.svg" width="100%" alt="Tools I use: C++, Python, PyTorch, Java, JavaScript, OpenCV, scikit-learn and Next.js">

<a href="https://www.linkedin.com/in/zuhaibiqbal25/"><img src="art/train.svg" width="100%" alt="Say hello on LinkedIn"></a>
