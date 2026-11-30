# Sistemas Supervisórios e IHM - Exercícios


### Questão 1 - Assinale a alternativa que está errada no que tange aos sistemas Supervisórios.

(a) Os Supervisórios foram criados para supervisão e controle de quantidades elevadas de variáveis de entrada e saída digitais e analógicas distribuídas.
<p>(b) Os Supervisórios são menos dependentes do hardware que as IHMs.
<p>(c) Os Supervisórios  possuem os mesmos recursos que as IHMs.
<p>(d) Os Supervisórios  em geral possuem maiores e melhores recursos gráficos.
<p>(e) Os Supervisórios podem lidar com armazenamento de dados.

### Questão 2 - Qual a alternativa falsa sobre as potencialidades da aquisição de dados por meio dos sistemas SCADA (Supervisórios) 

(a) Eles não permitem aquisição de dados por falta de recursos de software.
<p>(b) A aquisição de dados dos SCADAS permite criar diagnósticos, particularmente uteis para a manutenção de plantas e equipamentos industriais.
<p>(c) Os Supervisórios são essenciais como fontes de ligação entre plantas automatizadas e banco de dados.
<p>(d) Os dados aquisitados por meio dos SCADAs permitem traçar predições de equipamentos e processos.
<p>(e) Utilizando um software do tipo Analytics é possível traçar uma cadeia de valor com os dados do processo que leva à otimização do mesmo.

### Questão 3 - Em cada uma das alternativas responda se é mais adequado para SCADA (Supervisório) ou IHM.

<p>- Quase sempre armazenam dados.
<p>- Quase nunca armazenam dados. 
<p>- Envolve muitos processos e/ou máquinas.
<p>- Alto nível de visualização e controle.
<p>- Costumam ficar próximos ou atarraxados às máquinas.

### Questão 4 - Qual alternativa esta errada no que tange a necessidade de uso de IHMs.

(a) Controle de Processo.
<p>(b) Facilitar a supervisão.
<p>(c) Notificações aos operadores.
<p>(d) Configuração de máquinas.
<p>(e) Armazenamento de dados de processo

### Questão 5 - Qual não é uma aplicação típica para IHMs?

(a) Operações que envolvem muitos processos e ou máquinas
<p>(b) Visualização de dados de processo da máquina
<p>(c) Visualização de dados dos motores e/ou equipamentos de uma linha de produção.
<p>(d) Visualização de alarmes gerados por alguma condição anormal do sistema.
<p>(e) Operação em modo manual de componentes da máquina.


### Questão 6 - Sobre as similaridades entre IHMs e SCADAS (Supervisório) assinale a alternativa que está errada.

(a) Requerem as mesmas competências para serem desenvolvidos.
<p>(b) Têm basicamente o mesmo proposito.
<p>(c) Construídos com componentes fundamentalmente diferentes.
<p>(d) Podem prover o mesmo tipo de visualização e controle.
<p>(e) Podem ser construídos com as mesmas ferramentas de desenvolvimento.


## Respostas

### Questão 1

Embora ambos sejam interfaces de interação entre o operador e o processo industrial, um sistema supervisório (SCADA) vai muito além dos recursos típicos de uma IHM local (painel dedicada/embarcada).

Análise das alternativas

(a) Correta: Sistemas supervisórios são projetados para monitorar e supervisionar plantas com grande número de sinais digitais e analógicos distribuídos em rede, integrando múltiplos CLPs, RTUs ou controladores.

(b) Correta: Supervisórios rodam tipicamente em servidores ou estações PC/industriais com maior independência de hardware proprietário em comparação a muitas IHMs dedicadas, que costumam ser vinculadas a modelos, barramentos ou ecossistemas específicos do fabricante.

(c) Incorreta: Supervisórios oferecem recursos mais amplos do que uma IHM convencional — como bancos de dados históricos (historian), relatórios avançados, gestão de alarmes em escala de planta, múltiplos clientes/estações e integração com camadas superiores (como MES e ERP).

(d) Correta: Por operarem em computadores com maior capacidade de processamento e resolução de tela, supervisórios tendem a oferecer telas sinópticas mais ricas, detalhadas e flexíveis do que painéis de IHM compactos.

(e) Correta: O registro de tendências, eventos e históricos de variáveis em bancos de dados é uma função clássica de sistemas supervisórios.

### Questão 2

A aquisição de dados (DA — Data Acquisition) é justamente um dos pilares centrais dos sistemas SCADA (Supervisory Control and Data Acquisition), coletando variáveis de processo em tempo real a partir de CLPs, RTUs e sensores para exibição, registro e análise.

Análise das alternativas

(a) Falsa: Sistemas SCADA são projetados exatamente para adquirir, processar e disponibilizar dados de campo e de controle via software, frequentemente utilizando protocolos industriais (como OPC UA, Modbus ou DNP3) e drivers de comunicação.

