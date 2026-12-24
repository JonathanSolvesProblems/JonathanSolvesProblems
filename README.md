<img src="assets/banner.jpg" alt="Jonathan Andrei, Senior Full Stack Developer. github.com/JonathanSolvesProblems and jonathansolvesproblems.com. Python, TypeScript, React, Next.js, LLM Agents, RAG, AWS." width="100%">


I build software that actually ships. Most of what is below started as a deadline and
ended as something that runs, against real data, in front of real users.

I work mostly in TypeScript and Python, lately on AI agents and developer tooling, and I
care more about whether a thing survives contact with real input than about how clean it
looks in a diagram.

I take on project work: AI agents, RAG pipelines, developer tooling, and integrations.
Details and selected work at [**jonathansolvesproblems.com**](https://jonathansolvesproblems.com).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/board-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/board-light.svg">
  <img alt="Shipping board: my six most recently pushed projects, with stack and date." src="assets/board-dark.svg">
</picture>

<!-- SHIPPING-LOG:START -->
| Project | What it is | Stack |
| --- | --- | --- |
| **[floodplain](https://github.com/JonathanSolvesProblems/floodplain)** | Runs the test suites of a package's dependents before and after a release, in forked Nebius San… | Python |
| **[whose-idea](https://github.com/JonathanSolvesProblems/whose-idea)** | Whose idea was that? Trace who asked for each goal in your AI agents' notes, and rewind to the… | Python |
| **[wristless](https://github.com/JonathanSolvesProblems/wristless)** | Think of a card. A webcam mentalist that tries to find it from your pulse, breathing and skin,… | JavaScript |
| **[unburnt](https://github.com/JonathanSolvesProblems/unburnt)** | An OpenClaw desk agent that opens a source's files inside an NVIDIA OpenShell sandbox with no n… | Python |
| **[twinform](https://github.com/JonathanSolvesProblems/twinform)** | Forge app that rebuilds ServiceNow catalog items as Jira Service Management request types and c… | JavaScript |
| **[twinform-docs](https://github.com/JonathanSolvesProblems/twinform-docs)** | Twinform (Forge app for Jira Service Management): user guide, privacy policy, terms of use, and… | JavaScript |
<!-- SHIPPING-LOG:END -->

<details>
<summary>How this page keeps itself current</summary>

<br>

The board is not a third-party widget. It is an SVG this repo generates from my own
push history, so it reflects what I actually touched last rather than a static image
I updated once and forgot.

```
scripts/build_profile.py     queries the GitHub API, renders both themes, rewrites the table
scripts/build_banner.py      renders the banner from assets/portrait.png
assets/board-*.svg           dark and light boards, swapped by prefers-color-scheme
.github/workflows/           re-runs the generator every Monday and commits any change
```

Run `python scripts/build_profile.py` to refresh it by hand.

</details>
