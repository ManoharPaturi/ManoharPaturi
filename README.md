# Manohar Paturi

**AI Engineering Undergraduate | Open Source Contributor**

I'm an AI engineering undergraduate at Amrita Vishwa Vidyapeetham. Most of my open source time goes into other people's codebases, finding and fixing real bugs in the security, agent and systems libraries my own projects depend on. The biggest share of that is Microsoft's PyRIT, the generative AI red teaming toolkit. My own work is machine learning that runs on hardware people already own.

## Open Source Contributions

Merged pull requests over the last 12 months, grouped by upstream organization. A scheduled workflow recomputes this table from the GitHub API, so it stays current without manual edits.

<!-- OSS_CONTRIBUTIONS_START -->
| Organization | Merged PRs |
| --- | --: |
| [Microsoft](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Amicrosoft+user%3AAzure&type=pullrequests) | 100 |
| [Meta](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Ameta&type=pullrequests) | 18 |
| [NVIDIA NeMo](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3ANVIDIA-NeMo&type=pullrequests) | 16 |
| [c-ares](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Ac-ares&type=pullrequests) | 10 |
| [json-c](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Ajson-c&type=pullrequests) | 10 |
| [nDPI](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Antop&type=pullrequests) | 6 |
| [liburing](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Aaxboe&type=pullrequests) | 5 |
| [tpm2-software](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Atpm2-software&type=pullrequests) | 3 |
| [glaze](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Astephenberry&type=pullrequests) | 2 |
| [Google](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Agoogle&type=pullrequests) | 2 |
| [PCRE2](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3APCRE2Project&type=pullrequests) | 2 |
| [Ada](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Aada-url&type=pullrequests) | 1 |
| [fastfloat](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Afastfloat&type=pullrequests) | 1 |
| [Google DeepMind](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Agoogle-deepmind&type=pullrequests) | 1 |
| [LangChain](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Alangchain-ai&type=pullrequests) | 1 |
| [libjxl](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Alibjxl&type=pullrequests) | 1 |
| [libzip](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Anih-at&type=pullrequests) | 1 |
| [Mistral AI](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AManoharPaturi+user%3Amistralai&type=pullrequests) | 1 |
| **Total** | **181** |
<!-- OSS_CONTRIBUTIONS_END -->

## Research

First author on an accepted IEEE IDCIoT 2027 paper on acoustic anomaly detection for industrial wood planers. The detector listens to a planer and flags when the cut sounds wrong, entirely on a Raspberry Pi with no cloud dependency: 90.48% anomaly recall on the development set, under half a second per decision.

From April to July 2026 I was a research intern at the Biosignal Processing and Rehabilitation Robotics Lab, School of Artificial Intelligence, Amrita (advisor Dr. Akhil V M). I built the stereo capture pipeline for the lab's MoCap Studio project there: two laptops at 25 to 30 FPS, 3D joints placed to within one to two centimetres. That work is the mocap project below.

## Selected Projects

| Project | Description | Technologies |
| --- | --- | --- |
| [Portfolio Website](https://manoharpaturi.github.io/portfolio/) | Interactive 3D deep space portfolio where each project is a solar system. Described it in one prompt to Google AI Studio, shipped the result to GitHub Pages. | React, TypeScript, three.js |
| [AI Made Easy](https://github.com/We-build-AI-Stuff/AI_Made_Easy) | Visual ML development environment for designing, training, evaluating and exporting machine learning models. | Python, TypeScript, Docker |
| [mano-OS](https://github.com/We-build-AI-Stuff/mano-os) | Prompt first Linux operating environment with a trusted broker and an isolated agent desktop for agent workflows. | Python, C, Shell |
| [projX](https://github.com/ManoharPaturi/projX) | Offline Android app that grades OMR answer sheets from a phone photo, sending doubtful sheets to a human check instead of guessing. | Flutter, Dart, OpenCV |
| [Markerless Motion Capture](https://github.com/ManoharPaturi/mocap) | Stereo camera motion capture that combines MediaPipe pose estimation, DLT triangulation and a joint kinematics engine, with a live 3D dashboard. | Python, OpenCV, MediaPipe |
| DSC-GAN | GAN based sketch to photo translation with identity aware training and reproducible Kaggle evaluation. | Python, PyTorch |
| [Probabilistic Sketch-to-Face](https://github.com/ManoharPaturi/probabilistic-sketch-to-face) | Bayesian latent variable U-Net that turns a face sketch into a colour face and reports pixel wise uncertainty. | Python, PyTorch |
| [ACE-PruningRAG](https://github.com/ManoharPaturi/ace-pruningrag) | Research engineering for adaptive cross source evidence selection in multi source retrieval augmented generation. | Python |
| [CallPilot AI](https://github.com/ManoharPaturi/techie-cooks-callpilot-ai) | Privacy first AI call copilot that runs entirely on a Mac, transcribing both sides of a call and flagging scam requests as they are spoken. | Python, whisper.cpp, Ollama |
| [Sri Vartali Sarees](https://github.com/manohar-test123/sri-vartali-commerce) (freelance) | Commerce platform for a saree business: storefront, seller dashboard, order management, WhatsApp ordering and fulfilment. | TypeScript, PostgreSQL |

## Technical Interests

Reinforcement learning, AI agents, systems programming, computer vision, and signal processing.

## Connect

* [LinkedIn](https://www.linkedin.com/in/manohar-paturi-30a326420)
* [manoharpaturi777@gmail.com](mailto:manoharpaturi777@gmail.com)
* [GitHub repositories](https://github.com/ManoharPaturi?tab=repositories)
