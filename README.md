<p align="center">
  <img src="./assets/banner-calmpulse.svg" alt="CalmPulse — Biofeedback acessível para saúde mental" width="100%" />
</p>

<h1 align="center">🫀 CalmPulse</h1>
<h3 align="center">Do código à calma: tecnologia acessível a serviço da saúde mental.</h3>

<p align="center">
  <strong>Biofeedback • Saúde mental • Tecnologia assistiva • Open Source</strong><br/>
  Um projeto de Ciência da Computação da <strong>FMU</strong>, alinhado ao <strong>ODS 3 — Saúde e Bem-Estar</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-PROVA%20DE%20CONCEITO-9B87F5?style=flat-square" alt="Prova de conceito" />
  <img src="https://img.shields.io/badge/LICEN%C3%87A-MIT-24C5A8?style=flat-square" alt="Licença MIT" />
  <img src="https://img.shields.io/badge/ODS-3%20SA%C3%9ADE%20E%20BEM--ESTAR-30A5D4?style=flat-square" alt="ODS 3" />
  <img src="https://img.shields.io/badge/INSTITUI%C3%87%C3%83O-FMU-6554BC?style=flat-square" alt="FMU" />
  <img src="https://img.shields.io/badge/OPEN%20SOURCE-YES-4CBF91?style=flat-square" alt="Open Source" />
</p>

<p align="center">
  <a href="https://drive.google.com/drive/folders/1Ok_CQGVjlKby34Vn4uPSOXMIH6-7QfLd?usp=sharing"><img src="https://img.shields.io/badge/%E2%96%B6%20ASSISTIR%20%C3%80%20APRESENTA%C3%87%C3%83O-735BCE?style=for-the-badge&logo=googledrive&logoColor=white" alt="Assistir à apresentação do CalmPulse" /></a>
  <a href="./appCalmPulse/calmpulsebio.html"><img src="https://img.shields.io/badge/EXPLORAR%20O%20APP-243858?style=for-the-badge&logo=html5&logoColor=white" alt="Explorar o código da interface" /></a>
  <a href="./docs/guiatecnico.md"><img src="https://img.shields.io/badge/GUIA%20T%C3%89CNICO-146A91?style=for-the-badge&logo=arduino&logoColor=white" alt="Ver documentação técnica" /></a>
</p>

<p align="center">
  <a href="#visao-geral">Visão geral</a> •
  <a href="#demonstracao">Demonstração</a> •
  <a href="#funcionamento">Como funciona</a> •
  <a href="#tecnologias">Tecnologias</a> •
  <a href="#ciencia">Ciência</a> •
  <a href="#futuro">Roadmap</a> •
  <a href="#impacto">Impacto</a> •
  <a href="#equipe">Equipe</a>
</p>

---

<a id="visao-geral"></a>
## ✨ Visão geral

O **CalmPulse** é uma iniciativa de **biofeedback acessível e psicoeducação** que explora o uso de sinais fisiológicos para apoiar a percepção corporal, a prática de respiração guiada e o registro emocional.

A prova de conceito combina **Arduino Uno R4 WiFi + sensor MAX30100**, uma interface web para visualização de **frequência cardíaca (BPM)** e **saturação periférica de oxigênio estimada (SpO₂)**, um exercício de respiração **4–7–8** e um formulário de autoavaliação.

<table>
  <tr>
    <td align="center" width="33%"><strong>🫀 Monitoramento</strong><br/><sub>BPM e SpO₂ estimada</sub></td>
    <td align="center" width="33%"><strong>🌬️ Respiração guiada</strong><br/><sub>Ciclo visual 4–7–8</sub></td>
    <td align="center" width="33%"><strong>💜 Registro emocional</strong><br/><sub>Psicoeducação e autopercepção</sub></td>
  </tr>
</table>

> [!IMPORTANT]
> **Protótipo acadêmico, não dispositivo médico.** O CalmPulse não diagnostica ansiedade, não prevê crises e não substitui avaliação médica, psicoterapia ou atendimento de emergência. A interface também inclui **modo de simulação** para demonstrações; valores simulados não são medições de pacientes.

**Nossa missão:** investigar como unir eletrônica de baixo custo, desenvolvimento de software e uma experiência acolhedora para aproximar a tecnologia de biofeedback das pessoas.

