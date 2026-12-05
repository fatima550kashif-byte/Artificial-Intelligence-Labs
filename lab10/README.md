## Lab 10 Summary & Observations

- **Main Multi-Agent Workflow (`run_safe` + `build_basic_crew`):**
  - Ran sequentially with **Senior Researcher** (`SerperDevTool`) and **Senior Writer** (`gemini/gemini-3.5-flash-lite`) on **`"Gold price"`** (saved to `output/gold_price.md`) and **`"iPhone price"`** (saved to `output/iphone_price.md`).
- **Exercise 1 (Verbose Trace):** Captured full step-by-step execution traces showing task start, Serper search queries/results, agent reasoning, and task completion.
- **Exercise 2 (`temperature=0.0` vs. `temperature=1.0` on `"manus ai vs v0.app"`):** Saved both outputs (`output/manus_ai_vs_v0_app_temp0.md` and `output/manus_ai_vs_v0_app_temp1.md`). `temperature=0.0` produced more deterministic/focused phrasing, whereas `temperature=1.0` introduced slightly more varied phrasing and tone.
- **Exercise 3 (No-Tool Hallucination Test):** Running the researcher without `SerperDevTool` (`with_tools=False`) forced reliance on parametric memory, increasing the risk of unverified or speculative claims (such as specific benchmark figures or ungrounded market/product claims).
- **Exercise 4 (Fact-Check Editor Agent):** Added a third sequential **Fact-Check Editor** agent (`context=[t1, t2]`) to audit the writer's article against the researcher's report, flag unsupported claims, and output a corrected Markdown version (`output/manus_ai_vs_v0_app_edited.md`).
