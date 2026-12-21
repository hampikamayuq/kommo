# Página privada de atendimento sobre o MCP oficial da Kommo — análise

Etapa: somente análise e protótipo local (`prototipo/index.html`, dados fictícios, MCP simulado).
Nada foi escrito na conta Kommo. A ponte `kommo-mcp` da QARA não foi usada nem consultada.

## O que foi verificado na conta (somente leitura, sem abrir mensagens de pacientes)

- Plano Enterprise, fuso America/Sao_Paulo, **um único usuário** ("Clínica Qara") compartilhado pela recepção.
- Um funil ("Funil de vendas") com as etapas: Leads de entrada → pendente conversão em consulta →
  TENTATIVA APOS 2 SS → consulta/procedimento agendada → consulta confirmada → nova consulta já marcada →
  MARCAR EM 2 / 3 / 4 MESES → administrativo; fechadas: PACIENTE RECORRENTE (ganho) e Cancelado e alta (perdido).
- 13 robôs (Salesbot), 12 ativos, vários ligados a etapas (Leads novos, Consulta agendada, Marcação em 2/3/4 meses,
  Acompanhamento 1 dia sem resposta, Avaliação Google).
- Mais de 50 respostas prontas, parte delas modelos de WhatsApp aprovados.

## O que o MCP oficial permite — e o que isso impõe ao desenho

| Necessidade | Ferramenta | Limite que afeta a página |
|---|---|---|
| Fila de quem espera resposta | `list_unanswered` | Examina no máximo 250 conversas abertas, ordenadas pelo início, não pela última mensagem. |
| Conversas de um paciente | `list_conversations` | Só por lead ou por contato. **Não existe listagem de todas as conversas da conta.** |
| Ler mensagens | `read_messages` | Por conversa, texto. Um mesmo chat é dividido em várias conversas; a encerrada não reabre. |
| Responder | `prepare_send_message` → `confirm_draft` | Duas etapas obrigatórias; rascunho vale 10 min; só em conversa aberta. **Cota de 500 mensagens/mês pela API.** |
| Funil hoje | `get_pipeline_brief` | Fotografia do momento, sem histórico. |
| Conversão e movimentação | `list_events` (`lead_status_changed`, `lead_added`) | Páginas de até 100 eventos; períodos longos exigem muitas chamadas. |
| Leads parados | `list_stagnant_deals` | "Parado" = sem alteração no lead, não sem contato. |
| Atualização em tempo real | `subscribe_webhook` | Sem isso, a página só atualiza por consulta periódica. |

Três consequências:

1. **A cota de 500 envios/mês é o maior risco.** Uma recepção com centenas de leads abertos gasta isso em dias.
   A página serve como complemento (responder a fila de espera), não como substituta do chat do Kommo,
   a menos que se compre mais envios. Precisa ser decidido antes de construir.
2. **Um navegador não fala com o MCP diretamente.** É necessário um pequeno servidor que guarde a autorização
   da Kommo e faça as chamadas; a página fala só com ele. É também onde fica o login privado.
3. **Mensagens enviadas pela API aparecem no Kommo como "robô".** Como a conta tem um só usuário,
   quem respondeu precisa ser registrado pela própria página (seletor "Atendente").

## Decisão registrada

A página será **complemento ao chat do Kommo, por enquanto**. O trabalho principal da recepção continua no Kommo;
a página atende a fila de espera e os relatórios, dentro dos 500 envios/mês. Consequências para a construção:

- O medidor de cota fica sempre visível e avisa quando estiver perto do fim.
- Com a cota esgotada, a página continua útil para ler e para os relatórios; a resposta vai pelo Kommo.
- Não é preciso cobrir áudio, anexos nem iniciar conversas novas nesta fase.

## Trabalhar na conversa certa

Riscos concretos e como o protótipo trata cada um:

