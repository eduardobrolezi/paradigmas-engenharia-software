# Paradigmas da Engenharia de Software

Repositório de estudos, síntese de conceitos e projeto prático desenvolvido na pós-graduação em Engenharia de Software (UNIP / CTA), ministrada pelo Prof. Dr. Marcelo Nogueira.

Este espaço reúne o que aprendi sobre a evolução da engenharia de software em ambientes contínuos, distribuídos, baseados em nuvem e inteligência artificial — e apresenta a estrutura de um **projeto prático inspirado no Trabalho de Disciplina (TD)** para demonstrar esses conceitos na prática.

---

## O que eu aprendi na disciplina

### 1. Gerência de Configuração de Software (GCS) e Governança Contínua
* **Ferramenta não substitui processo:** ter Git, *branches* e *pull requests* ajuda na colaboração e no histórico, mas não garante maturidade de governança por si só. Alta automação de *deploys* sem controle e rastreabilidade gera fragilidade e opacidade.
* **Infraestrutura e *Configuration Drift*:** com *Infrastructure as Code* (IaC) e fluxos GitOps, a infraestrutura passa a ser tratada como artefato auditável e versionado. Alterações manuais fora do fluxo (variáveis de ambiente, permissões temporárias, versões desalinhadas ou *pipelines* modificados sem registro) criam *configuration drift*, afastando homologação de produção e gerando falhas difíceis de reproduzir.
* **Observabilidade e rastreabilidade expandida:** monitoração olha para limites conhecidos e sintomas binários; observabilidade investiga comportamentos emergentes correlacionando eventos e impactos após cada *deploy*. A rastreabilidade liga requisitos, código e testes a *containers*, *pipelines*, APIs, eventos operacionais e modelos de IA.
* **GCS na era da IA:** em sistemas baseados em IA, pequenas alterações periféricas podem mudar drasticamente os resultados. Artefatos como modelos, *datasets*, *prompts*, *embeddings* e hiperparâmetros precisam ser versionados e rastreáveis para garantir reprodutibilidade.
* **Pilares e normas (IEEE 828 e ISO/IEC 10007:2017):** identificação de Itens de Configuração (CIs), controle de modificações (revisão e aprovação), *status accounting*, auditorias/revisões e gestão de interfaces/terceiros, apoiados por um plano de GCS (SCMP) e cultura técnica (políticas de *commit*, convenções de *branches* e documentação clara).

### 2. Métricas de Software e Observabilidade na Era da IA
* **Três dimensões de medição:**
  * **Produto:** tamanho (LOC, Pontos de Função), complexidade ciclomática, cobertura de testes, acoplamento/coesão e confiabilidade (defeitos por KLOC, MTTF e MTTR).
  * **Processo:** produtividade, retrabalho, defeitos por fase, *Lead Time*, *Cycle Time* e *Flow Efficiency*.
  * **Projeto:** esforço, custo, prazo e *Earned Value Management* (EVM).
* **Lei de Goodhart, EBM e DORA:** quando uma métrica vira meta punitiva, distorce comportamentos (como inflar estimativas ou esconder falhas). Abordagens como *Evidence-Based Management* (EBM) e métricas DORA (*Deployment Frequency*, *Lead Time for Changes*, *Change Failure Rate* e *MTTR*) ajudam a equilibrar velocidade e estabilidade, sem dispensar a leitura humana sobre valor de negócio, clima do time e dívida técnica.
* **Limite do *dashboard* e IA:** sistemas probabilísticos exigem observabilidade algorítmica (consistência, aderência ao contexto/precisão, rastreabilidade e impacto) diante de *model drift* e alucinações, além de interpretação crítica contínua das pessoas por trás dos números.

### 3. Testes de Software e Cultura Antifrágil
* **Da causa à manifestação:** o ciclo acompanha o percurso do *erro* (engano humano) ao *defeito* (falha introduzida no artefato/código) e à *falha* (comportamento incorreto em execução).
* **Estratégias e TestOps:** combinação de testes unitários, integração, sistema, aceitação e regressão, cobertura de código com foco em qualidade, testes baseados em risco, testes exploratórios e automação em *pipelines* CI/CD, evoluindo para **TestOps** (integração entre desenvolvimento, QA e operações) e apoio de IA preditiva.
* **Cultura antifrágil:** tratar incidentes e variações como oportunidades de aprendizado, experimentação (ciclos PDCA e retrospectivas) e evolução contínua, em vez de punir falhas.

---

## Projeto Prático (Baseado no TD)

Para aplicar os conceitos da disciplina em um cenário concreto, este repositório propõe o projeto **Estudo de Caso: Governança, Qualidade e Observabilidade em um Serviço com Regras Dinâmicas** (inspirado nas diretrizes do TD e no exemplo prático de cálculo/classificação com regras externalizadas).

### Objetivo do Projeto
Demonstrar como estruturar um pequeno serviço (ex.: API ou aplicação de cálculo/classificação com regras de negócio) aplicando **pelo menos 5 dos 8 tópicos da disciplina** (como Gerência de Configuração, Engenharia de Requisitos, Qualidade de Software, Métricas de Software e Testes de Software/TestOps), com foco em **rastreabilidade, separação de configurações e validação automatizada**.

### Estrutura Sugerida do Repositório
```text
paradigmas-engenharia-software/
├── README.md                  # Visão geral, aprendizados e arquitetura do caso
├── docs/
│   ├── caso-de-uso.md         # Contexto do projeto, requisitos (RF/RNF) e fluxo principal
│   ├── matriz-rastreabilidade.md # Vínculo entre Requisitos, CIs e Testes
│   └── plano-gcs.md           # Itens de Configuração (CIs), fluxo de mudança e versionamento
├── config/
│   └── regras.json            # Parâmetros/regras externalizadas (ex.: faixas ou critérios)
├── src/
│   └── servico.py             # Lógica principal desacoplada das regras externas
├── tests/
│   └── test_servico.py        # Testes automatizados (casos normais, bordas e falhas)
└── .github/workflows/
    └── ci.yml                 # Pipeline básico de execução de testes e validações
```

### Como o Projeto Demonstra os Paradigmas na Prática
1. **Rastreabilidade e Itens de Configuração (GCS):** cada requisito ou regra está mapeado para os arquivos correspondentes (`src/`, `config/`, `tests/` e `docs/`), permitindo avaliar o impacto de uma mudança antes de aplicá-la e gerar novas *baselines* com versionamento semântico (`v1.0.0`, `v1.1.0`).
2. **Mudança Controlada sem Quebrar o Núcleo:** alterações em parâmetros ou faixas de classificação ocorrem no arquivo de configuração (`config/regras.json`) e são validadas por testes automatizados, evitando alterações diretas no código principal ou *configuration drift*.
3. **Qualidade, Testes e Métricas:** o *pipeline* executa testes automatizados a cada mudança e serve como base para acompanhar indicadores como *Lead Time*, taxa de falhas em mudanças e cobertura/efetividade dos testes, sempre com análise crítica do contexto.
4. **Análise Crítica (Foco do TD):** além da implementação técnica, a documentação registra trade-offs, riscos operacionais e lições aprendidas — evitando ficar apenas na teoria ou no código isolado.

---

## Próximos passos no repositório
* Implementar a lógica inicial em `src/` e o arquivo de configuração em `config/`.
* Escrever os cenários de teste em `tests/` e configurar a execução automática no CI.
* Preencher `docs/matriz-rastreabilidade.md` e `docs/plano-gcs.md` com o cenário escolhido para o estudo de caso.
