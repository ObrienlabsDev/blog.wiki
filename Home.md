
## Michael O'Brien | Cloud Engineer : Ex-Google | Cloud Architect / Developer | Java | CUDA | Kubernetes | GCP | AWS
### 
It is important to work in detail and deep dive technologies that are dangerous and potentially catastrophic to the Human Race.  Expanding on this - I think those of us who are empathetic (Most humans) must understand and maintain control of technologies that are generally feared and  powerful.  These technologies include Nanotechnology, Genetics, Machine Learning, Physics, Mathematics and Artificial Intelligence (both the statistical engine kind and the SSI/AGI kind).  As in there are no black boxes. 20251229

### Certificates
- GAIL - Google Certified Generative AI Leader 
- PMLE - Google Certified Professional Cloud Machine Learning Engineer
- PDBE - Google Certified Professional Cloud Database Engineer
- PDE - Google Certified Professional Cloud Data Engineer
- PCDE - Google Certified Professional Cloud Devops Engineer
- PCSE - Google Certified Professional Cloud Security Engineer
- PCNE - Google Certified Professional Cloud Network Engineer
- PCD - Google Certified Professional Cloud Developer
- PCA - Google Certified Professional Cloud Architect
- AWS-SAP - AWS Solution Architect Professional
- CNCF Kubernetes & Cloud Native Associate 
- CNCF Kubernetes & Cloud Native Security Associate
- Partner Certification https://rsvp.withgoogle.com/events/partner-learning/renew-your-google-cloud-certification

## Articles
- 2025: Performance - https://github.com/ObrienlabsDev/performance
- Latest Articles
- https://obrienlabs.medium.com/running-reasoning-llms-like-the-deepseek-r1-70b-43g-locally-for-private-offline-air-gapped-259fa437da8f
- https://obrienlabs.medium.com/running-the-larger-google-gemma-7b-35gb-llm-for-7x-inference-performance-gain-8b63019523bb

- https://github.com/ObrienlabsDev/blog/wiki/_Inspiration_Gratitude
- [Architecture](https://github.com/ObrienlabsDev/blog/wiki/Architecture)
- [AWS](https://github.com/ObrienlabsDev/blog/wiki/AWS)
- [Certification](https://github.com/ObrienlabsDev/blog/wiki/Certification)
- [Coding Languages](https://github.com/ObrienlabsDev/blog/wiki/Languages)
- [Biometric Heart Rate Streaming from Mobile Devices](https://github.com/ObrienlabsDev/blog/wiki/Biometric-Dual-Heart-Rate-Streaming-from-Mobile-Devices)
- [DevRel Developer Guide](https://github.com/ObrienlabsDev/blog/wiki/Developer-Guide)
- [Drone Streaming Extraction](https://github.com/ObrienlabsDev/blog/wiki/Drone-Streaming-Extraction)
- [CUDA based - High Performance Computing - LLM Training - Ground to GCP Cloud Hybrid](https://github.com/ObrienlabsDev/blog/wiki/CUDA-based-%E2%80%90-High-Performance-Computing-%E2%80%90-LLM-Training-%E2%80%90-Ground-to-GCP-Cloud-Hybrid)
- [Kubernetes](https://github.com/ObrienlabsDev/blog/wiki/Kubernetes)
- [Performance](https://github.com/ObrienlabsDev/blog/wiki/Performance)
- [Serverless Reference Architecture](https://github.com/ObrienlabsDev/blog/wiki/Serverless-Reference-Architecture)
- [Calling Google Cloud APIs privately from on prem using Private Service Connect](Calling-Google-Cloud-APIs-privately-from-on-prem-using-Private-Service-Connect)
- [Quantum Computing](https://github.com/ObrienlabsDev/blog/wiki/Quantum-Computing)
- [Google Gemini LLM](https://github.com/ObrienlabsDev/blog/wiki/Google-Gemini-LLM)
- [Duet AI for LLM based Acceleration in GCP](https://github.com/ObrienlabsDev/blog/wiki/Using-Duet-AI-for-LLM-based-Acceleration-in-GCP)
- [Machine Learning on Local or Cloud based NVidia or Apple GPUs](https://github.com/ObrienlabsDev/blog/wiki/Machine-Learning-on-local-or-Cloud-based-NVidia-or-Apple-GPUs)
- [LLMs - Yes and Why?](https://github.com/ObrienlabsDev/blog/wiki/LLMs-%E2%80%90-Yes-and-Why)
- [LLM and Machine Learning Custom Hardware](https://github.com/ObrienlabsDev/blog/wiki/LLM-and-Machine-Learning-Custom-Hardware)
- [Training](https://github.com/ObrienlabsDev/blog/wiki/Training)

- [70B LLaMA 2 LLM local inference on metal via llama.cpp on Mac Studio M2 Ultra - Medium](https://obrienlabs.medium.com/running-the-70b-llama-2-llm-locally-on-metal-via-llama-cpp-on-mac-studio-m2-ultra-32b3179e9cbe)
- see: https://obrienlabs.atlassian.net/wiki/spaces/LABS
- see: https://github.com/cloud-quickstart/wiki/tree/main
- see: https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki
- see: https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/wiki
- https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/blob/gh357-tef-v4-fork/z_2024_v020_pre_tef_v4/docs/google-cloud-security-controls.md
- see GCP docs - https://github.com/ObrienlabsDev/blog/blob/main/google-cloud-onboarding.md#gcp-organization-deletion


## Open Source 
- EclipseLink
- Neo4J
- ONAP
- Rancher
- - https://github.com/rancher/rancher/issues/12178
- Kubernetes
- Google Cloud Platform



## Markdown
view in vcode - shift-ctrl-v
**bold**, *italic*
> blockquote
    code
1. ordered
2. lists
    1. indented
- unordered
    - list

    <code> block indented 4 spaces or in code bracket </code>

line below

---

# diagrams
https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams

## Feature to Technology coverage mapping

```mermaid
graph LR;
  f1["create"];
  f2["read"];
  f3["update"];
  f4["delete"];
  f5["search"];

  tGFE["GFE"];
  t2["webapp"];
  t3["REST API Server"];
  t4["Sharded DB"];
  t5["Bigquery"];

  f1 --> tGFE;
  f2 --> tGFE;
  f3 --> tGFE;
  f4 --> tGFE;
  f5 --> tGFE;
  f2 --> t2;
  f3 --> t3;
  f5 --> t5;
```


```mermaid
graph LR;
  n1["Design"];
  n2["Implementation"];
  n3["Code Review"];
  n4["Merge"];
  n5["Research"];
  n1 -->|hand-off| n2;
  n2 -->|PR| n3;
  n3 -->|ok| n4;
  n1 --> n5;
  n5 -->|feedback| n1;
```

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

https://github.com/ObrienlabsDev/biometric-android-app/issues/8
```mermaid
graph TD
    subgraph iPhone Client
        A[Sensor Manager  Core Motion] --> B[Data Batching - ProtoBuf] ;
        B --> C[MQTT Client];
        B --> D[HTTP/3 Client];
    end

    subgraph Backend Infrastructure
        E[MQTT Broker  EMQX, VerneMQ] --> G[Message Bus];
        F[HTTP/3 Gateway  ] --> G;
        G --> H[Stream Processors];
        H --> I[Time-Series Database];
        H --> J[API & Dashboard];
    end

    C -- MQTT (High-frequency data) --> E;
    D -- HTTP/3 (Commands, metadata) --> F;

    style A fill:#cde4ff
    style I fill:#d5e8d4
```
Quotes
- "The mystery is in the questions" - Matt Galloway 20250129
