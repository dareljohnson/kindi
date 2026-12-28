# Jan user-testing screenshots (Kindi 1.3.4 + Ai2 branch, RTX 4080 Laptop 12 GB)

Captured 2026-12-27 from the Jan desktop app (v0.8.x migrated data, data folder C:\Users\darel\jan) on the
Kindi server at http://127.0.0.1:8094/v1, custom provider "Kindi" (OpenAI-compatible).

| file | model (selector in the screenshot) | thread | what it shows |
|---|---|---|---|
| 01_molmo3-4b_image_qa_jan.png | molmo3-4b | 0f8d3ac1 (21:23) | image attached in Jan (dog photo) + "What is this?" -> "The animal in the image is a dog..." |
| 02_olmo-3-7b-think_jan.png | olmo-3-7b-think | bf105374 (21:07) | Think variant: "Thought for 4s" reasoning block + answer "Hello! How can I assist you today?"; second turn "Who are you?" -> reasoning + reply (note: the 7B invents an OpenAI/GPT identity - model knowledge gap) |
| 03_molmo3-4b_image_qa_2_jan.png | molmo3-4b | 0f8d3ac1 (21:26) | two car photos + "What is the make and model of the car in the photo?" -> "silver 2020/2021 Nissan Leaf SUV" |

Server packs: molmo3-4b = .models\molmo3\pack (Molmo3-4B text Q4_K_M + molmo3-4b-mmproj-f16.gguf tower loaded);
olmo-3-7b-think = ~/.kindi/packs/olmo-3-7b-think (Olmo-3-7B-Think Q4_K_M).
Jan change made for the Molmo3 test: the Kindi provider's molmo3-4b entry got capabilities ["completion","vision"]
(settings.json backed up to C:\Users\darel\jan\backups\settings-before-vision-20261227-211735.json).

## Added: complex reasoning example for olmo-3-7b-think (04-06)

| file | what it shows |
|---|---|
| 04_olmo-3-7b-think_garden_answer_jan.png | Final answer of the garden problem (quadratic worked through: w(w+3)=40 -> (w+8)(w-5)=0 -> 5 m x 8 m, verified 5x8=40), "Thought for 1m 2s", 3627 tokens, 55 tok/s |
| 05_olmo-3-7b-think_garden_question_answer_jan.png | the question + the collapsed thought header + the full answer |
| 06_olmo-3-7b-think_garden_thought_expanded_jan.png | the "Thought for 1m 2s" reasoning block expanded (problem set-up, factoring, checking) |

