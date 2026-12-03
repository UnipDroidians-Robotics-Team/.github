<h1 align="center">UnipDroidians</h1>

<p align="center">
  <strong>Robotics Team of Universidade Paulista — UNIP</strong><br>
  São José dos Campos, Brazil · Founded in 2025
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Founded-2025-1F6FEB?style=flat-square" alt="Founded in 2025">
  <img src="https://img.shields.io/badge/RoboCup-Home-1F6FEB?style=flat-square" alt="RoboCup@Home">
  <a href="https://robocupathome.github.io/robocup-home-redesign/results?id=bo2026">
    <img src="https://img.shields.io/badge/Brazil%202026-2nd%20place-C0C0C0?style=flat-square" alt="RoboCup@Home Brazil 2026 — 2nd place">
  </a>
</p>

<p align="center">
  <strong>🥈 Vice-campeã nacional em 2026 · National runner-up</strong><br>
  ROSIE · RoboCup@Home · João Pessoa, Brazil
</p>

<p align="center">
  <a href="#competition-history">Competition history &amp; TDPs</a> ·
  <a href="#our-robots">Our robots</a> ·
  <a href="#public-archive">Public archive</a> ·
  <a href="#contact">Contact</a> ·
  <a href="#portugues">Português</a>
</p>

---

## 🤖 About the team

UnipDroidians brings together UNIP students and faculty to develop service robots for **RoboCup@Home**. Our work combines mechanical design, electronics, embedded control and ROS 2 software for navigation, perception, manipulation and human–robot interaction.

The team was founded in **2025**. Our competition history began with **UD-H1** that year and continued with **ROSIE** in 2026. These two robots represent our participation in the RoboCup@Home category of the Brazilian Robotics Competition (CBR / RoboCup Brazil Open).

We receive institutional support from Universidade Paulista and Rector Sandra Miessa.

<a id="competition-history"></a>

## 🏆 Competition history and TDPs

