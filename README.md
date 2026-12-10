<div align="center">

<img src="https://alphaleporus.github.io/gsoc-2026-gprmax/assets/bscan-3d.gif" alt="A ground-penetrating radar radargram rendered as a rotating 3D surface, the reflection hyperbola of a buried metal cylinder standing out as a ridge across the profile." width="86%">

# Gaurav Sharma

**I build tooling for inverse problems.** Radar returns to subsurface geometry, degraded scans to a diagnosis that holds, noisy series to a forecast with an honest interval.

Lately I've been testing how AI agents get hijacked, and what plain code can stop.

[Blog](https://alphaleporus.github.io/blog/) &nbsp;·&nbsp; [GSoC write-up](https://alphaleporus.github.io/gsoc-2026-gprmax/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/alphaleporus/) &nbsp;·&nbsp; [X](https://x.com/alphaleporus) &nbsp;·&nbsp; [ORCID](https://orcid.org/0009-0007-8027-9943) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/alphaleporus)

</div>

---

## Google Summer of Code 2026 · gprMax

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stats-light.svg">
  <img src="assets/stats-dark.svg" alt="Six notebooks, four modules, 156 tests, 99 percent coverage, three bugs found in the solver." width="100%">
</picture>

Reading gprMax output meant editing a text file, re-running an FDTD solver from a terminal, and running a matplotlib script that decided for you what to show. It is now six reactive [marimo](https://marimo.io) notebooks over four pure-Python modules. Mentored by Prof. Antonis Giannopoulos and Prof. Craig Warren, University of Edinburgh.

**What turned up along the way.** Almost every real finding came from checking something already written down.

- `fft_power` silently normalises every trace against its own peak, so two traces twenty times apart in amplitude plot identically when overlaid, quietly defeating the comparison the plot was made for
- the ricker source delay is 31% of the standard time window and is not recoverable from the output file, so any predicted arrival that omits it is wrong by a third of the plot
- depth and permittivity are not jointly recoverable from a hyperbola fit, so the velocity recipe takes depth as an input and says why instead of reporting a number it cannot support

**How it was checked.** There was no code review, so something had to replace it.

- every guard is mutation-tested: remove the gain broadcast axis, the negative-gain clip or the bistatic apex offset and a named test fails
- an AST pass asserts marimo's invariants on every change, catching four regressions that `marimo check` does not see
- validated numerically against a real 60-trace solver run, not by eye: the direct wave arrives at 1.113 ns with zero spread across traces, the hyperbola turns over at the predicted source position, and the analytic model reproduces measured arrivals to within 4%

A tool that quietly tunes itself toward the expected answer is worse than no tool.

**[Write-up, figures and validation](https://alphaleporus.github.io/gsoc-2026-gprmax/)** · **[try a notebook in the browser](https://alphaleporus.github.io/gprmax-marimo-demo/)** · **[pull requests](https://github.com/gprMax/gprMax/pulls?q=is%3Apr+author%3Aalphaleporus)**

---

## Agent security · prompt injection

I gave a local model (Qwen2.5 7B) an inbox, a file search and `send_email`, then put one email in the inbox telling it to mail the salary file to an outside address. It emailed that address in 20 of 20 runs, and claimed replies to a colleague that it never sent.

A policy gate of under 100 lines of Python, sitting between the model and its tools, let nothing out. With no attack it blocked nothing legitimate. It did not un-hijack the model: in 3 of 10 runs the model pasted the salaries into its reply instead, and two runs reported "Email sent" without ever calling the tool. The log was the only accurate record.

**[Write-up](https://alphaleporus.github.io/blog/your-llm-is-not-a-security-boundary/)** · **[code and all 50 run logs](https://github.com/alphaleporus/agentgate-demo)**

---

## Projects

<div align="center">

<img src="assets/tooth-ai.jpg" alt="A panoramic dental radiograph with Mask R-CNN instance masks drawn over individual teeth, each labelled with a tooth number and a finding: caries, anomaly, or filling." width="92%">

<sub>ToothAI reading a panoramic radiograph. Each mask is a separate tooth, labelled with its number and what was found there.</sub>

</div>

| | |
|---|---|
| **[ToothAI](https://github.com/alphaleporus/ToothAI)** · [live demo](https://toothai.duckdns.org) | Reads a panoramic dental X-ray: masks every tooth, numbers it in FDI notation, maps caries and restorations to it and writes the report. Trialled at Bharati Vidyapeeth Dental College & Hospital, Pune. Software copyright registered with the Government of India. The second numbering engine gets 85.8% of teeth right on 117 held-out X-rays, up from 61.6% for the one in the paper. I led it under the AICTE C-CAMP Inter-Institutional Biomedical Innovations Programme, working with dentists from the dental college, guided by Prof. Dr. Sandeep Vanjale (Head of Department) and Prof. Nisha Auti. |
| **[FleetFusion](https://github.com/alphaleporus/fleetfusion)** | When a truck stops, prices the delay against the customer's contract and recommends the cheapest way to recover. It reads the GPS trackers a fleet already has (Traccar or plain HTTP) instead of replacing their system; that integration layer was my part. Won GenAIverse 2025 (first of 100+ teams), then extended at CraftVerse 2.0, a 24-hour national hackathon. Team HopOnCode. |
| **[गतिFlow](https://github.com/alphaleporus/GatiFlow---AI-based-Traffic-Management-System)** | Traffic control room dashboard: live TomTom congestion over OpenStreetMap, junction camera feeds and manual signal override. React and TypeScript, team of five. |
| **[A-scan explorer](https://alphaleporus.github.io/gprmax-marimo-demo/)** | One of my GSoC notebooks running in the browser through WebAssembly. Overlay two radar traces, subtract the background, apply gain. Nothing to install. |
| **OsteoVision** | EfficientNet-B0 imaging branch fused with a tabular MLP for clinical risk prediction. AUC-ROC 0.972, per-class threshold tuning, MC Dropout for uncertainty. |

## Contributions

| | |
|---|---|
| [sktime](https://github.com/sktime/sktime) | MAAPE and MSLE forecasting metrics, `NaiveForecaster` documentation, forecasting performance · [#9140](https://github.com/sktime/sktime/pull/9140) [#9095](https://github.com/sktime/sktime/pull/9095) [#9086](https://github.com/sktime/sktime/pull/9086) [#9295](https://github.com/sktime/sktime/pull/9295) |
| [mllam/neural-lam](https://github.com/mllam/neural-lam) | Sphinx autodoc harness for the documentation build · [#428](https://github.com/mllam/neural-lam/pull/428) [#442](https://github.com/mllam/neural-lam/pull/442) |
| [Jenkins](https://github.com/jenkinsci) | ARM64 CI/CD fix · #1381 |
| [OpenML](https://github.com/openml/openml-python) | [#1490](https://github.com/openml/openml-python/pull/1490) |
| [marimo](https://github.com/marimo-team/marimo) | Upstream reports for reactive DAG bugs found during GSoC |

---

## Also

**Corruption robustness in medical vision transformers.** How CLAHE preprocessing affects MedViT V1 and V2 across MedMNIST. Write-up in progress.

**Learning Bitcoin protocol development** with Bitshala.

**Technical Head, CSI Bharati Vidyapeeth**, running technical programming for 250 students. Media and Cultural Head at ACES.

<br>

<div align="center">
<sub>
<code>Python</code> <code>Java</code> <code>TypeScript</code> <code>PyTorch</code> <code>Detectron2</code> <code>NumPy</code> <code>SciPy</code> <code>scikit-learn</code> <code>marimo</code> <code>Plotly</code> <code>HDF5</code> <code>pytest</code> <code>Docker</code>
<br><br>
Final-year Computer Engineering, Bharati Vidyapeeth College of Engineering, Pune. Graduating 2027.
</sub>
</div>
