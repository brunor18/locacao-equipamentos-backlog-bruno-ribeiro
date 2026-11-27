# Sistema de Locação de Equipamentos — Locadora Obra Forte

Backlog de produto estruturado no GitHub Issues e GitHub Projects para a disciplina de **Gestão Ágil de Projetos de Software** (Fatec Araras — Prof. Me. Orlando Saraiva Júnior).

## Contexto do Projeto
A **Locadora Obra Forte** aluga equipamentos para construção e reforma (betoneiras, marteletes, compactadores, geradores, andaimes e escoras), gerenciando cerca de 40 modelos, 350 equipamentos e 900 clientes entre pessoas físicas e construtoras.

O sistema web planejado neste backlog substitui o controle manual atual (planilhas, contratos em papel e cadernos de entrega) para resolver os principais gargalos operacionais:
- Falta de visibilidade sobre disponibilidade e localização dos equipamentos;
- Cálculo manual e inconsistente de valores de locação;
- Devolução de equipamentos com defeito sem registro e sem vistoria;
- Ausência de controle de manutenção preventiva;
- Atrasos não cobrados e novas locações para clientes inadimplentes;
- Agendamento informal de entregas e coletas em obras.

## Perfis de Usuário
| Perfil | Descrição | Principais Necessidades |
| :--- | :--- | :--- |
| **Cliente** | Pessoa física ou construtora cadastrada | Consultar catálogo, reservar, prorrogar e acompanhar locações |
| **Atendente** | Funcionário do balcão | Cadastrar clientes, registrar locações/devoluções, receber pagamentos e agendar entregas |
| **Técnico** | Responsável pela manutenção | Vistoriar equipamentos devolvidos e registrar manutenções preventivas e corretivas |
| **Motorista** | Responsável pelas entregas e coletas | Visualizar a rota do dia e registrar entregas e coletas nas obras |
| **Gerente** | Responsável pela locadora | Manter catálogo e preços, acompanhar taxa de ocupação e faturamento |

## Estrutura do Backlog
O backlog contém **6 épicos**, **28 estórias de usuário** (vinculadas como *sub-issues* aos respectivos épicos) e **80 pontos** estimados por comparação (tendo a `E3-02` como referência de 5 pontos).

| ID | Épico | Estórias | Pontos |
| :--- | :--- | :---: | :---: |
| **E1** | Catálogo e equipamentos | 5 | 12 |
| **E2** | Clientes | 4 | 13 |
| **E3** | Locações | 5 | 15 |
| **E4** | Reservas e entregas | 5 | 15 |
| **E5** | Vistoria e manutenção | 4 | 13 |
| **E6** | Cobranças, avisos e relatórios | 5 | 12 |
| **Total** | | **28** | **80** |

### Sprint 1 (MVP — 20 pontos)
A primeira sprint (duração de 1 semana) contempla o fluxo completo de cadastro, locação no balcão, devolução e vistoria técnica:
- `E1-01` — Cadastrar modelo de equipamento (3 pts)
- `E1-02` — Cadastrar equipamentos de um modelo (2 pts)
- `E2-01` — Cadastrar cliente (3 pts)
- `E3-01` — Calcular o valor da locação (3 pts)
- `E3-02` — Registrar a locação no balcão (5 pts) *(contém registro de divisão de estória em comentário)*
- `E3-03` — Registrar a devolução (2 pts)
- `E5-01` — Vistoriar equipamento devolvido (2 pts)

## Regras de Negócio Principais
- **RN01:** Controle individual por número de patrimônio e estados (`Disponível`, `Reservado`, `Locado`, `Em vistoria`, `Em manutenção`, `Baixado`).
- **RN02:** Precificação escalonada por faixa de dias (1–6 diária limitada à semanal; 7–29 proporcional à semanal limitada à mensal; 30+ proporcional à mensal).
- **RN03:** Caução cobrada na retirada, devolvida após vistoria sem danos ou descontada em caso de reparo.
- **RN04:** Cadastro PF/PJ com bloqueio automático por atraso ou débito pendente.
- **RN05:** Multa por atraso de diária + 20% por dia, por equipamento.
- **RN06 / RN07:** Vistoria técnica obrigatória na devolução e manutenção preventiva a cada 200 horas de uso ou 90 dias.
- **RN08 / RN09 / RN10:** Regras de reserva online (1 a 30 dias, tolerância até 10h), frete por faixa de distância (até 30 km, máximo de 6 viagens por período) e prorrogação online.
- **RN11 a RN14:** Geração de contrato, privacidade de dados (LGPD) por perfil, avisos automáticos por e-mail e formas de pagamento (Pix, cartão ou dinheiro).

## Organização no GitHub Projects
- **Project:** `project-construcao-bruno`
- **Campos configurados:** `Status`, `Sprint` (Iteration — 1 semana), `Estimativa` (Number) e `Prioridade` (`Alta`, `Média`, `Baixa`).
- **Visualizações:**
  - **Sprint 1:** Quadro (Board) agrupado por `Status` filtrado pela `Sprint 1`.
  - **Backlog por épico:** Tabela (Table) agrupada por `Parent issue` filtrada por `label:estória`.

## Autor
Bruno de Oliveira Ribeiro (`brunor18`) — Fatec Araras
