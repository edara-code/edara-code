<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:1e1b4b,50:4f46e5,100:0ea5e9&height=170&section=header&text=Sri%20Edara&fontSize=50&fontColor=ffffff&fontAlignY=42&desc=AI%20Evaluation%20%C2%B7%20LLM%20Autograders%20%C2%B7%20Data%20Quality&descAlignY=68&descSize=20&animation=fadeIn" />


<p>
  <a href="https://substack.com/@sriedara1"><img src="https://img.shields.io/badge/Substack-FF6719?style=for-the-badge&logo=substack&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Dublin,_CA-111827?style=for-the-badge&logo=googlemaps&logoColor=white" />
  <img src="https://komarev.com/ghpvc/?username=edara-code&style=for-the-badge&color=4f46e5&label=Profile+Views" />
</p>

</div>

---

### 👩‍💻 About me

I'm working on evaluating AI systems and the data behind them: designing rubrics and evaluation sets, collecting and checking human labels, and comparing LLM autograders with human ratings to see where they can be relied on.
- 🎯 **Focus:** evaluating conversational AI, LLMs, and speech systems
- 💡 **Principle:** a metric is only useful if it predicts real-world quality and people trust it
- 🔁 **Approach:** measure → diagnose failures → fix → re-measure → gate the release
- ✍️ **Writing:** notes on evaluation and data quality on [Substack](https://substack.com/@sriedara1)

---

### 🧭 Skills & expertise

| Area | What it involves |
|---|---|
| 🤖 **LLM autograders & rubrics** | Rubric design, evaluation set development, and calibrating an LLM autograder against human ratings |
| 📊 **Metrics that mean something** | Cohen's kappa for human–LLM agreement (including the kappa paradox), error rates, and checking that findings hold on larger, harder samples |
| 📚 **Grounded, factual responses** | Groundedness, citation accuracy, and hallucination rate for retrieval-based (RAG) answers |
| 🎙️ **Conversational & speech quality** | Intent, transcription, and speaker annotation, plus speech recognition accuracy |
| ✅ **Quality gates** | Golden sets, sampling audits, annotator scorecards, and CI quality gates (GitHub Actions) that block regressions before release |
| 🧪 **AI test generation & QA** | Evaluating LLM-written API tests with planted bugs (mutation testing): test validity, requirement coverage, bugs caught, and flakiness |
| 🚗 **3D LiDAR annotation** | 3D cuboid labeling of driving point clouds in CVAT, evaluated against official ground truth with 3D IoU, center, size, and heading error |

---

### 🔬 Featured work: [annotation-eval-lab](https://github.com/edara-code/annotation-eval-lab)

An end-to-end lab for building trustworthy evaluation, from human annotation to automated grading and release gates.

| Layer |  What it involves |
|---|---|
| **Human annotation** | Image, audio/voice, text, and video labeling with clear guidelines and QA checks |
| **Speech evaluation** | Comparing automatic transcripts with human ones (WER) |
| **LLM evaluation** | Rubric ratings, preference judgments, and a Claude autograder calibrated against human ratings with Cohen's kappa, then re-tested on harder prompts |
| **RAG evaluation** | Groundedness, citation accuracy, and hallucination rate |
| **Translation quality** | Human error annotation compared with automatic scores |
| **Quality framework** | Golden sets, sampling audits, annotator scorecards, and CI quality gates with GitHub Actions |
| **Red teaming** *(separate repo)* | Find failures, fix, re-scan, and lock in regression tests |

<a href="https://github.com/edara-code/annotation-eval-lab"><img src="https://img.shields.io/badge/View_project-4f46e5?style=for-the-badge&logo=github&logoColor=white" /></a>

<sub>Built mainly with Python and Label Studio.</sub>

---

### 🚗 Featured work: [lidar-3d-annotation-eval](https://github.com/edara-code/lidar-3d-annotation-eval)

Hands-on 3D LiDAR annotation for autonomous driving and robotics, from labeling guidelines to evaluation against official ground truth.

| Layer |  What it involves |
|---|---|
| **Annotation guidelines** | Classes, box fitting, heading, ground contact, and quality checks |
| **3D annotation** | Cuboid labeling of driving point clouds in CVAT, using top, side, and front views |
| **Evaluation** | Comparing labels with official KITTI boxes: 3D IoU, recall, center, size, and heading error, by distance |
| **Results:** | 10 of 11 official vehicles found (90.9%) · median center error 0.15 m · heading error ≈ 2° · accuracy drops with distance (3D IoU 0.82 within 20 m → 0.50 beyond 40 m) |

<a href="https://github.com/edara-code/lidar-3d-annotation-eval"><img src="https://img.shields.io/badge/View_project-4f46e5?style=for-the-badge&logo=github&logoColor=white" /></a>

<sub>Built mainly with Python and CVAT.</sub>

---

### 🧪 Featured work: [qa-agents-lab](https://github.com/edara-code/qa-agents-lab)

Checking how well an AI can do a tester's job: Gemini writes API tests from requirements, and the tests are run on builds with bugs planted on purpose.

| Layer | What it involves |
|---|---|
| **Requirements** | 9 rules for a smart-speaker weather skill, plus an API reference and recorded test data |
| **Planted bugs** | 7 builds that each break one requirement, verified with reference checks |
| **Evaluation** | Test validity, requirement coverage, bugs caught, and flakiness across recorded, flaky, and live runs |

**Results:** 35 of 35 tests valid · 9 of 9 requirements covered · 7 of 7 planted bugs caught, 3 of them by only one test

<a href="https://github.com/edara-code/qa-agents-lab"><img src="https://img.shields.io/badge/View_project-4f46e5?style=for-the-badge&logo=github&logoColor=white" /></a>

<sub>Built mainly with Python, FastAPI, and pytest.</sub>
