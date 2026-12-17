# Escalaê

**SportsTech · Projeto estratégico / Flagship project**

*Quem entende do jogo, escala aqui!*

**Foundation v0.3.0 — homologação restrita e integração de desenvolvimento concluídas · Engenharia de Dados v0.4 iniciada**

[← OSCodeBR](../../README.md) · [Português](#português) · [English](#english)

Atualização / Updated: 17/12/2026

## Português

### Contexto e proposta

O Escalaê é uma plataforma independente e experimental de fantasy football, concebida para combinar regras determinísticas, qualidade de dados esportivos e experiência de escalação. O projeto também funciona como laboratório de engenharia de software e IA aplicada, com desenvolvimento privado e prioridade a ferramentas gratuitas e de código aberto.

### Evolução do produto

| Marco | Estado |
| --- | --- |
| Planejamento, requisitos e governança | Estruturados, com roadmap, decisões arquiteturais e documentação de continuidade. |
| Identidade visual e Design System | Homologados no escopo estático; 25 ativos de marca e cinco faces tipográficas locais incorporados. |
| Foundation v0.3.0 | Núcleo sintético e Design System estático homologados e integrados à branch de desenvolvimento. |
| Engenharia de Dados v0.4 | Etapa aberta; diagnóstico e planejamento registrados, inicialmente com dados sintéticos. |
| Produto completo e lançamento | Pendentes; sem release público. |

### Engenharia implementada

- Recuperação auditada do protótipo original, preservação de evidências e regressões.
- Núcleo Python modular, com separação entre domínio, aplicação, infraestrutura e interfaces.
- Contratos tipados, validação em execução, aritmética decimal determinística e processamento em lote.
- Exportações reproduzíveis, verificações de integridade, tratamento de falhas e observabilidade estruturada.
- Ambiente de desenvolvimento reproduzível, dependências versionadas, integração contínua e controles de qualidade.
- Design System estático com ativos de marca, tokens e recursos tipográficos locais; renderização real ainda não homologada.

Fluxo conceitual futuro: fontes esportivas autorizadas → contratos e normalização → serviços de domínio → interface e relatórios. A integração real de dados e a interface completa não são entregas da Foundation.

### Evidências de qualidade

Resultados registrados na documentação privada da homologação de 17/12/2026:

| Indicador | Resultado |
| --- | ---: |
| Testes distintos do núcleo | 114/114 |
| Matriz cumulativa Linux/Windows × Python 3.13/3.14 | 4/4 |
| Cobertura de linhas | 95,60% |
| Cobertura de branches | 93,82% |
| Cobertura combinada | 95,16% |
| Mutações selecionadas detectadas | 6/6 |
| Testes estáticos da prévia | 5/5 |
| Testes de propriedades especializados | 3/3 |
| Ruff, verificações Ruff S e Mypy | Sem achados na execução homologada |

A matriz foi concluída cumulativamente após uma falha Windows não reproduzida; permanece risco residual de intermitência. Os testes de núcleo antes e depois da integração passaram (114/114 em cada execução). Os números se referem ao núcleo sintético e às verificações estáticas, não ao produto completo ou a uma auditoria independente.

### Produto e regras de negócio

O escopo aprovado prevê 12 formações táticas predefinidas, uma política de reservas mais justa e banco persistente. São decisões de produto, não funcionalidades integralmente implementadas ou homologadas. A pontuação oficial deverá permanecer determinística e auditável; IA poderá apoiar análises e recomendações futuras, sem decidir a pontuação oficial.

### Segurança e governança

Segurança desde a concepção, privilégio mínimo, revisão de dependências e licenças, rastreabilidade de decisões, testes com dados sintéticos e política de custo adicional zero. A execução do navegador e a coleta real permanecem bloqueadas até autorização e validações aplicáveis. Segurança integral da cadeia nativa, renderização visual e ativação tipográfica ainda estão pendentes.

### Próximo marco

Engenharia de Dados v0.4: governança, contratos, proveniência, normalização e fixtures sintéticas. Posteriormente, avaliar fontes reais autorizadas, persistência, APIs, experiência de usuário e análises preditivas conforme o roadmap e os critérios de aceite.

---

## English

### Context and purpose

Escalaê is an independent, experimental fantasy football platform designed around deterministic rules, sports data quality and lineup usability. It also serves as a software and applied AI engineering lab, developed privately with a preference for free and open-source tools.

### Product evolution

| Milestone | Status |
| --- | --- |
| Planning, requirements and governance | Structured roadmap, architectural decisions and continuity documentation. |
| Visual identity and design system | Approved within the static scope; 25 brand assets and five local font faces incorporated. |
| Foundation v0.3.0 | Synthetic core and static design system approved and integrated into the development branch. |
| Data Engineering v0.4 | Phase opened; assessment and planning documented, initially using synthetic data. |
| Complete product and launch | Pending; no public release. |

### Implemented engineering

- Audited recovery of the original prototype, preserving evidence and regression baselines.
- Modular Python core separating domain, application, infrastructure and interfaces.
- Typed contracts, runtime validation, deterministic decimal arithmetic and batch processing.
- Reproducible exports, integrity checks, failure handling and structured observability.
- Reproducible development environment, versioned dependencies, continuous integration and quality controls.
- Static design system with brand assets, tokens and local typography resources; actual rendering remains unapproved.

Future conceptual flow: authorized sports sources → contracts and normalization → domain services → interface and reporting. Real data integration and the complete interface are outside the delivered Foundation scope.

### Quality evidence

Results recorded in the private acceptance documentation dated December 17, 2026:

| Metric | Result |
| --- | ---: |
| Distinct core tests | 114/114 |
| Cumulative Linux/Windows × Python 3.13/3.14 matrix | 4/4 |
| Line coverage | 95.60% |
| Branch coverage | 93.82% |
| Combined coverage | 95.16% |
| Selected mutations detected | 6/6 |
| Static preview tests | 5/5 |
| Specialized property tests | 3/3 |
| Ruff, Ruff S checks and Mypy | No findings in the accepted run |

The matrix was completed cumulatively after a Windows failure that could not be reproduced; residual intermittency risk remains. Pre- and post-integration core tests passed (114/114 each). These figures apply to the synthetic core and static checks, not the complete product or an independent audit.

### Product and business rules

The approved scope includes 12 predefined tactical formations, a fairer substitute policy and a persistent bench. These are product decisions, not fully implemented or accepted features. Official scoring is intended to remain deterministic and auditable; AI may support future analytics and recommendations but will not decide official scores.

### Security and governance

Security by design, least privilege, dependency and license review, decision traceability, synthetic test data and a zero-additional-cost policy. Browser execution and real data collection remain blocked pending authorization and applicable validation. Full native supply-chain security, visual rendering and typography activation remain pending.

### Next milestone

Data Engineering v0.4: governance, contracts, provenance, normalization and synthetic fixtures. Later milestones may evaluate authorized real data sources, persistence, APIs, user experience and predictive analytics, subject to the roadmap and acceptance criteria.

---

Public summary of private development records; no source code, internal evidence files or proprietary implementation details are disclosed.

**OSCodeBR — Engineering intelligent solutions for real-world challenges.**
