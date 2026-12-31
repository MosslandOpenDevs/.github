<div align="center">
  <a href="https://github.com/MosslandOpenDevs">
    <img src="https://github.com/user-attachments/assets/6abd5aee-57d3-4967-881c-e691f3123e8e" width="220" alt="Mossland Open Developers Logo">
  </a>
  <h1>Mossland Open Developers</h1>
  <p>
    Public repositories and builder resources for Mossland. See each repository for its license.
  </p>
  <p>
    <!-- opendevs-badges:start -->
    <a href="https://moss.land/"><img src="https://img.shields.io/badge/Website-moss.land-2563eb?style=flat" alt="Website: moss.land"></a>
    <!-- opendevs-badges:end -->
    <a href="https://medium.com/mossland-blog">
      <img src="https://img.shields.io/badge/Blog-Medium-12100E?style=flat&logo=medium" alt="Blog: Medium">
    </a>
    <a href="https://disclosure.moss.land">
      <img src="https://img.shields.io/badge/Disclosures-disclosure.moss.land-3366FF?style=flat" alt="Disclosures: disclosure.moss.land">
    </a>
    <a href="mailto:contact@moss.land">
      <img src="https://img.shields.io/badge/Contact-contact%40moss.land-D14836?style=flat&logo=gmail&logoColor=white" alt="Contact: contact@moss.land">
    </a>
  </p>
</div>

---

## 🚀 Who We Are

