<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=170&section=header&text=Hammad%20Khan&fontSize=44&fontColor=FFFFFF&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Federated%20Learning%20%C2%B7%20Real-time%20AI%20Systems&descSize=16&descAlignY=58" width="100%"/>

<p align="center">
  <a href="https://linkedin.com/in/perfectenshclag"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/AI%20Engineer-AI%20LifeBot-2C5364?style=flat-square"/>
  <img src="https://img.shields.io/badge/IEEE%20J--BHI-First%20author%20%C2%B7%20Accepted%20Dec%202026-00629B?style=flat-square&logo=ieee&logoColor=white"/>
</p>

<p align="center">
  <i>I build AI that has to work outside the notebook: on a kiosk in a crowded hall, on a phone call in Tamil, on 40M rows of live inventory.</i>
</p>

---

## 🔬 Research

<table>
<tr>
<td width="62%" valign="top">

### FedCardioTwin
**Personalized Federated Digital Twins with Continual Adaptation and Conformal Risk Control for Cardiac Monitoring**

<img src="https://img.shields.io/badge/IEEE%20J--BHI-Accepted%20Dec%202026-00629B?style=flat-square"/> <img src="https://img.shields.io/badge/role-first%20author-555?style=flat-square"/>

- **Federated:** 6 real hospital datasets (PhysioNet/CinC 2021), non-IID, 26 classes
- **Digital twin:** per-patient adapters with a predict → compare → alert → update loop
- **Guarantees:** federated conformal risk control, false-negative rate ≤ α per hospital

<a href="https://github.com/perfectenshclag/FedCardioTwin"><img src="https://img.shields.io/badge/code-FedCardioTwin-181717?style=for-the-badge&logo=github"/></a>

</td>
<td width="38%" valign="top">

```mermaid
flowchart TB
  H1[Hospital A] & H2[Hospital B] & H3[Hospital C] --> S((Server))
  S --> T[Patient twin]
  T --> C{Conformal set<br/>FNR ≤ α}
  C -->|alert| T
```

</td>
</tr>
</table>

<details>
<summary><b>Other publications</b></summary>
<br/>

- **ICMPv6-Based Attacks Detection Using Federated Autoencoders and RL**. Springer LNNS, 2025, first author. [DOI 10.1007/978-3-032-03751-0_30](https://doi.org/10.1007/978-3-032-03751-0_30)

</details>

---

## 🏭 Production systems
<sub>AI LifeBot, 2024–present. Client code is private; architecture shown instead.</sub>

<table>
<tr>
<td width="50%" valign="top">

#### 🎙️ Real-time AI receptionist
A life-size talking avatar on a kiosk that runs the front desk:

- 👤 **Recognises** registered staff and pre-registered guests by face, and greets them by name
- ✅ **Marks attendance** automatically for staff
- 🪪 **Registers visitors** and logs guest details
- 📅 **Books appointments** and schedules meetings
- 📞 **Dials** the person a visitor asks for
- 💬 **Answers questions** by voice from the client's documents

<img src="https://img.shields.io/badge/response-~7s%20→%20~2s-2EA44F?style=flat-square"/>

`MuseTalk` `Face recognition` `WebRTC` `TURN` `FastAPI` `FAISS` `GPT-4o-mini`

</td>
<td width="50%" valign="top">

#### 📞 Vox Fabrix
Multilingual voice agents with an AI agent builder, self-healing of failed calls, CRM, campaigns and WhatsApp automations. Built on the open-source Dograh engine.

<img src="https://img.shields.io/badge/languages-Hindi%20·%20Tamil%20·%20English-6F42C1?style=flat-square"/>

`Python` `Telephony` `LLM agents` `Rules engine`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📦 Demand-planning command centre
Product-level forecasting and distributor-churn models, live for supply-chain, procurement and operations teams.

<img src="https://img.shields.io/badge/data-40M%2B%20rows%20daily-F9A825?style=flat-square"/>

`LightGBM` `N-HiTS` `TFT` `Data pipelines`

</td>
<td width="50%" valign="top">

#### 🤝 <a href="https://pitchtwin.kinshyp.ai">PitchTwin</a>
Sales reps rehearse multi-meeting deals against AI buyers that stall, object and negotiate.

<img src="https://img.shields.io/badge/status-live%20pilot-0E8A16?style=flat-square"/>

`RAG` `Multi-agent` `Scoring rubrics`

</td>
</tr>
</table>

<details>
<summary><b>Receptionist architecture: how it stays under ~2 s</b></summary>
<br/>

```mermaid
flowchart LR
  CAM[Camera] --> FR[Face<br/>recognition] --> ID{Known?}
  ID -->|staff| ATT[Mark attendance]
  ID -->|guest| G[Greet by name<br/>+ log visit]
  ID -->|new| REG[Register visitor]
  M[Mic] --> V[VAD] --> STT[Speech-to-text] --> L[LLM agent]
  L --> R[RAG<br/>FAISS]
  L --> SCH[Schedule<br/>meeting]
  L --> CALL[Dial host]
  L --> TTS[TTS] --> A[Lip-sync<br/>avatar] --> W[WebRTC<br/>+ TURN] --> K[Kiosk]
  G --> TTS
```

The voice path streams each stage into the next instead of waiting for it to finish.

</details>

---

## 🧰 Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,nodejs,docker,gcp,linux,git&perline=8"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=90&section=footer" width="100%"/>