- Paciente com mais de uma conversa aberta (ex.: WhatsApp no lead novo e Instagram no lead de retorno):
  a resposta fica bloqueada até a atendente escolher; o histórico da outra fica esmaecido.
- Conversa encerrada: a página mostra o histórico, mas não deixa responder (o Kommo não reabre).
- Paciente escreve enquanto a atendente redige: antes de confirmar, a página relê a conversa e exige nova confirmação.
- Envio para o paciente errado: a tela de revisão mostra paciente, canal, lead/etapa e a última mensagem dele —
  os mesmos dados que o rascunho do MCP devolve.

## Preservar o fluxo da recepção

A página **só lê e responde**. Não muda etapa, não cria tarefa, não encerra conversa, não dispara robô.
Mover lead continua sendo feito no Kommo, porque os robôs disparam por etapa e um movimento feito por fora
poderia mandar mensagens automáticas indevidas. As etapas e seus nomes são usados como estão.

## Relatórios de funil propostos

- Leads por etapa hoje.
- No período (7/30/90 dias): leads novos e quantos chegaram a agendada, confirmada e cancelado.
- Movimentações entre etapas.
- Conversas aguardando resposta agora e maior espera.
- Leads parados há 14 dias ou mais.

## Conferido com conversas reais (20/12/2026, somente leitura)

Li a fila de espera e o histórico de uma conversa. O simulador foi ajustado para os formatos reais.

- **As conversas vêm só com números.** Fila e lista de conversas trazem id do contato e do lead, sem nome nem etapa.
  A página precisa de uma consulta a mais por lead para mostrar quem é o paciente.
- **Conversa encerrada vem sem lead vinculado.** Só a conversa aberta aponta para o lead.
- **Anexos aparecem como "arquivo", sem texto e sem link.** A página consegue avisar que há um anexo, não mostrá-lo.
- **A fila "aguardando resposta" tem muito ruído.** Das 29 conversas em espera, cerca de 20 terminam em
  "Obrigada", "Ok" ou parecido, e duas são ofertas de fornecedores. A fila real de trabalho é bem menor;
  vale separar "provável encerramento" do que pede resposta.
- **A fila é parcial.** Há mais de 250 conversas abertas; o MCP examina as 250 mais recentes.
- **Há três tipos de autor nas respostas:** a recepção pelo Kommo, os robôs, e "WhatsApp Business" —
  este último aparece em arquivos e em mensagens curtas, o que sugere envio fora do chat do Kommo
  (aplicativo do WhatsApp ou outra integração). Vale confirmar com a recepção, pois faz parte do fluxo atual.

## Pontos em aberto (não verificados)

- Como o MCP se comporta fora da janela de 24 h do WhatsApp (se recusa ou exige modelo aprovado).
- Se uma resposta enviada pela API interrompe o robô "Acompanhamento 1 dia sem resposta", como acontece no chat do Kommo.
- Por que existem vários robôs ativos com função parecida ("Leads novos" ×4, "Marcação em 2 meses" ×2) —
  não afeta a página, mas vale conferir.

## Protótipo

Abrir `prototipo/index.html` no navegador. O bloco "Simulador do MCP" usa os mesmos nomes e parâmetros das
ferramentas oficiais; o rodapé mostra cada chamada feita e permite simular paciente respondendo e cota esgotada.
Testado em navegador automatizado: fila, escolha entre duas conversas, revisão e envio, aviso de mensagem nova,
recusa por cota e aba Funil, sem erros. Em tela de celular funciona, mas o histórico fica apertado.

## Etapa 1 — página dentro do Claude, somente leitura (20/12/2026)

