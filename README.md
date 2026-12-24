<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="Abhinav Pandey, Lead, AI Observability &amp; Autonomous Systems at Splunk, a Cisco company, San Francisco" src="./banner-light.svg" width="100%">
</picture>

<h3>By day I lead AI observability and autonomous systems at Splunk, a Cisco company.<br>On my own time I build projects like <a href="https://keylore.ai">keylore.ai</a> and open-source tools for AI agents.</h3>

<p>
  <a href="https://keylore.ai"><img alt="keylore.ai, a mind you own" src="https://img.shields.io/badge/keylore.ai-A%20mind%20you%20own-C9A227?style=flat-square&logoColor=white"></a>
  <a href="https://x.com/pandeaby"><img alt="X profile @pandeaby" src="https://img.shields.io/badge/X-%40pandeaby-000000?style=flat-square&logo=x&logoColor=white"></a>
  <a href="https://huggingface.co/pandeyaby"><img alt="Hugging Face profile @pandeyaby" src="https://img.shields.io/badge/Hugging%20Face-%40pandeyaby-FFD21E?style=flat-square&logo=huggingface&logoColor=black"></a>
  <img alt="Based in San Francisco" src="https://img.shields.io/badge/San%20Francisco-0969DA?style=flat-square&logo=googlemaps&logoColor=white">
</p>

</div>

---

## Live projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://keylore.ai"><img src="./keylore-home.png" alt="keylore.ai homepage: Everything you know, awake right now" width="100%"></a>
      <h3><a href="https://keylore.ai">keylore.ai</a> · A mind you own</h3>
      A personal AGI built from voice notes. You record <i>lores</i> in your own voice, and they become memory your avatar reasons from, so it answers as you, out of what you actually said.
      Your memory stays yours: a zero-knowledge vault, full export at any time, your choice of model (Claude by default, or your own Anthropic, OpenAI or Google key, or a model server you run yourself), and recordings that can live in your own bucket.
      <br><br>
      <a href="https://keylore.ai"><img alt="Visit keylore.ai" src="https://img.shields.io/badge/Visit-keylore.ai-C9A227?style=for-the-badge"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pandeyaby.github.io/why-next/"><img src="./whynext-home.png" alt="Why Next? homepage: One small step, then the next one" width="100%"></a>
      <b><a href="https://pandeyaby.github.io/why-next/">Why Next?</a></b> · A free learning map for ages 2–18<br>
      Short lessons that build on each other. Your child learns the idea, and you get a note on how to help at home. <a href="https://github.com/pandeyaby/why-next">Source and data on GitHub</a>.<br><br>
      <a href="https://pandeyaby.github.io/why-next/"><img alt="Visit the Why Next? site" src="https://img.shields.io/badge/Visit-Why%20Next%3F-1F2328?style=flat-square"></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://webuzz-swart.vercel.app/"><img src="./webuzz-home.png" alt="Webuzz homepage: Agents + meetings in one calm workspace" width="100%"></a>
      <b><a href="https://webuzz-swart.vercel.app/">Webuzz</a></b> · Agents + meetings in one calm workspace<br>
      An invite-first workspace with agents beside chat, small-room meetings and 1:1 calling.<br><br>
      <a href="https://webuzz-swart.vercel.app/"><img alt="Visit the Webuzz site" src="https://img.shields.io/badge/Visit-Webuzz-1F2328?style=flat-square"></a>
    </td>
  </tr>
</table>

## What I work on

At **Splunk, a Cisco company**, I lead work on **AI observability and autonomous systems**. Two areas I focus on:

- **Agent Observability**: seeing what AI agents do in production and whether they can be trusted.
- **AppDynamics on-prem component diagnosis**: working out which on-prem AppDynamics component is unhealthy, and why.

Outside work I build and ship side projects end to end, from **keylore.ai** to **Why Next?** and **Webuzz**. I also publish open-source tools that ask the same trust questions of agents: did a run really succeed, what did it cost, what did it touch, and can we trust the grade it got?

```python
class Abhinav:
    role = "Lead, AI Observability & Autonomous Systems @ Splunk (a Cisco company)"
    focus = ["Agent Observability", "AppDynamics on-prem diagnosis", "LLM evals"]
    projects = ["keylore.ai", "Why Next?", "Webuzz"]
    builds_with = ["Claude", "Cursor", "Grok"]
    runs_locally = "Ollama on Apple Silicon"
    education = "MS Computer Science, Utah State University"
```

## Open source I'm proudest of