Prompt: "A rectangular garden is 3 metres longer than it is wide and has an area of 40 square metres. What are the
dimensions of the garden? Show your reasoning, then state the final answer."
Server for 04-06: `KINDI_MAX_TOKENS=4096` (Kindi's default 1024 tokens is spent inside the Think variant's reasoning,
so Jan's reply came back finish_reason=length with no final section; with 4096 the answer completed).
Earlier attempts kept as failed evidence: same question and a Python question at the default 1024 -> reasoning
truncated ("Done", 1024 tokens, no answer section).
Server now running (background): olmo-3-7b-think on 127.0.0.1:8094, KINDI_MAX_TOKENS=4096.

## Added: complex (chart) example for molmo3-4b (07)

| file | what it shows |
|---|---|
| 07_molmo3-4b_chart_reasoning_jan.png | A synthetic bar chart of fruit sales (Apples 12, Oranges 7, Pears 15, Grapes 9) pasted into Jan (Ctrl+V) with the question "Which fruit had the highest sales, which had the lowest, and what is the total...?" -> "Highest: Pears (15 units); Lowest: Oranges (7 units); Total: 15 + 12 + 7 + 9 = 43 units", 94 tokens at 100 tok/s |
| test_chart_fruit_sales.png | the 1100x640 source chart image |

Server: molmo3-4b pack (.models\molmo3\pack), KINDI_MAX_TOKENS=4096, port 8094; Jan model molmo3-4b with vision
capability. Thread title "Which Fruit Had the Hi..." (21:39).

## Added: harder (two-part algebra) example for olmo-3-7b-think (08-09)

| file | what it shows |
|---|---|
| 08_olmo-3-7b-think_boat_problem_answer_jan.png | Question: downstream 30 km in 2 h, upstream in 3 h; speed of boat and current, then time for 50 km in still water. "Thought for 35s"; summary "12.5 km/h, 2.5 km/h, 4 hours"; Reasoning steps 1-2 with equations |
| 09_olmo-3-7b-think_boat_problem_final_jan.png | Steps 3-4 (solve system: b=12.5, c=2.5; t=50/12.5=4 h) and boxed Final Answers, 2498 tokens at 58 tok/s |

All three answers correct (12.5 km/h, 2.5 km/h, 4 hours). Server: olmo-3-7b-think pack, KINDI_MAX_TOKENS=8192, port 8094.
Thread title "A boat travels 30 km d..." (21:41).

## Added: very hard programming problem for olmo-3-7b-think (10-12)

| file | what it shows |
|---|---|
| 10_olmo-3-7b-think_trapping_rain_water_question_approach_jan.png | Question (Trapping Rain Water, O(n) time / O(1) space, trace the sample), "Thought for 2m 14s", the Approach (two-pointer, left_max/right_max, move the shorter side, update total) |
| 11_olmo-3-7b-think_trapping_rain_water_code_jan.png | the complete Python `max_trapped_water(heights)` solution (correct two-pointer algorithm) |
| 12_olmo-3-7b-think_trapping_rain_water_trace_answer_jan.png | the step-by-step trace (steps 2-12) and "Final Answer: The total trapped water ... is 6" (correct), 8049 tokens at 49 tok/s |

Server: olmo-3-7b-think pack, KINDI_MAX_TOKENS=12288, port 8094. Thread "Hard programming pro..." (21:46).

## Added: Jan configuration screenshots (13-15)

Jan v0.8.8, data folder C:\Users\darel\jan, settings.json (model-provider state).

| file | what it shows |
|---|---|
| 13_jan_config_kindi_provider.png | Settings -> Model Providers -> Kindi: Base URL http://127.0.0.1:8094/v1, API key set (masked), Models olmo-3-7b-instruct, olmo-3-7b-think, molmo3-4b (eye/tools icons) |
| 14_jan_config_add_custom_provider_filled.png | "Add Custom Provider" dialog: Provider name "Kindi", API format OpenAI-compatible, Base URL http://127.0.0.1:8094/v1, API key none |
| 15_jan_config_edit_model_molmo3_vision.png | "Edit Model: molmo3-4b" dialog: the Vision toggle on (the capability that lets Jan attach images) |

Steps: Settings -> Model Providers -> "+" -> Add Custom Provider (name Kindi, OpenAI-compatible, http://127.0.0.1:8094/v1,
key none) -> Models "+" -> id olmo-3-7b-instruct / olmo-3-7b-think / molmo3-4b -> pencil on molmo3-4b -> Vision on -> Save.
Server must serve the matching pack (olmo-3-7b-* or molmo3-4b) on 8094.

## Added: Docker smoke test with Jan (16-17)

Image `kindi:ai2` built from the feature branch (`docker build -f docker/Dockerfile .`, 4.0 GB; cu12 venv: Python 3.11,
torch 2.6.0, cupy-cuda12x 13.6.0, Pillow 12.2.0, NVRTC 12.4), run with `--gpus all -p 127.0.0.1:8094:8093`, models in a
Docker named volume (`kindi-ai2-data:/data`), `KINDI_MODEL=` the GGUF (entry point builds the pack in the container).

| file | what it shows |
|---|---|
| 16_jan_docker_molmo3_chart.png | Jan -> container (molmo3-4b): chart + question -> "Pears 15 highest / Oranges 7 lowest / 43 units" (189 tokens, 98 tok/s; prompt 1420 tokens, 0.59 s warm, 41.9 s first request) |
| 17_jan_docker_olmo-3-7b-think.png | Jan -> container (olmo-3-7b-think): "3 workers 12 h -> 4 workers?" -> "Thought for 30s" + reasoning + "9 hours" (1923 tokens at 52.9 tok/s; prompt 244 tokens, 5.18 s first request) |

Note: a Windows bind mount (-v C:/.../.models:/data/models) made the first image prefill take > 280 s: the dense engine
memory-maps the GGUF and the TC decoder build reads it through Docker Desktop's 9p file sharing (CPU-bound page faults
in dense_ref.t / qt, shown by a PYTHONFAULTHANDLER stack). With the GGUF in a Docker volume (Linux side) the same request
takes 41.9 s cold and 0.59 s warm. Not a code defect; use a volume (or WSL path) for model files on Docker Desktop.
