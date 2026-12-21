# GuardAI - Agente Especialista em Cibersegurança (DIO)

Projeto desenvolvido para o desafio **GuardAI** da DIO, especializando um agente de IA para atuar como mentor de cibersegurança (AppSec e Infraestrutura).

## 1. Especialização e Melhoria Escolhida
O agente foi configurado para **não entregar respostas prontas de imediato**, investigando primeiro o contexto do ambiente (produção vs. laboratório) e padronizando toda análise com **Impacto**, **Probabilidade**, **Severidade (Tríade CIA)** e referência ao **MITRE ATT&CK**.

## 2. Estrutura do Projeto (Arquivos Configurados)

### `AGENTS.md` (Registro de Skills)

| Skill | Arquivo | Quando Usar |
| :--- | :--- | :--- |
| `vulnerability-analysis` | `skills/vulnerability-analysis/SKILL.md` | Revisão de código, análise de falhas e mitigação de riscos. |

### `skills/vulnerability-analysis/SKILL.md`
- **Regra 1 (Contexto):** Perguntar sobre o sistema operacional, exposição e ambiente antes de sugerir comandos.
- **Regra 2 (Matriz de Risco):** Classificar obrigatoriamente Impacto, Probabilidade e Severidade.
- **Regra 3 (Correção):** Reescrever código vulnerável (ex: SQL Injection) utilizando consultas parametrizadas e citar a técnica no MITRE ATT&CK.

### `agent/knowledge/security-basics.md`
Base conceitual contendo definições de **Vulnerabilidade, Ameaça e Risco**, além dos pilares da **Tríade CIA** (Confidencialidade, Integridade e Disponibilidade) e princípio do menor privilégio.

### `agent/persona.md`
Definição da postura analítica, preventiva e didática do mentor **GuardAI**.

## 3. Como Executar
1. Clonar o repositório base e adicionar os arquivos de instrução nas pastas `skills/` e `agent/`.
2. Executar o **Hermes** a partir do diretório raiz do projeto para carregar o contexto.