**[RunActuals](https://github.com/pandeyaby/runactuals)**: *claims versus actuals, for every agent run.*

RunActuals is a self-hosted, OpenTelemetry-native flight recorder for AI agents. It stops trusting what the agent says about itself and checks each run against outside evidence, such as a commit on the branch or a green CI run. For every run it answers four questions:

| Question | How RunActuals answers it |
|---|---|
| Did the run really succeed? | Compares the claimed status with outside evidence, and catches both false failures and false successes. |
| What did each result cost? | Reports cost per **verified** outcome, not tokens per call. |
| Is it stuck or drifting? | Flags repeated identical tool calls, retry storms and quality that keeps dropping. |
| What did it touch? | Keeps an audit timeline of approvals, sends, writes, posts, deletes and spend. |

<p>
  <img alt="Written in Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="OpenTelemetry native" src="https://img.shields.io/badge/OpenTelemetry-native-425CC7?style=flat-square&logo=opentelemetry&logoColor=white">
  <img alt="Apache-2.0 license" src="https://img.shields.io/badge/license-Apache--2.0-0969DA?style=flat-square">
  <img alt="Status: v0.1 pre-alpha" src="https://img.shields.io/badge/status-v0.1%20pre--alpha-BC4C00?style=flat-square">
</p>

## More open-source work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pandeyaby/AOMB"><b>AOMB</b></a> · Autonomous Observability Model Breeder<br>
      A small language model that learns what normal telemetry looks like, and an AI research agent that tries to improve it while you sleep. Next-token surprise on traces and logs becomes the anomaly signal.<br><br>
      <img alt="Written in Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
      <img alt="Runs on Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white">
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/pandeyaby/DIPTYCH"><b>DIPTYCH</b></a> · Paired-trace grading<br>
      Grades requirements that one execution can't show, by running a pair of traces. Aimed at people who build benchmarks or graders for agent-written controllers.<br><br>
      <img alt="Written in Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
      <img alt="LLM evals" src="https://img.shields.io/badge/LLM%20evals-8250DF?style=flat-square">
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/pandeyaby/ZERODAY"><b>ZERODAY</b></a> · Defensive vulnerability localization<br>
      Given a CWE, CVE or GHSA and a repo you're authorized to assess, it ranks the files a reviewer should read first, with the line, the code and the reason, and writes standard SARIF. It runs locally with no API keys.<br><br>
      <img alt="Written in TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
      <img alt="Writes SARIF output" src="https://img.shields.io/badge/SARIF-output-59636E?style=flat-square">
    </td>
  </tr>
</table>

## The journey so far

<table>
  <tr><th>When</th><th>Role</th><th>Where</th></tr>
  <tr><td nowrap>Oct&nbsp;2023&nbsp;→</td><td>Lead, AI Observability & Autonomous Systems</td><td><b>Splunk (a Cisco company)</b></td></tr>
  <tr><td nowrap>Sep&nbsp;2022&nbsp;–&nbsp;Oct&nbsp;2023</td><td>Software Engineer IV</td><td><b>Cisco</b></td></tr>
  <tr><td nowrap>May&nbsp;2021&nbsp;–&nbsp;Sep&nbsp;2022</td><td>Software Engineer III</td><td><b>Cisco</b></td></tr>
  <tr><td nowrap>Mar&nbsp;2020&nbsp;–&nbsp;May&nbsp;2021</td><td>Software Engineer II</td><td><b>Cisco</b></td></tr>
  <tr><td nowrap>Jun&nbsp;2019&nbsp;–&nbsp;Dec&nbsp;2019</td><td>Engineering Intern</td><td><b>Cisco</b></td></tr>
  <tr><td nowrap>2017&nbsp;–&nbsp;2019</td><td>MS Computer Science (neural networks, intelligent systems, distributed systems, data science)</td><td><b>Utah State University</b></td></tr>
</table>

## Stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white">
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white">
  <img alt="Cursor" src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white">
</p>

## GitHub activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=pandeyaby&hide_border=true&hide_rank=true&hide=stars,issues,contribs&disable_animations=true&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=pandeyaby&hide_border=true&hide_rank=true&hide=stars,issues,contribs&disable_animations=true&theme=default">
    <img alt="Abhinav's GitHub stats: commits and pull requests in the last year" height="170" src="https://github-readme-stats.vercel.app/api?username=pandeyaby&hide_border=true&hide_rank=true&hide=stars,issues,contribs&disable_animations=true&theme=default">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=pandeyaby&layout=compact&hide_border=true&disable_animations=true&exclude_repo=why-next&hide=html,css&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=pandeyaby&layout=compact&hide_border=true&disable_animations=true&exclude_repo=why-next&hide=html,css&theme=default">
    <img alt="Most used languages, excluding HTML, CSS and the Why Next? site repo: mostly Python and TypeScript" height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pandeyaby&layout=compact&hide_border=true&disable_animations=true&exclude_repo=why-next&hide=html,css&theme=default">
  </picture>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=pandeyaby&hide_border=true&theme=github-dark-blue&disable_animations=true">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=pandeyaby&hide_border=true&theme=default&disable_animations=true">
    <img alt="GitHub contribution streak: total contributions, current streak and longest streak" height="170" src="https://streak-stats.demolab.com/?user=pandeyaby&hide_border=true&theme=default&disable_animations=true">
  </picture>
</div>

## Let's talk

<div align="center">

Curious about keylore.ai, agent observability, evals, or why your agent says "done" when it isn't? Find me on X or Hugging Face.

<p>
  <a href="https://x.com/pandeaby"><img alt="X profile @pandeaby" src="https://img.shields.io/badge/X-%40pandeaby-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://huggingface.co/pandeyaby"><img alt="Hugging Face profile @pandeyaby" src="https://img.shields.io/badge/Hugging%20Face-%40pandeyaby-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"></a>
</p>

</div>
