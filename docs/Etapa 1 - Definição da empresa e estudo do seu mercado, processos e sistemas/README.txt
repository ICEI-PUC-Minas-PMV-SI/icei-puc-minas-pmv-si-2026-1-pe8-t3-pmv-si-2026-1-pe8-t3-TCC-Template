# 1. ETAPA 1 - APRESENTACAO DA EMPRESA, MERCADO, PROCESSOS E SISTEMAS

## 1.1 Apresentacao da empresa

A empresa selecionada para o desenvolvimento deste projeto foi a GSRS S.A.S., pertencente ao grupo internacional Cleverdemy. Trata-se de uma corretora internacional de investimentos que atua no setor de servicos financeiros, especificamente no segmento de intermediacao e suporte a negociacao de ativos financeiros por meio de plataformas digitais. A organizacao possui natureza privada, com operacoes distribuidas em diferentes paises da Europa e da America Latina. No contexto deste projeto, o estudo concentrou-se na unidade da Argentina, localizada em Buenos Aires, responsavel pelo atendimento de investidores brasileiros.

A empresa possui aproximadamente 200 colaboradores em suas operacoes globais, sendo cerca de 35 profissionais na unidade analisada. A estrutura operacional dessa unidade e voltada principalmente para atendimento comercial, acompanhamento de investidores e retencao de clientes. O modelo de funcionamento baseia-se na gestao de carteiras de investidores por agentes de retencao, que acompanham a atividade das contas, orientam os clientes quanto ao uso da plataforma e monitoram indicadores operacionais relacionados a depositos, retiradas, volume de operacoes, saldos, margem, clientes ativos e desempenho individual por carteira.

A escolha da empresa justifica-se pela existencia de um problema real de gestao da informacao. Embora a organizacao ja utilizasse sistemas relevantes em sua rotina, como o Microsoft Dynamics 365 para relacionamento com clientes e a plataforma Sirix/Leverate para operacoes de trading, parte do acompanhamento gerencial ainda dependia de consultas isoladas, extracoes manuais e planilhas. Essa situacao dificultava a consolidacao dos dados, a rastreabilidade dos indicadores e a tomada de decisao diaria pela gestao da area de retencao.

Nesse contexto, o projeto BrokerLab foi desenvolvido com o objetivo de estruturar um ambiente analitico integrado para apoiar a operacao. A solucao implementada organiza dados do CRM Dynamics 365 e da plataforma Sirix/Leverate em um data warehouse PostgreSQL, com camadas de tratamento e governanca, e disponibiliza indicadores gerenciais em dashboards do Power BI. Dessa forma, o projeto contribui para melhorar o acompanhamento de metas, a performance dos agentes, a priorizacao de carteiras e a confiabilidade das informacoes utilizadas pela gestao.

## 1.2 Analise de mercado

A GSRS S.A.S. atua no mercado de servicos financeiros, no segmento de corretoras de investimento e plataformas digitais de negociacao. Esse setor e caracterizado pela intermediacao de operacoes financeiras, pelo suporte a investidores e pela disponibilizacao de ambientes tecnologicos para negociacao de ativos como moedas, indices, commodities, acoes e criptoativos.

Nos ultimos anos, o setor passou por forte processo de digitalizacao. A expansao das plataformas online de investimento aumentou a competitividade entre corretoras e tornou a experiencia digital, a qualidade do atendimento e a capacidade de uso de dados fatores importantes para a manutencao e retencao de clientes. Nesse ambiente, empresas que conseguem acompanhar o comportamento dos investidores de forma estruturada tendem a responder mais rapidamente a sinais de inatividade, queda de engajamento, reducao de depositos ou mudancas no perfil operacional das carteiras.

Entre os principais concorrentes do setor estao corretoras e plataformas internacionais como eToro, XM, AvaTrade e Interactive Brokers. Essas empresas competem pela variedade de ativos ofertados, pela qualidade das plataformas digitais, pela experiencia do usuario, pela disponibilidade de informacoes em tempo real e pela capacidade de suporte ao investidor. Alem disso, o mercado financeiro digital apresenta consumidores cada vez mais exigentes quanto a agilidade, confiabilidade e clareza das informacoes.

No caso da empresa analisada, observa-se que a area de retencao possui papel estrategico, pois atua diretamente na manutencao da atividade dos investidores dentro da plataforma. A ausencia de um ambiente analitico integrado representava uma fragilidade operacional, uma vez que dificultava a visao consolidada sobre desempenho de agentes, depositos, retiradas, clientes que operaram no dia e clientes pendentes de acao. Ao mesmo tempo, a existencia de sistemas operacionais com grande volume de dados representava uma oportunidade clara para desenvolvimento de uma solucao de Business Intelligence.

