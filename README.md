### Gustavo Schneiter — AI systems engineer

I build **HuGR**: developer infrastructure that makes AI coding agents cheaper to run and harder to ship mistakes with. TypeScript · Rust · Python. Open source, MIT/Apache-2.0.

#### Start here

| Project | What it is | Proof |
|---|---|---|
| [**HuGR Lean**](https://github.com/gustavomhss/HuGR-Lean) | Deterministic local filtering of agent tool output — no model calls, byte-exact local recovery on supported paths | 2.03M-token GitHub Actions log → **3,291 tokens (99.8%)** · Node report 3,406 → 54 tokens · 4,100+ npm downloads in 2026 · [npm](https://www.npmjs.com/package/hugr-lean) · [live example](https://humangr.com/orchestra/lean) |
| [**HuGR Orchestra**](https://github.com/gustavomhss/hugr-orchestra) | Governed multi-agent coding harness: Maestro plans, specialists build, a *separate* reviewer checks, a human approves before merge | Desktop app (signed macOS builds) + CLI on npm · full relay log of every check |
| [**HuGR Fabric**](https://github.com/gustavomhss/hugr-fabric) | Native Rust process/terminal runtime for TypeScript: never hangs on exit, stops the **whole process tree** on timeout/cancel | Shared conformance suite across Node/Bun/Deno · PTY on Linux/macOS/Windows |

**Research:** [The Cheapest Output Isn’t Necessarily the Cheapest Fix](https://github.com/gustavomhss/HuGR-Lean/blob/d9dc1f44cf5a68182af3044e329b522aaa2bbb11/docs/benchmark/engineering-task-economy-article.md) — I compare context size, diagnostic visibility and recovery rather than infer task savings from output size. [Native CI-log benchmark](https://github.com/gustavomhss/HuGR-Lean/actions/runs/52424330154): 99.91% lower initial token proxy, 7/7 measured originals recovered byte-for-byte (one additional capture failed before comparison).

Side-by-side: the raw 382-line report the agent ingests vs. the 10-line summary Lean serves — selective recall, original recovered byte-for-byte:

![HuGR Lean demo](demo.gif)

Try Lean in 60 seconds:

```sh
npm i -g hugr-lean
hugr-lean doctor
```

#### Elsewhere

- Human Guardrail: [humangr.com](https://humangr.com)
- Portfolio & evidence: [gustavomhss.github.io](https://gustavomhss.github.io)
- LinkedIn: [linkedin.com/in/gustavo-schneiter](https://www.linkedin.com/in/gustavo-schneiter)
- Contact: helmold9@gmail.com

> Ship the proof with the code: every claim above links to a repo, a release, or a measured benchmark you can rerun.
