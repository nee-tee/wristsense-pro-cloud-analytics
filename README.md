# WristSense Pro: A Scalable Cloud IoT Analytics for Wearable Stress Detection

This project was built for HealthCare Innovations Ltd.'s fictional
partner VitalEdge Health Technologies. It explores how far you can push a wrist-worn
wearable to reliably flag stress in real time, using Azure as the backbone for
ingestion, processing and machine learning.

## What is WristSense Pro?

Millions of people now wear a smartwatch or fitness band every day. These devices
quietly measure things like heart rhythm, skin sweat response, and movement to determine how stressed someone is. Most times, the hard part isn't
collecting that data. It's handling *a lot* of it, reliably, securely, and turning it
into something a business can actually act on.

This project designs and partially builds that pipeline: from a wearable sending
readings, through cloud storage and processing, into a trained machine learning model
that can look at a few seconds of sensor data and say "neutral," "stressed," or
"amused" — with a level of accuracy that held up well against published benchmarks
for real-world wearable stress detection.

## What's in the repo

- **[Report](https://github.com/nee-tee/wristsense-pro-cloud-analytics/blob/main/docs/BDCC_Assessment.pdf)** — the full written report: architecture, design
  decisions, cost analysis, security model, and evaluation, with screenshots from the
  live Azure environment.
- **The Python [notebook](https://github.com/nee-tee/wristsense-pro-cloud-analytics/blob/main/notebooks/WristSense_Pro_Preprocessing_and_Analysis.ipynb)** — the actual
  working code: loading and cleaning the WESAD dataset, feature engineering,
  training three ML models, and comparing their performance.

## The problem

Wearable sensor data is high-volume, high-velocity, and comes from several different
sensors at once (heart signal, skin conductance, temperature, movement). All of
these data need to be combined, cleaned, and analysed continuously. On top of that, it's
health data, so it has to be handled securely. Traditional on-premises systems
struggle to keep up with that combination of scale and sensitivity.

## The approach

**Cloud architecture.** The proposed pipeline uses Azure IoT Hub to securely register
each wearable device, Azure Event Hubs as a buffer so short outages downstream don't
lose data, and Azure Data Lake Storage Gen2 organised into raw/processed/model zones.
Processing at scale is handled by Azure Databricks (Apache Spark), with Azure Machine
Learning for training and deployment, and Power BI for dashboards. Full details and
architecture diagrams are in the [report](https://github.com/nee-tee/wristsense-pro-cloud-analytics/blob/main/docs/BDCC_Assessment.pdf).

**Data.** I used the [WESAD dataset](https://www.kaggle.com/datasets/orvile/wesad-wearable-stress-affect-detection-dataset) — a public research dataset of wrist-worn sensor
recordings labelled by emotional state (neutral, stress, amusement) — as a stand-in
for what a real wearable fleet would produce. Three sample subjects were used to
validate the pipeline end-to-end; the architecture is designed to scale to the full
dataset and beyond via Azure Databricks' auto-scaling clusters.

**Machine learning.** Three models were trained and compared on the processed sensor
features namely Random Forest, SVM, and Logistic Regression:

| Model | Accuracy | F1-Score | Training Time |
|---|---|---|---|
| Random Forest | 99.98% | 1.00 | 32.55s |
| SVM | 99.54% | 0.99 | 13.76s |
| Logistic Regression | 90.90% | 0.91 | 16.59s |

Random Forest edged out the others on raw accuracy, but I flagged in the report that
this number is inflated by WESAD being lab-collected. This is because it is cleaner data than a real
wearable deployment would produce. Published research on real-world wearable stress
detection puts realistic accuracy closer to 75–92%. SVM's much faster training time
also makes it a strong contender for latency-sensitive production use.

Skin conductance (EDA) turned out to be the single best predictor of stress, which
aligns with existing research on physiological stress markers.

## Security & cost

Both were treated as first-class design constraints rather than afterthoughts:

- All data is encrypted at rest (AES-256) and in transit (TLS 1.2), with secrets
  (API keys, connection strings) managed through Azure Key Vault rather than
  hardcoded anywhere.
- Role-based access control and just-in-time admin access limit who can touch what.
- A full cost breakdown and optimisation strategy is included — auto-terminating
  compute clusters, spot instances for non-critical batch jobs, and tiered storage
  cut the estimated monthly Azure spend by around 70%, verified against actual
  billing data from the sandbox environment.

See Sections 6 and 7 of the report for the full breakdown.

## Limitations

- Preprocessing and model training ran on Google Colab rather than Azure Databricks,
  due to compute limits on the Azure for Students subscription — the notebook is
  written to be a drop-in match for how it would run in Databricks/PySpark in a
  full deployment.
- Only 3 of 17 WESAD subjects and a 50,000-row sample were used to validate the
  pipeline within available compute, not the full ~4.5 million rows.
- WESAD was recorded in a controlled lab setting, so real-world accuracy for an
  actual wearable fleet would be lower — see the Discussion section in the report
  for how much lower, and why.

## Author

Enitan S. Osibote — MSc student, York St John University