A matriz SWOT a seguir resume os principais fatores internos e externos identificados no contexto da empresa e do projeto.

**Tabela 1 - Matriz SWOT da empresa analisada**

| Ambiente | Elemento | Descricao |
|---|---|---|
| Interno | Forcas | Estrutura comercial especializada em retencao de investidores; uso de sistemas operacionais consolidados, como Microsoft Dynamics 365 e Sirix/Leverate; geracao continua de dados sobre clientes, depositos, retiradas, saldos, margem e operacoes de trading; proximidade dos agentes com o comportamento das carteiras. |
| Interno | Fraquezas | Antes do projeto, havia dependencia de planilhas e extracoes manuais para consolidacao de indicadores; baixa integracao analitica entre CRM e plataforma de trading; dificuldade de auditoria dos numeros usados para acompanhamento de metas; ausencia de dashboards gerenciais integrados para a area de retencao. |
| Externo | Oportunidades | Crescimento do mercado de investimentos digitais; maior adocao de ferramentas de Business Intelligence no setor financeiro; possibilidade de uso de dados para aumentar retencao, produtividade comercial e governanca; evolucao futura para alertas automaticos, calculo de comissoes e analises preditivas. |
| Externo | Ameacas | Concorrencia intensa entre corretoras digitais e fintechs; rapida evolucao tecnologica do setor; exigencias regulatórias e de privacidade relacionadas ao tratamento de dados financeiros e pessoais; risco de perda de clientes caso a empresa nao acompanhe rapidamente sinais de inatividade ou queda de engajamento. |

Fonte: Elaborado pelos autores (2026).

A analise evidencia que a empresa possui estrutura operacional e fontes de dados relevantes, mas precisava evoluir na forma de integrar, tratar e transformar esses dados em informacoes gerenciais. O BrokerLab responde diretamente a essa necessidade ao consolidar os dados operacionais em um ambiente analitico, permitindo acompanhamento de metas, performance individual, visao executiva do piso e call list operacional.

## 1.3 Analise de processos e sistemas

O processo analisado neste projeto esta relacionado a operacao de retencao de investidores. Esse processo tem inicio quando um cliente e encaminhado para uma carteira acompanhada por um agente responsavel. A partir desse momento, o agente passa a monitorar a atividade da conta, acompanhar depositos, retiradas, saldos, equity, margem e operacoes realizadas na plataforma de trading. O objetivo operacional e manter o cliente ativo, estimular a continuidade das operacoes e apoiar o atingimento das metas individuais e coletivas da equipe.

Na rotina da empresa, os agentes utilizam o Microsoft Dynamics 365 como sistema de gestao de relacionamento com clientes. Nesse ambiente sao armazenadas informacoes cadastrais, dados de relacionamento, responsaveis pela carteira, status de leads e registros associados as contas dos investidores. Paralelamente, a plataforma Sirix/Leverate registra as contas de trading, os saldos, a equity, os snapshots diarios e as operacoes realizadas pelos clientes.

Um ponto tecnico relevante identificado no projeto e a necessidade de integrar os dados desses dois ambientes. A entidade `lv_tpaccountbase`, existente no contexto do CRM, funciona como ponte entre o cadastro do cliente e a conta de trading, permitindo relacionar o `crm_account_id` ao `sirix_login`. Sem esse vinculo, nao seria possivel associar de forma confiavel as operacoes registradas no Sirix aos clientes e agentes cadastrados no CRM.

Antes do desenvolvimento da solucao, o fluxo de informacao apresentava limitacoes. Os dados existiam nos sistemas operacionais, mas a analise gerencial dependia de consultas fragmentadas, relatorios nativos e planilhas. O acompanhamento de clientes que operaram ou nao operaram no dia, metas de deposito, unique depositors e desempenho por agente nao possuia uma estrutura integrada e auditavel. Essa situacao gerava retrabalho, risco de divergencia nos indicadores e menor velocidade para tomada de decisao.

O projeto BrokerLab estruturou uma solucao de dados para superar essas limitacoes. A arquitetura implementada utiliza um banco PostgreSQL denominado `db_brokerlab`, organizado em camadas analiticas. O fluxo geral da solucao pode ser descrito da seguinte forma:

```text
CRM Dynamics 365       Sirix/Leverate
        |                    |
        v                    v
      stg_raw -> bronze -> silver -> gold -> Power BI
                         ^
                         |
                  config / domain
```

A camada `stg_raw` recebe os dados brutos provenientes dos sistemas fonte. A camada `bronze` armazena copias tipadas e auditaveis, preservando rastreabilidade de ingestao. A camada `silver` realiza limpeza, padronizacao, deduplicacao e preparacao dos dados para consumo analitico. As camadas `config` e `domain` concentram regras de negocio, cadastros governados, dominios, metas, calendario, agentes, aliases e catalogo de ativos. Por fim, a camada `gold` disponibiliza o modelo dimensional e as views semanticas utilizadas pelo Power BI.

