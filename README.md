# Sovereign AI Benchmarking Suite

**Local LLM performance & data-sovereignty benchmarking tool** — measure Time-to-First-Token (TTFT), inter-token latency, throughput, and GPU/VRAM utilization for on-premise LLM deployments, and compare the results head-to-head against typical cloud API baselines.
**This was developed for personal use.  It has not been tested outside of my lab, though I happily invite anyone with similar interests to collab and reach out.  I would love to expand on this, if there is interest.
Designed to give a clear, numbers-backed answer to the question every on-prem AI evaluation eventually asks: *"Is running this locally actually faster, and what does it cost us in hardware?"*

---

## Why this exists

Cloud LLM APIs bundle a lot of hidden latency — network round-trips, provider-side request queuing, rate-limit backoff — into every response. When you're running a model locally (e.g. on your own GPU box), the story is different: you trade network overhead for hardware cost. This tool quantifies that trade-off so it can be presented in a report, a client deliverable, or an internal infrastructure decision — not just asserted.

It's designed to point at any OpenAI-compatible local inference server (vLLM, TGI, llama.cpp server, Ollama's OpenAI-compatible endpoint, etc.) and produce a clean summary report.

---

## Features

- **Time-to-First-Token (TTFT)** — measured from request send to the first streamed token, the single biggest driver of *perceived* responsiveness.
- **Inter-token latency (ITL) tracking** — per-token timing captured across the full streamed response.
- **Throughput (tokens/sec)** — end-to-end generation speed for each test prompt.
- **VRAM telemetry** — background-thread GPU memory sampling (via `pynvml`) at 50 ms resolution, capturing:
  - Idle VRAM (model weights loaded, no request in flight)
  - Peak VRAM during generation
  - KV-cache growth per request
- **Cloud baseline comparison** — every local result is benchmarked against configurable cloud-API assumptions (base latency + network tax, average throughput) to produce a "local responds *N*x faster" figure.
- **Multi-prompt test suite** — runs a configurable list of representative prompts and reports averaged statistics rather than a single noisy sample.
- **Data sovereignty statement** — the report explicitly confirms zero external API calls and zero bytes of data leaving the local environment, useful for compliance-sensitive engagements.
- **Graceful degradation** — runs fine without `pynvml` installed (VRAM section is simply omitted with a warning), so the timing benchmarks work on any machine.

---

## Requirements

- Python 3.8+
- A running local inference server exposing an **OpenAI-compatible** `/v1/chat/completions` streaming endpoint (default: `http://localhost:8000/v1/chat/completions`)
- An NVIDIA GPU + drivers if you want VRAM telemetry (optional)

### Python dependencies

```bash
pip install requests pynvml
```

> `pynvml` is optional — if it's not installed, the script still runs and simply disables the VRAM section of the report.

---

## Installation

```bash
git clone https://github.com/<your-org>/sovereign-ai-benchmark.git
cd sovereign-ai-benchmark
pip install -r requirements.txt
```

**`requirements.txt`**
```
requests
pynvml
```

---

## Usage

1. Start your local inference server (example using vLLM):
   ```bash
   python -m vllm.entrypoints.openai.api_server \
     --model Qwen/Qwen2.5-32B-Instruct \
     --port 8000
   ```

2. Run the benchmark:
   ```bash
   python LLM-Benchmark.py
   ```

3. Review the generated report, printed directly to the console:

   ```
   =================================================================
    S&T SYSTEMS GROUP: HARDWARE & SOVEREIGNTY PERFORMANCE REPORT
   =================================================================
   Target Model: qwen-32b-instruct (Strict On-Premise)
   -----------------------------------------------------------------

   [ LATENCY & GENERATION SPEED ]
   Local TTFT:        210.45 ms
   Cloud Baseline:    850 ms + 150 ms (Network Tax)
   Advantage:         Local responds 4.75x faster.

   Local Throughput:  38.20 Tokens/Sec
   Cloud Baseline:    40 Tokens/Sec

   [ HARDWARE UTILIZATION (VRAM) ]
   Model Idle VRAM:   19.84 GB (Weights loaded)
   Max Peak VRAM:     22.10 GB (During generation)
   Avg Context Cost:  312.55 MB per request (KV Cache Growth)

   Status:            HARDWARE EFFICIENT. Context limits safely maintained.

   [ DATA SOVEREIGNTY ]
   Data Exposure:     0 Bytes Leaked
   External APIs:     0 Calls Made
   =================================================================
   ```

---

## Configuration

All configuration lives at the top of `LLM-Benchmark.py`:

| Variable | Description | Default |
|---|---|---|
| `LOCAL_API_URL` | Endpoint of your local OpenAI-compatible chat completions API | `http://localhost:8000/v1/chat/completions` |
| `MODEL_NAME` | Model identifier sent in each request payload | `qwen-32b-instruct` |
| `GPU_INDEX` | Index of the GPU to monitor for VRAM telemetry | `0` |
| `CLOUD_BASELINES` | Dict of assumed cloud API figures (`network_queue_penalty_ms`, `ttft_ms`, `throughput_tps`) used for the comparison section | see script |
| `test_prompts` | List of prompts run in the benchmark suite (in `__main__`) | 3 representative prompts |

Adjust `CLOUD_BASELINES` to reflect whichever provider you're benchmarking against, and swap in prompts representative of your actual production workload for the most meaningful numbers.

---

## How it works

```
┌─────────────────────┐
│   Test prompt list   │
└──────────┬───────────┘
           │
           ▼
┌─────────────────────────────┐      ┌───────────────────────┐
│  run_performance_test()      │◄────►│   VRAMMonitor thread   │
│  - streams chat completion   │      │  (50ms polling loop)  │
│  - times first + each token  │      │  tracks peak/idle VRAM│
└──────────┬────────────────────┘     └───────────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  generate_sovereignty_report │
│  - averages TTFT/throughput  │
│  - compares to cloud baseline│
│  - prints formatted report   │
└───────────────────────────────┘
```

Each test prompt is run sequentially, with a short pause between requests to let the KV cache settle. VRAM sampling runs in a background thread for the duration of each request so peak memory is captured even between streamed chunks.

---

## Roadmap / ideas for extension

- Export results to CSV/JSON for tracking benchmarks over time or across hardware configs
- Multi-GPU support (aggregate VRAM across devices for tensor-parallel deployments)
- Configurable concurrency (simulate multiple simultaneous users)
- Percentile latency reporting (p50/p90/p99) in addition to means
- CLI flags for endpoint, model, and prompt file instead of editing constants in-script

---

## License

Add your preferred license here (e.g. MIT, Apache 2.0) — none specified yet.

## Disclaimer

Cloud baseline figures are illustrative defaults for comparison purposes and should be updated with numbers measured against your actual provider/plan for an accurate apples-to-apples comparison.# LLM-Benchmark
