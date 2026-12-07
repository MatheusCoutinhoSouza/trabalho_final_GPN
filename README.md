# SIRV – Sistema Integrado de Regulação de Vagas

Trabalho final da disciplina **Gerência de Processos de Negócio** – Bacharelado em Sistemas de Informação, Ifes – Campus Serra (2026).
Professor: Mateus Barcellos Costa.

**Tema 6:** Gestão de consultas, encaminhamentos e regulação de vagas na rede pública de saúde.

**Repositório:** https://github.com/MatheusCoutinhoSouza/trabalho_final_GPN

## Integrantes

- Matheus Coutinho de Souza
- Nelson Bonfante Demaria Neto

## Organização do repositório

| Pasta / arquivo | Conteúdo |
|---|---|
| `relatorio.pdf` | Relatório completo do trabalho |
| `processos/` | Modelos BPMN 2.0 editáveis (`.bpmn`) e exportações em PNG |
| `prototipos/` | Protótipos de baixa fidelidade das telas (T01 a T13) e o mapa de navegação (T00) |
| `apresentacao/` | Slides da apresentação (PDF e formato editável) |

### Processos modelados

| ID | Processo | Arquivo |
|---|---|---|
| P1 | Agendamento de consulta na UBS | `processos/P1_agendamento_consulta_ubs.bpmn` |
| P2 | Solicitação de encaminhamento à atenção especializada | `processos/P2_solicitacao_encaminhamento.bpmn` |
| P3 | Regulação e autorização de vaga | `processos/P3_regulacao_autorizacao_vaga.bpmn` |
| P4 | Agendamento na unidade executante e contrarreferência | `processos/P4_agendamento_executante_contrarreferencia.bpmn` |
| — | Colaboração entre Paciente, UBS, Central de Regulação e Unidade Executante | `processos/Colaboracao_encaminhamento_regulacao.bpmn` |

### Protótipos

| Tela | Perfil |
|---|---|
| T00 – Mapa de navegação | — |
| T01 – Login | Todos |
| T02 – Solicitar consulta / T03 – Meus atendimentos | Paciente |
| T04 – Pedidos de consulta / T05 – Agenda do dia | Recepção da UBS |
| T06 – Atendimento / T07 – Solicitação de encaminhamento | Médico da UBS |
| T08 – Painel de encaminhamentos | Setor de marcação |
| T09 – Fila de regulação / T10 – Análise da solicitação | Médico regulador |
| T11 – Busca e reserva de vaga | Técnico de regulação |
| T12 – Reservas recebidas e comparecimento | Unidade executante |
| T13 – Consulta e contrarreferência | Médico especialista |

## Como acessar os artefatos

- **Modelos BPMN:** abra https://demo.bpmn.io e arraste o arquivo `.bpmn` para a página, ou abra no Camunda Modeler. As imagens em PNG estão na mesma pasta.
- **Protótipos:** as imagens das telas estão em `prototipos/` e também aparecem no relatório (seção 7).
- **Relatório:** `relatorio.pdf`, na raiz do repositório.