Na camada `gold`, o projeto implementa dimensoes e fatos voltados a analise gerencial. Entre as principais tabelas estao `gold.dim_tempo`, `gold.dim_agente`, `gold.dim_cliente`, `gold.dim_ativo`, `gold.fato_movimentacao_financeira`, `gold.fato_operacao`, `gold.fato_cliente_trade_dia` e `gold.fato_meta_agente_mes`. Alem disso, foram criadas views semanticas para facilitar o consumo no Power BI, como `gold.vw_team_month_performance`, `gold.vw_agent_month_performance`, `gold.vw_agent_day_performance`, `gold.vw_call_list_today` e `gold.vw_data_quality_summary`.

Os dashboards desenvolvidos no Power BI utilizam esse modelo para apoiar tres frentes principais da operacao:

- **Visao Executiva do Piso:** acompanha deposito liquido, meta mensal, percentual de atingimento, run rate, gap de meta, depositos, withdrawals e ranking de agentes.
- **Performance por Agente:** apresenta desempenho individual, meta mensal e diaria, evolucao diaria, unique depositors, trades, clientes pendentes e carteira do agente.
- **Operacao Diaria / Call List:** identifica clientes que ja operaram no dia, clientes pendentes, prioridade de contato, saldos, equity, ultimo deposito e distribuicao por agente, prioridade e lead status.

Os principais indicadores implementados incluem deposito liquido, meta mensal de deposito, meta diaria derivada, percentual de atingimento, run rate, gap de meta, unique depositors, clientes que operaram no dia, pendentes hoje, trading client days, volume negociado, PnL, balance e equity. A solucao tambem contempla mecanismos de governanca e verificacao de qualidade, como checks de reconciliacao financeira, identificacao de clientes sem agente resolvido, aliases sem correspondencia, operacoes sem ativo classificado e metas com valores default.

Do ponto de vista da maturidade dos sistemas de informacao, a empresa ja possuia sistemas operacionais capazes de registrar dados relevantes, mas apresentava baixa maturidade analitica antes do projeto, devido a dependencia de processos manuais e ausencia de integracao estruturada para BI. Com a implementacao do BrokerLab, a maturidade evolui para um modelo mais integrado, rastreavel e orientado a indicadores, ainda que algumas funcionalidades permanecam como evolucao futura.

Entre as oportunidades de melhoria futuras estao a integracao estruturada com plataformas de telefonia, como Voiso ou Microsip, para mensurar produtividade de contato; a implementacao oficial do calculo de comissoes; a configuracao operacional de alertas automaticos; e o fortalecimento de controles de acesso, como Row-Level Security no Power BI. Esses pontos tambem sao tratados no Planejamento Estrategico de TI e na Governanca de TI da Etapa 4.

**Tabela 2 - Informacoes tecnicas sobre os sistemas e a solucao**

| Elemento | Descricao |
|---|---|
| Sistema de CRM | Microsoft Dynamics 365 |
| Plataforma de trading | Sirix/Leverate |
| Banco analitico do projeto | PostgreSQL `db_brokerlab` |
| Arquitetura de dados | Camadas `stg_raw`, `bronze`, `silver`, `config`, `domain` e `gold` |
| Modelo de consumo | Star schema e views semanticas na camada `gold` |
| Ferramenta de BI | Microsoft Power BI em modo Import |
| Fontes principais | Dados cadastrais, contas, agentes, transacoes financeiras, depositos, withdrawals, trades, snapshots diarios, metas, calendario e ativos |
| Integracao CRM-Sirix | Realizada por chaves de conta, com destaque para `lv_tpaccountbase` como entidade de ligacao entre cliente CRM e login Sirix |
| Governanca de dados | Templates Excel versionados, scripts Python de carga, dominios de negocio, checks SQL e views de qualidade |
| Relatorios e dashboards | Visao executiva, performance por agente e call list operacional |
| Limitacoes atuais | Telefonia nao integrada, comissao oficial em evolucao futura, necessidade de ajustes operacionais para data dinamica, acessos e RLS |

Fonte: Elaborado pelos autores (2026).

O mapeamento de processos e sistemas demonstra que a principal contribuicao do projeto esta na transformacao de dados operacionais dispersos em informacoes gerenciais integradas. A solucao BrokerLab reduz a dependencia de planilhas manuais para os indicadores cobertos pelo MVP, aumenta a rastreabilidade dos calculos e oferece uma base mais consistente para tomada de decisao na area de retencao.
