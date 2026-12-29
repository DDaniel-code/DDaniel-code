# Nice to e-meet you, I'm Daniel

I build applied AI and ML systems, and I come from statistics and data science.
Master's student at Carnegie Mellon, graduating December 2027.
B.S. in Statistics and Data Science from UNC–Chapel Hill.

Seeking Summer 2027 internships in AI/ML and data science.

[Website](https://ddaniel-code.github.io/) · [LinkedIn](https://www.linkedin.com/in/daniel-yang912) · [Email](mailto:zhiyuan912912@gmail.com)

## Featured

<a href="https://github.com/DDaniel-code/carematch"><img src="assets/carematch-overview.svg" alt="CareMatch on one page: a service and a place, PIN codes and facility records go in; rules grade the evidence, rank by distance band and check every quote; planners get a lead model, access gaps and planner pages" width="100%"></a>

**[CareMatch](https://github.com/DDaniel-code/carematch)** · CMU × Databricks Datathon, Fall 2026  
Finds healthcare facilities in India from 10,088 web-extracted records and quotes the sentence each suggestion rests on, then tells NGO planners which facilities to verify first. [Demo video](https://drive.google.com/file/d/10Rhk7EOS42YudWVIZFz0DcujLDztApqp/view) · [Full architecture](https://github.com/DDaniel-code/carematch#system-architecture)  
`scikit-learn` `Streamlit` `Databricks`

<a href="https://github.com/DDaniel-code/2026-data-challenge-forecasting"><img src="assets/forecasting-overview.svg" alt="Multi-horizon forecasting on one page: a validated entity panel, history features and future covariates, three tree models, and a frozen per-horizon blend clipped at zero" width="100%"></a>

**[Multi-Horizon Forecasting](https://github.com/DDaniel-code/2026-data-challenge-forecasting)** · INFORMS 2026 Data Challenge  
Leakage-safe forecasts at 1, 6, 24 and 48 hours with Extra Trees, LightGBM and CatBoost, evaluated on entities the models never saw. [Full architecture](https://github.com/DDaniel-code/2026-data-challenge-forecasting#system-architecture)  
`LightGBM` `CatBoost` `scikit-learn`

<a href="https://github.com/DDaniel-code/UNC-wifi-signal-decoding"><img src="assets/wifi-overview.svg" alt="Wi-Fi signal decoding on one page: I/Q packets are filtered, split and normalized; a per-symbol FFT view and a raw view feed four models; one head predicts the 24 header bits" width="100%"></a>

**[Wi-Fi Signal Decoding](https://github.com/DDaniel-code/UNC-wifi-signal-decoding)** · UNC Data Science Practicum  
CNN and masked-autoencoder experiments for decoding 24-bit L-SIG headers from 5 MHz IQ signals. [Full architecture](https://github.com/DDaniel-code/UNC-wifi-signal-decoding#system-architecture)  
`PyTorch` `signal processing` `masked autoencoders`

<a href="https://github.com/DDaniel-code/dreamer-pixels"><img src="assets/dreamer-overview.svg" alt="Dreamer on one page: episodes from the real environment train a world model; the value network and the actor learn inside imagined latent states, and the actor then acts in the real environment" width="100%"></a>

**[Dreamer from Pixels](https://github.com/DDaniel-code/dreamer-pixels)** · CMU 11-785, Fall 2026  
A reproduction of Dreamer V1 from pixels on the DeepMind Control Suite. The team's own PyTorch implementation reaches the reference scores at 1M steps on both tasks it ran, and 63 training runs then test which settings matter and why some runs fail to learn. [Interactive pages](https://ddaniel-code.github.io/dreamer-pixels/) · [Full architecture](https://github.com/DDaniel-code/dreamer-pixels#system-architecture)  
`PyTorch` `world models` `Slurm`

<a href="https://github.com/DDaniel-code/crm-agent-stack"><img src="assets/crm-agent-stack-overview.svg" alt="CRM Agent Stack on one page: facts built offline, the console and API, and the agents of one analysis ending in a reviewed report that a second person approves" width="100%"></a>

**[CRM Agent Stack](https://github.com/DDaniel-code/crm-agent-stack)** · AI agent project  
A layered, local-first decision-support stack for customer relationship work: reliable data first, then a risk model, then agents that turn both into a reviewed action plan, with an API and a web console on top. [Live demo](https://crm-agent-stack.streamlit.app) · [Architecture](https://github.com/DDaniel-code/crm-agent-stack/blob/main/docs/architecture.md)  
`FastAPI` `Streamlit` `scikit-learn` `SQLite`

## Currently

<a href="https://github.com/DDaniel-code/Gpu-inference-bench"><img src="assets/gpu-bench-overview.svg" alt="The GPU benchmark on one page: a launcher starts the plan runner on a GPU node, the load generator sends the same prompts to a vLLM server and a Transformers baseline, and the records become summaries and an explainer site" width="100%"></a>

**[GPU Inference Benchmark](https://github.com/DDaniel-code/Gpu-inference-bench)** · Personal project  
The same 7B–8B instruct models on six NVIDIA GPUs (L4, A10G and L40S on AWS; A40, A100 and H200 on a shared cluster), vLLM against a Hugging Face Transformers baseline across concurrency levels and prompt lengths. On the AWS cards vLLM was 1.1 to 3.0 times faster, and for 2k and 6k-token prompts under load the L40S was 33 to 38 % cheaper per token than either 24 GB card. Serving is measured; fine-tuning comes next. [Interactive explanation](https://ddaniel-code.github.io/Gpu-inference-bench/) · [Full report](https://github.com/DDaniel-code/Gpu-inference-bench/blob/main/docs/REPORT.md)  
`vLLM` `Transformers` `AWS` `Slurm`

**Yuan Link** · A record-keeping tool for a matchmaking charity program. Early stage.