Código em `pagina/index.html`; criada como artefato privado no Claude
(https://claude.ai/artifact/C5KoH5KKhTB5izDXgK3HmU). Usa só o conector oficial "Kommo", com nove ferramentas
de leitura declaradas: `get_account_context`, `list_unanswered`, `list_conversations`, `read_messages`,
`get_lead_context`, `search_leads`, `get_pipeline_brief`, `list_events`, `list_stagnant_deals`.
Nenhuma ferramenta de escrita ou envio está liberada para a página.

- **Conversas:** fila de quem espera resposta, separada em "pedem resposta" e "provável encerramento";
  busca por nome ou telefone; histórico de todas as conversas do paciente; aviso quando há mais de uma aberta;
  botão "Responder no Kommo" que abre o lead certo.
- **Funil:** leads novos no período (7, 30 ou 90 dias) e para onde foram; mediana até a primeira mudança de etapa;
  todos os leads por etapa hoje; mudanças de etapa; leads parados há 14 dias ou mais.
- **Modo "dados fictícios":** o simulador, com os mesmos formatos da conta real, para treino e testes.

Conferido na conta real antes de escrever:

- Eventos de mudança de etapa trazem a etapa como texto ("Funil de vendas / MARCAR EM 4 MESES"); etapas
  apagadas aparecem como "stage <número>".
- Em 30 dias houve cerca de 80 mudanças de etapa, quase nenhuma para "consulta agendada" ou "consulta confirmada".
  O caminho mais comum é "Leads de entrada" direto para "MARCAR EM 4 MESES". O funil, portanto, não mede
  conversão em consulta; a página mostra isso em vez de calcular uma taxa enganosa.

Testado em navegador: fora do Claude (só fictício), com o conector respondendo nos formatos reais, com o conector
desconectado e com recusa da Kommo. Sem erros. Não testado: a página aberta de fato no Claude com o conector real.

## Aba Avaliação (21/12/2026)

Últimas 100 conversas em que um paciente escreveu (descobertas pelos eventos `incoming_chat_message`;
conversas só com disparo de robô ficam de fora). Para cada uma, lidas as 50 mensagens mais recentes.

- **Números, sem IA:** mediana até a resposta da recepção, respondidas em até 1 hora, conversas esperando
  resposta agora (fora agradecimentos) e de onde saíram as mensagens (Kommo, "WhatsApp Business", robô).
  Recepção = Kommo ou "WhatsApp Business"; o robô não conta como resposta. Um turno começa na primeira
  mensagem do paciente sem resposta e termina na primeira resposta da recepção.
- **Qualidade, pelo Claude, só ao clicar:** nota de 0 a 10 e critérios (respondeu ao perguntado, informação
  completa, próximo passo, dados de cadastro para agendamento e nota fiscal, tom), com resumo, melhoria e trecho
  citado. Lotes de 8 conversas. Conversas sem resposta da recepção não são avaliadas.
- **Dados ao Claude:** só no texto da avaliação, CPF, CEP, telefone e e-mail viram rótulos ([CPF], [CEP],
  [e-mail], [telefone ou documento]) e o nome do paciente vira "Paciente". A página e o Kommo mostram tudo completo;
  o cadastro para Doctoralia e nota fiscal segue igual. Nada é salvo: recarregar a página apaga as notas
  (o botão "Copiar relatório" guarda um resumo).

Testado em navegador com conector e Claude simulados (o Claude simulado devolve notas falsas: testa o fluxo,
não a qualidade das notas). Não testado: a avaliação com o Claude de verdade e o tempo de leitura com 100 conversas reais.

### Ajustes depois do primeiro uso real (21/12/2026)

- Conferido numa conversa real: o autor "WhatsApp Business" é a recepção digitando pelo app do WhatsApp
  (respostas como "Dia 15 não temos mais vaga"), não um robô. A conversa deixou de marcá-lo como "automático".
- Respostas a lembretes ("Boa tarde. Sim, confirmado", "Yes") e figurinhas passam a contar como provável
  encerramento. Uma saudação sozinha ("Bom dia") continua pedindo resposta.
- Celular: a fila e a conversa aparecem uma de cada vez, com "Voltar à fila"; na Avaliação, os números de cada
  conversa ganharam rótulo ("Resposta típica", "Mensagens enviadas").
