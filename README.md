 TapeOut Explained

A beginner-friendly guide to TapeOut on X Layer, with live data read directly from the blockchain.

Live site: https://flooziofficial.github.io/tapeout-viewer/
Built for the X Layer TapeOut Accelerate hackathon. This is an unofficial community project, not affiliated with X Layer or TapeOut.

The problem

TapeOut is a new and technical idea: transistor tokens, circuit NFTs and on-chain processors. Newcomers often find it confusing, and there is no simple place to see what exists on X Layer without reading contract code.

What it does

- Explains TapeOut in plain language (summarized from the TapeOut Protocol paper).
- Shows the live X Layer block number.
- Shows how many TapeOut processors exist, read live from the TapeOut factory contract.
- Lets users browse processors by name and address, 10 at a time, and search the ones loaded.

How it uses TapeOut

It reads onchain data from the TapeOut processor factory on X Layer mainnet (chain 196):

- Factory contract: `0x1f09daefa827f02cbb40967cc91b259763760761`
- `cpuCount()` for the number of processors
- `cpuAt(i)` (with a fallback to `cpus(i)`) for each processor address
- `name()` on each processor contract for its name

All reads are read-only calls through the public X Layer RPC (`https://rpc.xlayer.tech`). No wallet, no transactions and no fees.

Target users

Students, new builders and community members who want to understand TapeOut before building on it.

Honest limitations

- It only reads data. It does not create circuits or processors.
- Search only covers the processors already loaded on the page.
- The explainer is a simplified summary and may miss details.
- Names come from each processor contract and may be missing.

What was built during the event

The whole project was built during the hackathon: the explainer, the live data reads and the browsing interface.

Built with

Plain HTML and JavaScript, hosted free on GitHub Pages.

Plans

- A "try a circuit" feature using TapeOut's free read-only evaluation.
- Short guides for people building their first circuit.