| Year | Robot | Competition and location | Result | Team Description Paper |
| --- | --- | --- | --- | --- |
| **2025** | **UD-H1** | [RoboCup Brazil Open / CBR — RoboCup@Home](https://www.robocup.org/events/65), Vitória, Espírito Santo, Brazil | **Did not pass the safety inspection.** | [📄 UD-H1 TDP — 2025](https://drive.google.com/file/d/11ww-wr2phNZS1RJlTfM-87s0MKFhapgI/view?usp=sharing) |
| **2026** | **ROSIE** | [CBR Petrobras / Robótica 2026 — RoboCup@Home](https://cbr.robocup.org.br/), João Pessoa, Paraíba, Brazil | **🥈 2nd place — National runner-up.** | [📄 ROSIE TDP — 2026](https://drive.google.com/file/d/1hCOjBfVXrjtruYtipyfLZrwpiAQb95o5/view?usp=sharing) |

The 2025 event took place on **October 13–19** at the Cidade da Inovação in Vitória. The 2026 event took place on **November 23–29** at the Centro de Convenções de João Pessoa. Event names, dates and venues are linked to the organizers above. See the [2026 competition results](https://robocupathome.github.io/robocup-home-redesign/results?id=bo2026).

The TDPs describe each platform at the time the paper was prepared. The 2026 public source archive also records the final hardware information supplied by the team and the software snapshots selected after the competition.

<a id="our-robots"></a>

## 🤖 Our robots

### UD-H1 · First platform · 2025

UD-H1 was the team's first service-robot platform and represented UnipDroidians in RoboCup@Home in Vitória. It provided the initial basis for integrating a mobile robot's structure, electronics, control and software.

UD-H1 did not pass the competition's safety inspection. This outcome is part of our technical history and is recorded alongside its TDP, without assigning it a competition placing.

### ROSIE · Second generation · 2026

ROSIE is the team's second-generation service robot. It represented UnipDroidians in RoboCup@Home in João Pessoa, where the team achieved **2nd place — national runner-up** in 2026.

The platform combines a differential-drive base, LiDAR and RGB-D perception, voice interaction, an animated face and arms based on the [OpenArm project](https://openarm.dev/). Its competition computing setup included an **Intel NUC with an 11th-generation Core i3 and 16 GB RAM** and a **Jetson Pandora with 8 GB memory**.

The [2026 competition README](https://github.com/UnipDroidians-Robotics-Team/RoboCup2026-ROSIE#readme) documents the hardware, system architecture, included modules and known integration boundaries. Implemented interfaces and software tests are documented separately from physical task completion.

## ⚙️ Technical work

| Area | Work represented in our robot platforms |
| --- | --- |
| **Mechanical design** | Mobile-base structure, robot geometry, CAD/mesh integration and arm integration |
| **Electronics and embedded control** | Arduino firmware, CAN motor communication, serial bridges, sensors and actuator control |
| **Navigation** | ROS 2, Nav2, mapping/localization configuration, semantic locations and velocity filtering |
| **Perception** | RGB-D camera integration, object/person detection, tracking, identity and depth processing |
| **Human–robot interaction** | Voice capture, speech recognition, intent handling, speech synthesis and animated-face feedback |
| **Manipulation** | MoveIt configuration, arm controllers and manipulation/basket interfaces |
| **Integration and documentation** | Module contracts, launch configuration, tests, TDPs and versioned competition records |

Our software stack includes **ROS 2 Humble, Python, C/C++, Arduino, Nav2 and MoveIt**. ROSIE's speech pipeline uses **Silero VAD, whisper.cpp, Qwen through llama.cpp and Piper**. Requirements and limitations are documented in the individual modules.

<a id="public-archive"></a>

## 📦 Public competition archive

### [RoboCup2026-ROSIE](https://github.com/UnipDroidians-Robotics-Team/RoboCup2026-ROSIE)

Our first public time capsule brings together the eight ROSIE modules: **Bringup, Description, Firmware, Guide, Interaction, Manipulation, Navigation and Vision**.

The modules are included directly in the repository, so readers do not need access to the private development repositories. The archive records the source commits and file hashes and includes the post-competition README corrections. Its [competition release](https://github.com/UnipDroidians-Robotics-Team/RoboCup2026-ROSIE/releases/tag/robocup2026-final) identifies the published edition.

Active development continues in the private module repositories. Later development does not automatically change the competition capsule. Our [contribution guide](https://github.com/UnipDroidians-Robotics-Team/.github/blob/main/CONTRIBUTING.md) describes the team's branch, commit and Pull Request conventions.

<a id="contact"></a>

## 📬 Contact

<p align="left">
    <a href="mailto:Robotica@unip.br">
        <img src="https://img.shields.io/badge/Institutional%20E--mail-Robotica%40unip.br-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Institutional e-mail">
    </a>
    <a href="mailto:unipdroidians@gmail.com">
        <img src="https://img.shields.io/badge/Team%20E--mail-unipdroidians%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Team e-mail">
    </a>
</p>

<p align="left">
    <a href="https://www.instagram.com/droidians.official/">
        <img src="https://img.shields.io/badge/Instagram-droidians.official-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram">
    </a>
    <a href="https://www.unipdroidians.com">
        <img src="https://img.shields.io/badge/Website-unipdroidians.com-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website">
    </a>
    <a href="https://www.youtube.com/@droidiansunip">
        <img src="https://img.shields.io/badge/YouTube-Droidians%20UNIP-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube">
    </a>
</p>

---

<a id="portugues"></a>

<details>
<summary><strong>🇧🇷 Versão em português</strong></summary>

## 🤖 Sobre a equipe

A **UnipDroidians** é a equipe de robótica da **Universidade Paulista (UNIP)**, em São José dos Campos, **fundada em 2025**. Reunimos estudantes e professores para desenvolver robôs de serviço destinados à **RoboCup@Home**, integrando mecânica, eletrônica, controle embarcado e software ROS 2.

Nossa trajetória em competições começou com o **UD-H1**, em 2025, e continuou com a **ROSIE**, em 2026. Essas são as duas participações da equipe, ambas na categoria RoboCup@Home da Competição Brasileira de Robótica. Contamos com apoio institucional da UNIP e da reitora Sandra Miessa.

## 🏆 Participações, resultados e TDPs

| Ano | Robô | Competição e local | Resultado | Team Description Paper |
| --- | --- | --- | --- | --- |
| **2025** | **UD-H1** | [RoboCup Brazil Open / CBR — RoboCup@Home](https://www.robocup.org/events/65), Vitória, Espírito Santo | **Não passou na inspeção de segurança.** | [📄 TDP do UD-H1 — 2025](https://drive.google.com/file/d/11ww-wr2phNZS1RJlTfM-87s0MKFhapgI/view?usp=sharing) |
| **2026** | **ROSIE** | [CBR Petrobras / Robótica 2026 — RoboCup@Home](https://cbr.robocup.org.br/), João Pessoa, Paraíba | **🥈 2º lugar — vice-campeã nacional.** | [📄 TDP da ROSIE — 2026](https://drive.google.com/file/d/1hCOjBfVXrjtruYtipyfLZrwpiAQb95o5/view?usp=sharing) |

A edição de 2025 ocorreu de **13 a 19 de outubro**, na Cidade da Inovação, em Vitória. A edição de 2026 ocorreu de **23 a 29 de novembro**, no Centro de Convenções de João Pessoa. Os links dos organizadores documentam os eventos. Consulte também os [resultados da competição de 2026](https://robocupathome.github.io/robocup-home-redesign/results?id=bo2026).

Os TDPs apresentam as plataformas no momento de elaboração de cada documento. O acervo público de 2026 também registra o hardware final informado pela equipe e os snapshots de software selecionados após a competição.

## 🤖 Nossos robôs

### UD-H1 — primeira plataforma, 2025

O UD-H1 foi o primeiro robô de serviço da equipe e representou a UnipDroidians na RoboCup@Home em Vitória. Ele constituiu a base inicial de integração entre estrutura, eletrônica, controle e software.

O robô não passou na inspeção de segurança da competição. Mantemos esse resultado no histórico junto ao TDP, sem atribuir uma colocação à participação.

### ROSIE — segunda geração, 2026

A ROSIE representou a equipe na RoboCup@Home em João Pessoa e conquistou o **vice-campeonato nacional em 2026**.

A plataforma integra base diferencial, LiDAR, câmera RGB-D, interação por voz, face animada e braços baseados no [projeto OpenArm](https://openarm.dev/). A configuração computacional da competição utilizou um **Intel NUC com Core i3 de 11ª geração e 16 GB de RAM** e uma **Jetson Pandora de 8 GB**.

O [README da competição](https://github.com/UnipDroidians-Robotics-Team/RoboCup2026-ROSIE#readme) apresenta o hardware, a arquitetura, os módulos e as limitações de integração. Interfaces implementadas e testes de software são documentados separadamente da conclusão física das tarefas.

## ⚙️ Trabalho técnico

| Área | Trabalho presente nas plataformas |
| --- | --- |
| **Mecânica** | Estrutura da base, geometria do robô, integração de CAD/malhas e braços |
| **Eletrônica e controle embarcado** | Firmware Arduino, comunicação CAN, pontes seriais, sensores e atuadores |
| **Navegação** | ROS 2, Nav2, configuração de mapeamento/localização, locais semânticos e filtragem de velocidade |
| **Percepção** | Integração RGB-D, detecção de objetos/pessoas, rastreamento, identidade e profundidade |
| **Interação humano–robô** | Captação e reconhecimento de voz, interpretação de pedidos, síntese de fala e face animada |
| **Manipulação** | Configuração MoveIt, controle dos braços e interfaces de manipulação/cesta |
| **Integração e documentação** | Contratos entre módulos, inicialização, testes, TDPs e registros versionados das competições |

Utilizamos **ROS 2 Humble, Python, C/C++, Arduino, Nav2 e MoveIt**. O fluxo de voz da ROSIE utiliza **Silero VAD, whisper.cpp, Qwen via llama.cpp e Piper**. Os requisitos e as limitações estão documentados nos respectivos módulos.

## 📦 Acervo público da competição

O [RoboCup2026-ROSIE](https://github.com/UnipDroidians-Robotics-Team/RoboCup2026-ROSIE) é nossa primeira cápsula pública, reunindo os oito módulos da ROSIE: **Bringup, Description, Firmware, Guide, Interaction, Manipulation, Navigation e Vision**.

O repositório contém os arquivos dos módulos, os commits de origem, hashes de integridade e as correções dos READMEs feitas após a competição. A [release da competição](https://github.com/UnipDroidians-Robotics-Team/RoboCup2026-ROSIE/releases/tag/robocup2026-final) identifica a edição publicada. Não é necessário acesso aos repositórios privados para consultar esse material.

O desenvolvimento continua nos repositórios privados, sem atualizar automaticamente a cápsula. O [guia de contribuição](https://github.com/UnipDroidians-Robotics-Team/.github/blob/main/CONTRIBUTING.md) apresenta as convenções da equipe. Os canais de contato estão na seção **Contact** acima.

</details>