(b) Verdadeira: O histórico de variáveis, estados de equipamentos e alarmes facilita a identificação de falhas, gargalos e comportamentos anômalos, apoiando manutenções corretivas e preventivas.

(c) Verdadeira: Supervisórios atuam como ponte entre o nível de controle/campo e bases de dados (locais, historians ou corporativas), viabilizando rastreabilidade e relatórios.

(d) Verdadeira: Com séries históricas consistentes e amostragem adequada, os dados coletados servem de base para análises de tendência, manutenção preditiva e modelos estatísticos ou de aprendizado de máquina.

(e) Verdadeira: Ferramentas de Analytics e Business Intelligence consomem os dados estruturados a partir do SCADA para gerar indicadores, identificar perdas e orientar melhorias operacionais.

### Questão 3

Supervisório, IHM, Supervisório, Supervisório, IHM


### Questão 4

Embora algumas IHMs avançadas possam gravar logs simples em memória interna ou cartão SD, o armazenamento estruturado e histórico de dados de processo não é uma finalidade ou necessidade primária do uso de uma IHM local — essa função pertence tipicamente aos sistemas supervisórios (SCADA) e bancos de dados (historians).

Análise das alternativas

(a) Correta: A IHM permite ao operador intervir localmente no processo, enviando comandos de partida, parada, seleção de modo e ajuste de setpoints ao CLP.

(b) Correta: Apresenta de forma visual e intuitiva o estado da máquina ou célula (níveis, temperaturas, status de motores e válvulas), facilitando o acompanhamento operacional.

(c) Correta: Exibe mensagens de falha, alertas e alarmes locais para orientar o operador rapidamente diante de condições anormais.

(d) Correta: Permite parametrizar receitas, tempos, limites e ajustes operacionais diretamente no painel da máquina.

(e) Errada: A IHM tem foco na interação em tempo real entre operador e máquina, com capacidade limitada de memória e processamento; a retenção e gestão de grandes volumes de dados históricos ficam a cargo de sistemas SCADA ou servidores dedicados.

### Questão 5

As IHMs (Interfaces Homem-Máquina) são projetadas para atuação local — geralmente dedicadas a uma máquina específica, célula de manufatura ou pequeno trecho de linha. Quando há necessidade de coordenar, supervisionar e integrar simultaneamente múltiplos processos ou várias máquinas distribuídas pela planta, a solução típica passa a ser um sistema SCADA (Supervisório) ou SDCD.

Análise das alternativas

(a) Não é aplicação típica: Operações amplas com muitos processos e máquinas distribuídas exigem visão centralizada de planta, alta capacidade de comunicação e banco de dados robusto — escopo característico de sistemas SCADA/SDCD, não de uma IHM local.

(b) Aplicação típica: Exibir variáveis operacionais da própria máquina (pressão, temperatura, velocidade, contagem de peças) é uma função básica de qualquer IHM.

(c) Aplicação típica: Monitorar estados, correntes, falhas ou status de acionamento de motores e equipamentos de uma célula ou linha local faz parte do uso cotidiano das IHMs.

(d) Aplicação típica: Apresentar avisos e alarmes locais para rápida tomada de decisão pelo operador no chão de fábrica é um dos principais motivos para adotar uma IHM.

(e) Aplicação típica: Disponibilizar telas de manutenção ou comando manual (ligar/desligar atuadores individualmente para testes, ajuste ou recuperação de falha) é padrão em painéis de máquina.

### Questão 6

No contexto típico de questões sobre similaridades entre IHMs e sistemas SCADA, ressalta-se que ambos compartilham elementos básicos de interface e arquitetura de automação (como telas gráficas, objetos de animação, tags vinculadas a variáveis de CLP/controladores, alarmes, comandos e drivers/protocolos de comunicação), ainda que escalem de forma distinta (painel embarcado/dedicado versus estação/servidor em rede).

Análise das alternativas
(a) Correta (dentro da lógica da questão): O desenvolvimento de telas, organização de informações operacionais, associação de tags, tratamento de alarmes e lógica de interação com o processo apoia-se em competências semelhantes de engenharia de automação e design de interface.

(b) Correta: Ambos têm o propósito fundamental de permitir a interação entre o operador humano e o processo industrial — monitorando estados e enviando comandos ou ajustes.

(c) Incorreta: Embora existam diferenças de escala, capacidade de processamento e armazenamento (IHM local versus SCADA em PC/servidor), ambos se baseiam em conceitos e componentes funcionais análogos de interface homem-máquina e comunicação industrial, não sendo construídos sob paradigmas ou componentes fundamentalmente opostos.

(d) Correta: Em nível de operação local/supervisão, ambos podem exibir indicadores, estados de atuadores, gráficos e permitir comandos ou alterações de setpoints.

(e) Correta: Diversos fabricantes oferecem ambientes integrados ou suítes unificadas em que o projeto de telas, tags e comunicação segue fluxos e ferramentas muito próximos para IHMs e sistemas supervisórios.