Mossland began in 2018 as an AR and metaverse game studio and now builds **open infrastructure for a society living with AI** — AI governance, and AI data and research services — alongside experimental physics simulation research. Moss Coin (MOC) holders vote on governance proposals on [Agora](https://agora.moss.land/), and progress is reported in [public disclosures](https://disclosure.moss.land/).

This GitHub organization hosts Mossland's public repositories, experiments, documentation, and developer programs. Licensing varies by repository; other official services operate from private source repositories under [MosslandCore](https://github.com/MosslandCore).

---

## 🧪 Research Spotlight

### [Physical Simulation Lab](https://github.com/MosslandOpenDevs/physical-sim-lab)

Reproducible OpenUSD physics experiments (service lifecycle stage: `Lab`, per [MIP-1](https://agora.moss.land/proposals/6a85129f8be190cf5d2ebcc1)) covering rigid-body contact, robot manipulation, rack cable insertion, wafer transfer, automotive fixture fit, and building simulations.

**[Report 04 · Still upright. Did it get through?](https://mosslandopendevs.github.io/physical-sim-lab/reports/04/?lang=en)** *(latest as of 2026-12-23)* — Across 17 simulated courses, a G1 robot walked without a terrain map. On 9 cm steps, the right shin link touched the edge 124 ms before the fall; on 12 cm steps, it avoided the fall threshold but never cleared the course.

[Explore experiments](https://mosslandopendevs.github.io/physical-sim-lab/explore/) · [Compare 9 and 12 cm steps (3D)](https://mosslandopendevs.github.io/physical-sim-lab/robots/workspace/terrain.html?lang=en&a=stairs3&b=stairs4&ms=2398) · [All reports](https://mosslandopendevs.github.io/physical-sim-lab/reports/?lang=en) · [Interactive heatmap and 3D simulation](https://mosslandopendevs.github.io/physical-sim-lab/)

<a href="https://mosslandopendevs.github.io/physical-sim-lab/reports/04/?lang=en"><img src="https://raw.githubusercontent.com/MosslandOpenDevs/physical-sim-lab/cea03eed5f67de2cced96e43232f6e94d9e5fe2e/web/public/reports/04/en.webp" alt="Report 04 preview comparing G1 9 cm and 12 cm step courses" width="720"></a>

<details>
  <summary>More demos and robot challenges</summary>

- **Cable alignment** · [Cable alignment and slack comparison](https://github.com/MosslandOpenDevs/physical-sim-lab#compare-alignment-and-slack)
- **Building demos** · [Building self-shadow and cooling](https://mosslandopendevs.github.io/physical-sim-lab/solar/) · [HVAC and smoke-control replay](https://mosslandopendevs.github.io/physical-sim-lab/fire/) · [Vestibule door and airflow](https://mosslandopendevs.github.io/physical-sim-lab/door/) · [Overhang depth and indoor sunlight](https://mosslandopendevs.github.io/physical-sim-lab/daylight/)
- **Robot challenges** · [Go2 landing leaderboard](https://mosslandopendevs.github.io/physical-sim-lab/robots/landing/) · [G1 walking leaderboard](https://mosslandopendevs.github.io/physical-sim-lab/robots/g1/#leaderboard) · [FR3 obstacle reach](https://mosslandopendevs.github.io/physical-sim-lab/robots/reach/)

</details>

### Early experiments

*Exploratory projects not listed in the [Mossland Ecosystem Registry](https://links.moss.land/ecosystem-registry.json) (v1.1.3, checked 2026-12-24); not official Mossland services.*

- **[Kokdu](https://github.com/MosslandOpenDevs/kokdu)** — 2D character rigging tool (0.1.0 alpha) that turns layered illustrations into animated characters for web runtimes.
- **[mossland-edge-vision](https://github.com/MosslandOpenDevs/mossland-edge-vision)** — Browser-based prototype for comparing computer vision models ([demo](https://mosslandopendevs.github.io/mossland-edge-vision/)).
- **[Parallel Cities](https://github.com/MosslandOpenDevs/parallel-cities-oss)** — Interactive experiment with six cities: follow the same commuter across two versions of Seoul, or explore how a pedestrian plaza could change Shibuya ([live demo](https://mosslandopendevs.github.io/parallel-cities-oss/)).<br>  [200 cities · 267 cases](https://mosslandopendevs.github.io/parallel-cities-oss/discover.html) · [README](https://github.com/MosslandOpenDevs/parallel-cities-oss/blob/main/README.md) · [Belfast](https://mosslandopendevs.github.io/parallel-cities-oss/transfer.html?city=belfast&slot=am&late=3&limit=2) · [Medellín](https://mosslandopendevs.github.io/parallel-cities-oss/festival.html?city=medellin) · [Apia · Pago Pago](https://mosslandopendevs.github.io/parallel-cities-oss/midnight.html?city=apia&other=pagopago&minute=-540) · [Auckland](https://mosslandopendevs.github.io/parallel-cities-oss/moc-depot.html?city=auckland&date=2025-02-12&start=7&method=report&margin=0)

---

## 🛠️ Projects and Status

Official Mossland services with a public repository in this organization (verified against registry v1.1.3 as of 2026-12-23). Service lifecycle labels (`Beta`, `Lab`, `Archive`) follow the [Mossland Ecosystem Registry](https://links.moss.land/ecosystem-registry.json) ([MIP-1](https://agora.moss.land/proposals/6a85129f8be190cf5d2ebcc1)); if this page and the registry differ, the registry prevails. For the broader directory of official domains and services — including services with private source repositories — see [links.moss.land](https://links.moss.land/). Public disclosures are hosted in [mossland/Disclosure-and-Materials](https://github.com/mossland/Disclosure-and-Materials).

| Service | Service lifecycle | Public repositories |
|---|---|---|
| [Agora](https://agora.moss.land/) | Beta | [Agora](https://github.com/MosslandOpenDevs/Agora) *(documentation only; application source is private)* |
| [Alpha](https://alpha.moss.land/) | Beta | [alpha](https://github.com/MosslandOpenDevs/alpha) · [alpha-mcp](https://github.com/MosslandOpenDevs/alpha-mcp) |
| [Mossverse](https://wa.moss.land/) | Beta | [mossverse-wa-map](https://github.com/MosslandOpenDevs/mossverse-wa-map) |
| [Verified Links](https://links.moss.land/) | Beta | [links](https://github.com/MosslandOpenDevs/links) |
| [BRIDGE](https://bridge.moss.land/) | Lab | [bridge-2026](https://github.com/MosslandOpenDevs/bridge-2026) |
| [Governance Monitor](https://monitor.moss.land/) | Lab | [pixel-agent-lab](https://github.com/MosslandOpenDevs/pixel-agent-lab) |
| [MOSS.AO](https://ao.moss.land/) *(see note)* | Lab | [agentic-orchestrator](https://github.com/MosslandOpenDevs/agentic-orchestrator) |
| [Physical Simulation Lab](https://mosslandopendevs.github.io/physical-sim-lab/) | Lab | [physical-sim-lab](https://github.com/MosslandOpenDevs/physical-sim-lab) |
| [Algora](https://algora.moss.land/en) *(read-only)* | Archive | [Algora](https://github.com/MosslandOpenDevs/Algora) |

- **MOSS.AO:** On 2026-12-06, [agentic-orchestrator#5102](https://github.com/MosslandOpenDevs/agentic-orchestrator/pull/5102) was merged to disable paid-model generation for debates and reviews; under this configuration, debates run on a local model only (see the [ecosystem registry](https://links.moss.land/ecosystem-registry.json) and repository for current status).
- **Algora:** Entered the [MIP-1](https://agora.moss.land/proposals/6a85129f8be190cf5d2ebcc1) `Archive` stage on 2026-09-02. Both the site and the GitHub repository are read-only.

---

## 🏛️ Governance & Developer Resources

Documentation and developer-program repositories listed separately from the services above:

- **[MossDAO](https://github.com/MosslandOpenDevs/MossDAO)** — Governance model, proposal process, and DAO documentation.
- **[Voting Lab](https://github.com/MosslandOpenDevs/voting-lab)** — Compare DAO voting power, delegation, quorum and ranked ballots with synthetic examples or local Snapshot data. *(Governance experiment; not listed in the [Mossland Ecosystem Registry](https://links.moss.land/ecosystem-registry.json) as of 2026-12-23 and not an official Mossland voting platform.)*
- **[MosslandDeveloperSupportProgram](https://github.com/MosslandOpenDevs/MosslandDeveloperSupportProgram)** — Developer support program overview and documentation.

---

## 🗄️ Archive & Historical Projects

`Archive` in the table above is a MIP-1 service lifecycle stage; "GitHub-archived" below means the repository is read-only on GitHub. Algora is listed in the services table above. Browse [all GitHub-archived repositories](https://github.com/orgs/MosslandOpenDevs/repositories?q=archived%3Atrue) or explore selected repositories below:

**GitHub-archived**

- **[agentic-assurance-profile](https://github.com/MosslandOpenDevs/agentic-assurance-profile)** — Assurance profile for agent-built software (used 2026-07 to 2026-12).
- **[governance-sandbox](https://github.com/MosslandOpenDevs/governance-sandbox)** — Experimental governance checklist CLI.
- **[mossland-city-life-sim](https://github.com/MosslandOpenDevs/mossland-city-life-sim)** — Shelved Godot prototypes of a Mossland City life sim game, with a record of why they were dropped (not maintained; not an official Mossland service).
- **[mossverse](https://github.com/MosslandOpenDevs/mossverse)** — Legacy repository; for Mossverse maps, see [mossverse-wa-map](https://github.com/MosslandOpenDevs/mossverse-wa-map).

**Historical references (not GitHub-archived)**

- **[Hackathon](https://github.com/MosslandOpenDevs/Hackathon)** — Earlier hackathon and Mossverse mini-service materials.
- **[Brand-Identity](https://github.com/MosslandOpenDevs/Brand-Identity)** — 2021 brand identity refresh materials (for current identity, see [moss.land](https://moss.land/)).

---

## 🤝 How to Contribute

We welcome community contributions — code, docs, ideas, and fixes.

- Choose a repository that accepts contributions and read its README (and `CONTRIBUTING.md`, if available).
- Keep PRs focused: **what changed / why / how to test**.
- For non-security questions, open an issue if the repository accepts issues.
- Maintaining a repository README? See the [shared badge conventions](https://github.com/MosslandOpenDevs/.github#readme-badges).

---

## 🏢 Explore the Ecosystem

Looking for something else? Visit our other official accounts:

| Account | Description |
|---|---|
| 📌 **[mossland](https://github.com/mossland)** | **Main portal.** Disclosures, Moss Coin (MOC) contract, and project index. |
| 🛡️ **[MosslandCore](https://github.com/MosslandCore)** | **Internal core.** Private infrastructure and production services. |

---

## 🚨 Security

If you believe you've found a security issue, **please do not open a public issue.** Email **[contact@moss.land](mailto:contact@moss.land)** privately.

---

<div align="center">
  <sub>© MOSSLAND LTD. · Singapore</sub>
</div>

---

Authoring: **AI-assisted · human-reviewed** (the December 2026 organization profile refresh and late-December updates) · [AI-Generated Content Labelling Policy v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
