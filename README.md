TapeGuide

TapeOut, explained in plain language, with live data read directly from X Layer.

Live site: https://flooziofficial.github.io/tapeout-viewer/

Built for the X Layer TapeOut Accelerate hackathon. TapeGuide is an unofficial community project and is not affiliated with X Layer or TapeOut.

The problem

TapeOut is a new and technical idea: transistor tokens, circuit NFTs and on-chain processors. Newcomers often find it confusing, and there is no beginner-friendly place to learn it and see what exists on X Layer without reading contract code.

What it does

- Interactive NAND gate: TapeOut is built from NAND gates. Users flip two switches, watch the output, and see how tying the inputs together turns a NAND into a NOT gate.
- TapeOut in 60 seconds: a plain-language explanation of transistors, circuits and processors, summarized from the TapeOut Protocol paper.
- Live X Layer data: the latest block number and the number of TapeOut processors, read from the TapeOut factory contract.
- Processor browser: every processor, newest first, with names and addresses, a search box, "Load 10 more", and a link to the block explorer.

 How it uses TapeOut

It reads onchain data from the TapeOut processor factory on X Layer mainnet (chain 196):

- Factory contract: `0x1f09daefa827f02cbb40967cc91b259763760761`
- `cpuCount()` for the number of processors
- `cpuAt(i)` (with a fallback to `cpus(i)`) for each processor address
- `name()` on each processor contract for its name

All reads are read-only calls through public X Layer RPC endpoints. No wallet, no transactions and no fees. If one endpoint fails, the page retries and falls back to a second one.

Target users

Students, new builders and community members who want to understand TapeOut before building on it. They can be reached through TapeOut and X Layer community channels (Telegram and X).

Proposed revenue model

TapeGuide is free for learners. Possible income, not yet active: sponsored placement from TapeOut projects that want to reach new builders, and paid workshops or guides.

 Honest limitations

- It only reads data. It does not create circuits or processors yet.
- Search only covers the processors already loaded on the page.
- The explainer is a simplified summary and may miss details.
- Names come from each processor contract and may be missing.

What was built during the event

The whole project was built during the hackathon: the interactive NAND gate, the explainer, the live data reads, and the processor browser.

Built with

Plain HTML, CSS and JavaScript, hosted free on GitHub Pages. Built by a first-time coder with AI assistance.

Plans

- A "try a circuit" feature using TapeOut's free read-only evaluation.
- Short guides for building a first circuit.
