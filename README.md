# Before You Deploy: Auditing Transferred AI Intrusion Detectors

Final project for **AI and Security Technology** (Chung-Ang University, Fall 2026).

We train intrusion detectors on NF-UNSW-NB15-v2 and evaluate them on NF-ToN-IoT-v2, a different domain (IoT). We compare a Random Forest, an API LLM (Gemini 3.5 Flash-Lite) and an open LLM (Qwen3-8B).
We find which features break when a detector is moved to a new domain, what happens when we try to fix them,
and use the findings to propose a **pre-deployment fitness check** for small and medium-sized companies.

- **Live demo (Streamlit):** https://netflow-nids-audit-console-lyvkdfuaafzexhha3zgnuv.streamlit.app/

## Key findings
- On a risk-weighted cost (lower is better), the Random Forest scored 0.10 on UNSW but 1.27 / 1.40 on the
  ToN-IoT discovery / confirmation samples: more than 12× worse and worse than random guessing (1.18).
  The LLMs scored 1.61–2.10. Calling every flow a Group B attack (0.57) beat every model.
- **TCP flags** and **packet size** changed meaning between the two domains
  (PSH flag in normal traffic: 78% on UNSW → 23% on ToN-IoT; packet-size effect flips direction).
  Both were chosen by a rule fixed before the confirmation sample was scored.
- **Deleting TCP flags** cuts missed intrusions to 0.7% but raises false alarms on normal traffic to 96%.
- **Port/service information** helps the Random Forest but misleads Gemini, so a rule cannot be reused across models without re-checking.

> Naming: the notebooks and the demo call the two features **Feature A = packet size (`PKT_SIZE`)** and
> **Feature B = TCP flags (`TCP_FLAGS`)**. The presentation uses the plain feature names, because the letters
> are unrelated to attack Groups A and B.

## Repository structure
```
final/rf/                      Random Forest pipeline (Taeyeong Kim), follows shared_config.json
  01_rf_training_and_permutation.ipynb   Balanced UNSW training (20k per group), RF_full (33) vs RF_artifact (39), predictions, discovery bundle permutation
  02_rf_cross_domain_ton_eval.ipynb      Quick transfer check, constant baselines, PSH / packet-size shift
  03_rf_ablation_and_confirm_eval.ipynb  RF_full / noA / noB / noAB on both samples, confirmation bundle permutation
final/notebooks/                LLM experiments and evaluation (Minkyu Kang)
  01_sampling_and_hint.ipynb   UNSW evaluation sample, artifact-feature check, feature bundles, LLM hint rules
  02_test_prep.ipynb           ToN-IoT test sample, label cleaning (attacker-host normals), site-calibrated thresholds
  03_prompt_build.ipynb        LLM prompts (formats f1–f3, hint conditions, ablations, confirmation prompts)
  04_llm_api.ipynb             Gemini 3.5 Flash-Lite runs (discovery + confirmation)
  05_llm_open.ipynb            Qwen3-8B runs (discovery + confirmation)
  06_eval.ipynb                Cost-weighted evaluation, permutation tests, selection of the two features, figures for the demo
demo/                          Streamlit audit console (Taeyeong Kim)
  streamlit_app.py               Tabs 1–3 implement the 3-step check (distribution gate, rule ON/OFF, feature deletion stress test); Tab 4 shows a known limit
  requirements.txt
midterm_eda/                   Midterm EDA of NF-UNSW-NB15-v2 (preliminary exploration)
```

## How to run
1. Download the datasets (below) and put the CSV files in a Google Drive folder.
   The notebooks use `/content/drive/MyDrive/인공지능과 보안기술/`. Change `BASE` in the first cell if your folder is different.
2. Run in Google Colab in this order:
   `final/notebooks/01` → `02` → `final/rf/01` → `final/rf/02` → `final/notebooks/03` → `04` → `05` →
   `final/notebooks/06` (cells 1–14) → `final/rf/03` → `final/notebooks/06` (cells 15–19).
3. **04 (Gemini):** add your own key as a Colab secret named `GEMINI_API_KEY`. No key is stored in this repository.
4. **05 (Qwen3-8B):** needs a GPU runtime.
5. **06:** do **not** re-run cells 13 and 14. They write the pre-registration record (timestamps) into
   `shared_config.json`, and re-running them would overwrite it.

## Running the demo locally
```
pip install -r demo/requirements.txt
streamlit run demo/streamlit_app.py
```
All result tables are embedded in the app. A Gemini key is optional (only for custom packets) and is read from Streamlit secrets or the `GEMINI_API_KEY` environment variable.

## Presentation
The slides (PDF) were submitted separately. Section 07 of the slides maps the three check steps to demo Tabs 1–3.

## Data
The datasets are not stored in this repository because of their size.
- NF-UNSW-NB15-v2 and NF-ToN-IoT-v2 (NetFlow v2 feature sets, University of Queensland):
  https://staff.itee.uq.edu.au/marius/NIDS_datasets/

## Team
- Minkyu Kang: LLM experiments, evaluation and presentation
- Taeyeong Kim: Random Forest modeling and Streamlit demo