<a id="demonstracao"></a>
## 🎬 Demonstração do projeto

<p align="center">
  <a href="https://drive.google.com/drive/folders/1Ok_CQGVjlKby34Vn4uPSOXMIH6-7QfLd?usp=sharing"><strong>▶ ASSISTA AO VÍDEO DE APRESENTAÇÃO — CALMPULSE</strong></a>
</p>

O vídeo apresenta a pesquisa científica, a montagem do hardware, as conexões do Arduino em modelagem 3D, a programação e as telas de demonstração do sistema.

<p align="center">
  <img src="./assets/img-calmpulse-test.jpg" alt="Registro visual do protótipo CalmPulse" width="47%" />
  <img src="./assets/monitor%20serial%20bpm%20sp02.jpg" alt="Registro do monitor serial com indicadores fisiológicos" width="47%" />
</p>

<details>
<summary><strong>📁 Explore as demonstrações e os materiais do repositório</strong></summary>

- [Interface CalmPulse — HTML/CSS/JavaScript](./appCalmPulse/calmpulsebio.html)
- [Simulador web do projeto](./simuladorweb/calmpulseDev.html)
- [Firmware Arduino](./firmware)
- [Galeria de imagens, circuito e vídeo curto](./assets)
- [Manual do usuário](./docs/manualdousuario.md)
- [Guia técnico do MAX30100](./docs/guiatecnico.md)

</details>

## 🌍 O problema que queremos enfrentar

A saúde mental é um desafio global. Dados e estimativas da **Organização Mundial da Saúde (OMS)** ajudam a dimensionar a urgência:

| Indicador | Referência | Contexto |
| :--- | :--- | :--- |
| **+25%** | [OMS, 2022](https://www.who.int/news/item/02-03-2022-covid-19-pandemic-triggers-25-increase-in-prevalence-of-anxiety-and-depression-worldwide) | Aumento estimado da prevalência global de ansiedade e depressão **no primeiro ano da pandemia**. |
| **~1 em 7 pessoas** | [OMS — transtornos mentais](https://www.who.int/news-room/fact-sheets/detail/mental-disorders) | Pessoas vivendo com algum transtorno mental no mundo, **dados de 2023**. |
| **18,7 milhões no Brasil** | [OMS — estimativa histórica](https://iris.who.int/bitstream/handle/10665/254610/WHO-MSD-MER-2017.2-eng.pdf) | Estimativa de pessoas com transtornos de ansiedade **em 2015**; não representa uma contagem atual. |

Tecnologias de autocuidado podem complementar iniciativas de educação e apoio, mas **não substituem profissionais de saúde nem tratamentos baseados em evidências**.

<a id="funcionamento"></a>
## ⚙️ Como o CalmPulse funciona

O conceito parte de três camadas: **aquisição fisiológica**, **processamento embarcado** e **experiência de biofeedback e registro emocional**.

```mermaid
flowchart LR
  A["🧍 Pessoa<br/>sinais fisiológicos"] --> B["🔬 MAX30100<br/>sensor óptico"]
  B --> C["⚙️ Arduino Uno R4 WiFi<br/>aquisição de dados"]
  C --> D["💻 Interface web<br/>BPM + SpO₂"]
  D --> E["🌬️ Respiração 4–7–8"]
  E --> F["💜 Registro emocional"]
  D -.-> G["📈 Histórico e análise<br/>evolução futura"]
  C -.-> H["🔔 LEDs, vibração e OLED<br/>integração futura"]
  classDef source fill:#192A4B,color:#ffffff,stroke:#4DBDD4,stroke-width:2px
  classDef logic fill:#453B89,color:#ffffff,stroke:#A38FFF,stroke-width:2px
  classDef care fill:#185A60,color:#ffffff,stroke:#5DE7CB,stroke-width:2px
  class A,B source
  class C,D logic
  class E,F,G,H care
```

### 🧩 Componentes e funcionalidades

| Recurso | Tecnologia | Estágio |
| :--- | :--- | :--- |
| Aquisição de sinais | Arduino Uno R4 WiFi + MAX30100 | ✅ Protótipo |
| Visualização de BPM/SpO₂ | Interface web | ✅ Demonstração, incluindo simulação |
| Respiração guiada 4–7–8 | Animação de interface | ✅ Implementada na interface |
| Registro de percepções emocionais | Formulário web | ✅ Protótipo |
| Feedback físico multissensorial | LEDs, vibração e OLED | 🔜 Planejado |
| Indicadores adicionais | GSR e estudos de VFC | 🔬 Pesquisa futura |
| Conectividade com nuvem | Wi-Fi integrado do Arduino Uno R4 WiFi + Arduino Cloud | 🔜 Integração planejada |
| Conexão mobile | Bluetooth Low Energy (BLE) do Arduino Uno R4 WiFi | 🔜 Aplicativo planejado |
| Reconhecimento de padrões | TinyML | 💡 Hipótese de P&D |

> **Sobre a técnica 4–7–8:** a interface propõe inspirar durante 4 segundos, manter a respiração por 7 e expirar por 8. Não é uma intervenção adequada para todas as pessoas ou condições clínicas; caso haja desconforto, interrompa o exercício.

### 🔌 Hardware e cuidados técnicos

A montagem atual utiliza **Arduino Uno R4 WiFi**, MAX30100, protoboard, cabos e **conversão de nível lógico apropriada para o módulo**. Antes de reproduzir o circuito, consulte os requisitos elétricos do sensor e do módulo utilizado.

### ☁️ Conectividade e potencial IoT

O **Arduino Uno R4 WiFi** já conta com conectividade **Wi-Fi e Bluetooth Low Energy (BLE)** integrada por meio de um módulo **ESP32-S3** embarcado. Por isso, não precisamos acrescentar obrigatoriamente uma placa ESP32 externa para explorar essas conexões. O hardware é compatível com a **Arduino Cloud**, permitindo planejar o envio de indicadores para dashboards remotos e, futuramente, um aplicativo.

> **Estágio atual:** a presença de Wi-Fi e BLE na placa é uma capacidade do hardware; o envio de dados do CalmPulse para a nuvem e o aplicativo móvel permanecem **etapas de implementação e teste**, não integrações já demonstradas.

📘 [Documentação oficial do Arduino Uno R4 WiFi](https://docs.arduino.cc/hardware/uno-r4-wifi/) · [Guia Arduino Cloud](https://docs.arduino.cc/tutorials/uno-r4-wifi/cloud-setup/)

📖 [Consulte o guia de pinagem, comunicação I²C e troubleshooting](./docs/guiatecnico.md).

<a id="tecnologias"></a>
## 🛠️ Tecnologias & skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=arduino,cpp,html,css,js,git,github&theme=dark" alt="Arduino, C++, HTML, CSS, JavaScript, Git e GitHub" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arduino%20Uno%20R4%20WiFi-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino Uno R4 WiFi" />
  <img src="https://img.shields.io/badge/MAX30100-Sensor%20%C3%93ptico-3B82F6?style=for-the-badge" alt="MAX30100" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

**Competências exploradas:** sistemas embarcados, comunicação I²C, sensores ópticos, prototipagem eletrônica, desenvolvimento web, UX, depuração e pesquisa aplicada.

<details>
<summary><strong>📂 Estrutura do repositório</strong></summary>

```text
Calmpulse-Biofeedback/
├── README.md                  # Visão geral e roadmap
├── LICENSE                    # Licença MIT
├── assets/                    # Banner, imagens e mídia
├── appCalmPulse/              # Interface web CalmPulse
├── simuladorweb/              # Simulador e demonstração
├── firmware/                  # Código e materiais Arduino
└── docs/                      # Manual e documentação técnica
```

**Atalhos:** [Aplicação](./appCalmPulse) · [Simulador](./simuladorweb) · [Firmware](./firmware) · [Documentação](./docs)

</details>

<a id="ciencia"></a>
## 🔬 Fundamentação científica e responsabilidade

O conceito do projeto foi inspirado por pesquisas sobre a interação entre **respiração, frequência cardíaca, sistema nervoso autônomo e biofeedback**. Entre as referências estudadas estão:

1. **Lehrer et al. (2020)** — *Heart Rate Variability Biofeedback: How and Why Does It Work?* [Frontiers in Psychology](https://doi.org/10.3389/fpsyg.2020.01845).
2. **Zaccaro et al. (2018)** — *How Breath-Control Can Change Your Life: A Systematic Review on Psycho-Physiological Correlates of Slow Breathing.* [Frontiers in Human Neuroscience](https://doi.org/10.3389/fnhum.2018.00353).
3. **Goessl et al. (2017)** — *The effect of heart rate variability biofeedback training on stress and anxiety: a meta-analysis.* [Psychological Medicine](https://doi.org/10.1017/S0033291717001003).
4. **Conrad et al. (2007)** — *Cardiac and respiratory patterns during panic attacks.* [Biological Psychology](https://doi.org/10.1016/j.biopsycho.2006.09.005).

A equipe relata contribuições de **profissionais de Psicologia** na discussão da proposta de psicoeducação e acolhimento. **Orientação conceitual não equivale à validação clínica formal**, que permanece uma etapa necessária para aplicações assistenciais.

**Limites importantes:**

- BPM ou SpO₂, isoladamente, **não identificam nem comprovam** uma crise de ansiedade.
- Uma SpO₂ aparentemente normal **não descarta emergências**, causas clínicas de falta de ar ou outras condições.
- A literatura sobre biofeedback de variabilidade da frequência cardíaca (**VFC/HRV**) **não demonstra, por si só, a eficácia deste protótipo**; a validação do CalmPulse ainda precisa ser conduzida.
- Os exercícios de respiração são recursos de autocuidado e não tratamentos garantidos para crises de pânico.

<details>
<summary><strong>🧪 Etapas necessárias para uma futura validação</strong></summary>

1. Validar leituras e precisão frente a instrumentos de referência adequados.
2. Definir procedimentos de segurança, usabilidade e consentimento informado.
3. Avaliar aceitabilidade do sistema com usuários e profissionais de saúde.
4. Desenvolver protocolo de pesquisa, obter aprovações éticas cabíveis e analisar resultados.
5. Avaliar requisitos regulatórios aplicáveis antes de qualquer alegação de uso clínico.

</details>

<a id="futuro"></a>
## 🚀 Visão de futuro & roadmap tecnológico

O CalmPulse pretende evoluir de uma prova de conceito acadêmica para um ecossistema de tecnologia de bem-estar, mantendo **acessibilidade, transparência, privacidade e validação** como prioridades.

| Etapa | Evolução planejada | Resultado esperado |
| :--- | :--- | :--- |
| **01 — Prova de conceito** | Arduino Uno R4 WiFi + MAX30100 + interfaces web | Demonstração funcional dos componentes atuais |
| **02 — Sensoriamento** | Explorar GSR e indicadores de VFC | Investigar sinais complementares, com validação |
| **03 — Experiência física** | LEDs, vibração e display OLED | Feedback multissensorial acessível |
| **04 — Conectividade e mobilidade** | Wi-Fi/BLE nativos do Arduino Uno R4 WiFi + Arduino Cloud | Envio de dados a um painel remoto e futuro aplicativo Android/iOS |
| **05 — Inteligência embarcada** | Pesquisa com TinyML | Estudar padrões individuais, sem presumir capacidade de prever crises |
| **06 — Acompanhamento profissional** | Painel web seguro, com consentimento | Apoio ao acompanhamento e à pesquisa, após validação |

**As etapas futuras são metas de desenvolvimento, não funcionalidades atualmente disponíveis nem resultados clínicos garantidos.**

<details>
<summary><strong>💡 Por que aproveitar o Arduino Uno R4 WiFi e pesquisar TinyML?</strong></summary>

O **Arduino Uno R4 WiFi** já incorpora um módulo ESP32-S3 para **Wi-Fi/BLE**, sem exigir troca da placa apenas para conectar o protótipo à nuvem. Em uma etapa futura, poderemos testar a integração com a **Arduino Cloud**, seguida de pesquisas sobre modelos leves de aprendizado de máquina (**TinyML**) para identificar mudanças em padrões fisiológicos. Isso dependerá de capacidade computacional, dados adequados, avaliação de vieses e validação externa. **Não existe atualmente comprovação de que o CalmPulse prevê crises de ansiedade.**

</details>

<a id="impacto"></a>
## 🌱 Impacto social, acessibilidade e sustentabilidade

### Democratizar o acesso é o ponto de partida

A equipe trabalha com a **meta preliminar de desenvolver uma configuração de hardware por menos de R$ 110** em componentes. Esse valor é um **objetivo de custo**, não preço final comprovado ou orçamento completo de produção. O cálculo definitivo deverá considerar lista de materiais, frete, alimentação, montagem, manutenção e eventuais requisitos de segurança.

O projeto se conecta ao **[ODS 3 — Saúde e Bem-Estar](https://brasil.un.org/pt-br/sdgs/3)** ao explorar formas acessíveis de educação, apoio ao autocuidado e desenvolvimento de tecnologias com propósito social.

### Modelo de negócio em estudo

| Frente | Proposta de valor | Situação |
| :--- | :--- | :--- |
| **Hardware acessível** | Equipamento de entrada com custo reduzido | Hipótese a validar |
| **SaaS B2B** | Assinatura futura de dashboard para psicólogos e clínicas | Modelo proposto |
| **Ecossistema aberto / API** | Documentação e integrações para pesquisadores e desenvolvedores | Visão de longo prazo |

O potencial de retorno é **social, acadêmico e tecnológico**. Receitas, redução de absenteísmo, economia em saúde e eficácia clínica **ainda não foram medidas** neste projeto.

### 🔐 Privacidade desde a concepção

Qualquer evolução para prontuários, históricos ou compartilhamento com profissionais deverá prever **consentimento adequado, controle de acesso, proteção de dados, transparência, segurança e conformidade com a [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)**, pois informações de saúde podem constituir dados pessoais sensíveis.

<a id="equipe"></a>
## 👥 Equipe de desenvolvimento

Projeto acadêmico desenvolvido na **FMU — Ciência da Computação**.

| Integrante | Registro Acadêmico (RA) |
| :--- | :---: |
| **Ana Paula Lopes Travassos** | `2026108913` |
| **Rhuan Ryuji Yui Isozaki** | `2026105656` |
| **Marcelo Martins Araujo Junior** | `2026108269` |
| **Luiz Gustavo da Silveira** | `2026103979` |
| **Samuel Nunes Moreira** | `2026106182` |

## 🤝 Colabore e acompanhe

O projeto é aberto à troca de ideias e ao aprendizado colaborativo. Contribuições técnicas podem envolver melhorias de código, circuitos, UX, documentação, testes de bancada e revisão de literatura.

- 📖 [Leia o manual do usuário](./docs/manualdousuario.md).
- 🔧 [Consulte o guia técnico do sensor](./docs/guiatecnico.md).
- 💬 [Envie sugestões ou reporte problemas pelas Issues](https://github.com/anapaulalttrav/Calmpulse-Biofeedback/issues).
- 🧭 [Acompanhe o repositório e suas atualizações](https://github.com/anapaulalttrav/Calmpulse-Biofeedback).

<details>
<summary><strong>❓ Perguntas frequentes</strong></summary>

**O CalmPulse diagnostica ansiedade ou depressão?**  
Não. Ele é um protótipo experimental de monitoramento e autocuidado, sem validação para diagnóstico.

**O sistema já funciona com celular por Bluetooth?**  
Ainda não como solução integrada da fase atual. O **Arduino Uno R4 WiFi já possui Wi-Fi e Bluetooth LE**, mas a sincronização com a Arduino Cloud e o aplicativo móvel fazem parte do roadmap.

**Os números da interface são sempre leituras reais?**  
Não. Há modo de simulação. Resultados exibidos nesse modo não devem ser interpretados como medições fisiológicas.

**A técnica de respiração substitui tratamento?**  
Não. Ela é apresentada como recurso complementar de autocuidado; em caso de sintomas preocupantes, procure assistência profissional.

**O hardware custa comprovadamente menos de R$ 110?**  
Ainda não há uma lista de materiais e de custos finais publicada que comprove esse valor. Ele é uma meta preliminar da equipe.

</details>

## 📜 Licença

Distribuído sob a **licença MIT**. Consulte o arquivo [LICENSE](./LICENSE). O uso do código e a reutilização acadêmica não implicam certificação médica ou autorização para uso clínico.

---

<p align="center">
  <strong>CalmPulse 💜</strong><br/>
  <em>Do código à calma: tecnologia acessível a serviço da saúde mental.</em><br/><br/>
  <sub>Feito por estudantes da FMU • ODS 3 — Saúde e Bem-Estar</sub>
</p>