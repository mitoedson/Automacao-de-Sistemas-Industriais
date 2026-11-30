# Sensores e Atuadores - Exercícios


### Questão 1 - Assinale a alternativa que está errada no que tange aos usos dos sensores:

(a) Os sensores capacitivos podem detectar metais ou dielétricos.
<p>(b) Os sensores capacitivos podem detectar objetos plásticos em esteiras.
<p>(c) Os sensores controlam processos automatizados.
<p>(d) Os sensores indutivos podem detectar metais em esteiras.
<p>(e) Os sensores indutivos não são adequados para detectar objetos plásticos


### Questão 2 - Uma esteira em instalação portuária sujeita a poeira, possui imãs presos para ajudar a medir sua velocidade. Qual o sensor é mais adequado para essa finalidade:

(a) Os sensores tipo “Reed Switches”.
<p>(b) Os sensores ópticos
<p>(c) Os sensores indutivos
<p>(d) Os sensores de contato.
<p>(e) Sensores ultra-sônicos


### Questão 3 - Qual não é considerado um atuador:

(a) Um motor elétrico.
<p>(b) Um inversor de frequência
<p>(c) Uma válvula do tipo on-off.
<p>(d) Uma válvula do tipo proporcional
<p>(e) Uma chave mecânica de contato.

### Questão 4 - Sensores do tipo “encoder” consistem normalmente de discos perfurados acoplados mecanicamente a um eixo é correto afirmar que:

(a) Esses sensores fazem medidas indiretas dispensando contatos mecânicos.
<p>(b) Esses sensores são utilizados para medição de posição e velocidades.
<p>(c) Esses sensores são inúteis para controle de elevadores.
<p>(d) Esses sensores apenas são utilizados para medição de posição.
<p>(e) Esses sensores apenas são utilizados para medição de velocidades.

### Questão 5 - Qual é a alternativa verdadeira: Um inversor de frequência é um equipamento que:

(a) Nunca está presente em academias de ginástica.
<p>(b) Parte e para motores elétricos sem variar sua velocidade
<p>(c) Varia a abertura de válvulas proporcionais.
<p>(d) Parte e para motores elétricos variando sua velocidade em um range de 0 a 100% da velocidade nominal do motor.
<p>(e) Está em todos os elevadores.

### Questão 6 - Sobre os diversos sensores é incorreto assinalar:

(a) Sensores Ultrassônicos não funcionam com materiais de baixa densidade (espuma).
<p>(b) Sensores Indutivos são sensíveis a Interferências eletromagnéticas.
<p>(c) Sensores capacitivos podem detectar materiais não metálicos
<p>(d) Sensores Hall possuem vida curta
<p>(e) Sensores Fotoelétricos possuem grande faixa de medição.

### Questão 7 - Sobre os diversos sensores é incorreto assinalar:

(a) Sensores Ultrassônicos possuem resposta linear com a distância.
<p>(b) Sensores Indutivos são de vida longa.
<p>(c) Sensores Hall possuem vida longa
<p>(d) Sensores capacitivos podem detectar apenas materiais não metálicos
<p>(e) Sensores Fotoelétricos possuem resposta rápida.

### Questão 8 - Sobre os diversos sensores é incorreto assinalar:

(a) Em sensores Fotoelétricos, o emissor e detector são posicionados de forma que o objeto a ser detectado bloqueia ou
reflete o feixe luminoso quando presente na região de interesse.
<p>(b) Sensores Indutivos usam correntes induzidas por campos magnéticos com o objetivo de detectar objetos metálicos por
perto.
<p>(c) Em sensores capacitivos, um campo oscilatório é utilizado para determinar a capacitância nas placas do sensor.
Quando a mudança de capacitância ultrapassa o limiar de sensibilidade a saída do sensor é ativada.
<p>(d) Sensores Hall constitui-se tipicamente uma de uma bobina magnética energizada.
<p>(e) Sensores Ultrassônicos. O método ultra-sônico para medida de deslocamentos utiliza um circuito eletrônico que fornece um trem de pulsos para excitar um transdutor piezoelétrico o qual gera uma frente de onda de pressão acústica que se propaga no ar até atingir o alvo ou objeto. Parte da energia acústica desta frente de onda retorna para o transdutor em forma de um eco após um certo intervalo de tempo.

### Questão 9 - Os tipos principais de atuadores utilizados em automação industrial são pneumáticos, hidráulicos e elétricos. Assinale a falsa sobre os atuadores:

(a) Os atuadores elétricos convertem eletricidade em movimento, oferecendo baixa precisão e controle, por esse motivo
são menos utilizados.
<p>(b) Os atuadores elétricos convertem eletricidade em movimento, oferecendo alta precisão e controle, usados em robótica
e posicionamento.
<p>(c) Os atuadores Hidráulicos usam óleo sob pressão
<p>(d) Os atuadores Pneumáticos usam ar comprimido, ideais para tarefas rápidas e com boa força, como garras e cilindros.
<p>(e) Os atuadores Hidráulicos são excelentes para grandes cargas e força, comuns em máquinas pesadas.


## Respostas: 

### Questão 1

c. Os sensores não controlam processos. Eles detectam e medem grandezas físicas (presença, posição, temperatura etc.) e enviam um sinal ao controlador, como um CLP. É o controlador que processa essa informação e decide a ação, comandando os atuadores.

Por que as demais estão corretas:

a) Sensores capacitivos detectam tanto metais quanto materiais dielétricos (plástico, vidro, madeira, líquidos, grãos).<br>
b) Por isso, eles também detectam objetos plásticos em esteiras.<br>
d) Sensores indutivos detectam metais, inclusive em esteiras, pois atuam por campo eletromagnético.<br>
e) Sensores indutivos só respondem a materiais metálicos, então não servem para plásticos.


### Questão 2

![alt text](image-1.png)

Alternativa a. Reed Switch é o mais adequado: ele é uma ampola de vidro selada com duas lâminas ferromagnéticas que se fecham quando um ímã passa perto. Como o contato é feito dentro da ampola e o acionamento é magnético, poeira, sujeira e umidade não interferem. Cada passagem de ímã gera um pulso, e a frequência desses pulsos indica a velocidade da esteira. Como os ímãs já estão presos à esteira, o sensor se encaixa naturalmente no problema.

Por que as outras não servem tão bem:<br>
b) Ópticos: a poeira suja a lente ou obstrui o feixe, causando falhas de leitura.<br>
c) Indutivos: detectam metais, não ímãs especificamente. Poderiam reagir a qualquer parte metálica da estrutura, sem ser seletivos para os ímãs.<br>
d) De contato: têm desgaste mecânico, e o contato físico com a esteira em movimento e com poeira não é adequado.<br>
e) Ultrassônicos: medem distância por eco e não são feitos para detectar passagem de ímãs. Além disso, poeira em suspensão pode atrapalhar a medição.

A dica para esse tipo de questão: quando aparecem ímãs no enunciado, pense em Reed Switch (ou sensores de efeito Hall), principalmente em ambiente sujo.



### Questão 3

A alternativa certa é a e. O que é um atuador: dispositivo que converte um sinal de comando em uma ação sobre o processo (movimento, vazão, calor etc.), ou seja, produz um efeito físico.

Análise das alternativas:<br>
a) Motor elétrico: atuador. Converte energia elétrica em movimento.<br>
b) Inversor de frequência: é um acionamento (conversor de potência) que controla a velocidade do motor. Quem realiza o movimento é o motor; o inversor apenas condiciona a energia entregue a ele. Por isso, geralmente não é classificado como atuador.<br>
c) Válvula on-off: atuador. Abre ou fecha a passagem do fluido.<br>
d) Válvula proporcional: atuador. Regula a vazão de forma gradual.<br>
e) Chave mecânica de contato: aqui está o ponto de atenção. Uma chave mecânica de contato (tipo fim de curso, botoeira) normalmente é considerada um sensor/dispositivo de entrada, pois detecta ou informa um estado e envia sinal ao controlador. Ela não é um atuador. Já um contator (chave eletromagnética) seria outra história, pois ele comuta cargas.

### Questão 4

A alternativa certa é a b. Por que encoders medem velocidade: o encoder gera pulsos a cada passagem de uma abertura do disco. Se você conta os pulsos ao longo do tempo (frequência dos pulsos), obtém a velocidade de rotação. Se conta o total de pulsos (ou lê o código absoluto), obtém a posição angular. É o mesmo princípio do exemplo da esteira com ímãs, só que com muito mais resolução. Por isso encoders são muito usados em motores com inversor de frequência, servomotores e robôs justamente para realimentar velocidade e posição.

Análise das alternativas:<br>
a) Duvidosa/errada. Existe uma sacada aqui: o encoder óptico típico funciona sem contato mecânico entre o sensor e o disco (usa luz), mas a afirmação “faz medidas indiretas dispensando contatos mecânicos” é vaga e não é a descrição mais completa e precisa do que o encoder faz. Ela é uma “pegadinha” em relação à b.<br>
b) Correta. Posição e velocidade.<br>
c) Errada. São muito úteis em elevadores, onde informam a posição da cabine e a velocidade do motor.<br>
d) Errada. “Apenas posição” ignora o uso para velocidade.<br>
e) Errada. “Apenas velocidades” ignora o uso para posição.

Dica: quando uma alternativa diz “apenas”, desconfie. Aqui, “apenas posição” e “apenas velocidade” são restrições que o encoder não tem, e a b é a única que reúne as duas aplicações.

### Questão 5

A alternativa certa é a d. O inversor de frequência varia a frequência (e a tensão) aplicada ao motor de indução, o que permite controlar a velocidade, em princípio de 0 a 100% da velocidade nominal (e até acima dela, com enfraquecimento de campo, dependendo do caso). Além disso, ele permite partida suave e controle do torque. A redação “parte e para” se refere à partida e parada do motor.

Por que as outras estão erradas:<br>
a) “Nunca está presente em academias”: o “nunca” é um sinal de alerta. Esteiras ergométricas, por exemplo, usam controle eletrônico de velocidade do motor, e ventilação e bombas de piscina também podem usar inversores.<br>
b) “Sem variar sua velocidade”: é justamente o oposto da função principal do inversor. Quem parte e para o motor sem variar a velocidade é uma partida direta ou um contator.<br>
c) “Varia a abertura de válvulas proporcionais”: isso é função de um posicionador ou de um sinal analógico (4 a 20 mA, por exemplo) para a válvula. O inversor atua em motores, não em válvulas.<br>
e) “Está em todos os elevadores”: o “todos” também é sinal de alerta. Muitos elevadores modernos usam inversores, mas há elevadores hidráulicos, elevadores antigos com motores de duas velocidades ou controle por contatores, e outros sistemas de acionamento.

Dica: assim como no caso do “apenas”, palavras como “nunca” e “todos” costumam indicar alternativas erradas. Sua cautela quanto aos elevadores foi o raciocínio certo.


### Questão 6

A alternativa errada é a d. Sensores de efeito Hall não têm partes móveis nem contato mecânico, então praticamente não sofrem desgaste. Eles têm vida útil longa, ao contrário do Reed Switch. Dizer que possuem vida curta é falso.

As demais estão corretas:
a) Materiais de baixa densidade e porosos, como espuma, absorvem as ondas sonoras em vez de refleti-las bem, e isso dificulta a detecção pelo sensor ultrassônico. Por isso, esse costuma ser tratado como uma limitação conhecida desses sensores, e a afirmação é considerada verdadeira nesse tipo de questão. Ela é um pouco forte ao dizer “não funcionam”, mas a ideia central está correta.<br>
b) Sensores indutivos podem ser afetados por campos eletromagnéticos intensos, como os gerados por soldas, motores e inversores de frequência.<br>
c) Sensores capacitivos detectam materiais não metálicos (plástico, vidro, madeira, líquidos).<br>
e) Sensores fotoelétricos têm grande alcance, que pode chegar a dezenas de metros em barreiras, muito maior que os indutivos e capacitivos.

### Questão 7

Alternativa errada é a d. A palavra “apenas” deixa a afirmação falsa. Sensores capacitivos detectam materiais não metálicos (plástico, vidro, madeira, líquidos), mas também detectam metais. Portanto, eles não se limitam a não metálicos.

As demais estão corretas:<br>
a) Em sensores ultrassônicos analógicos, a saída costuma ser proporcional ao tempo de eco, e portanto linear com a distância.<br>
b) Sensores indutivos não têm contato mecânico nem partes móveis, o que garante vida útil longa.<br>
c) Sensores Hall também não têm partes móveis, então têm vida longa (o oposto do que a Questão 6 afirmava).<br>
e) Sensores fotoelétricos têm resposta muito rápida, pois a detecção é feita pela luz.

### Questão 8

![Sensor de efeito Hall WEG](image.png)

A alternativa errada é a d. Sensor de efeito Hall não é constituído de uma bobina magnética energizada. Ele é feito de um elemento semicondutor (uma pastilha fina) percorrido por corrente. Quando um campo magnético (de um ímã, por exemplo) atravessa esse elemento perpendicularmente, surge uma pequena tensão transversal, chamada tensão Hall. Ou seja, o sensor detecta o campo magnético externo e não gera um campo por bobina. Quem usa bobina é o sensor indutivo.

As demais estão corretas:
a) Descreve bem o princípio dos fotoelétricos: emissor e receptor posicionados de modo que o objeto bloqueie (barreira ou por interrupção) ou reflita (difuso ou retrorrefletivo) o feixe.<br>
b) Sensores indutivos geram um campo magnético oscilante, que induz correntes (de Foucault) no metal próximo, alterando o circuito e acionando a saída.<br>
c) Descreve corretamente o capacitivo: campo oscilatório, variação da capacitância e saída ativada ao passar o limiar de sensibilidade.<br>
e) Descreve o princípio do tempo de voo do ultrassônico: pulsos excitam um transdutor piezoelétrico, a onda acústica viaja até o alvo e o eco retorna após um intervalo de tempo proporcional à distância.

Dica: nessa questão, a pegadinha é trocar o princípio de um sensor pelo de outro. Fixe a associação: indutivo = bobina, Hall = semicondutor + campo magnético.


### Questão 9

A alternativa a é falsa. Atuadores elétricos oferecem alta precisão e excelente controle (posição, velocidade e torque), e não baixa precisão. Além disso, são muito utilizados na indústria, não o contrário. Servomotores e motores de passo, por exemplo, são a base de robôs, máquinas CNC e sistemas de posicionamento. A alternativa b diz exatamente o oposto da “a” e está correta.

As demais estão corretas:<br>
c) Atuadores hidráulicos usam fluido (normalmente óleo) sob pressão.<br>
d) Atuadores pneumáticos usam ar comprimido e são rápidos, simples e limpos, comuns em garras e cilindros. Têm força moderada, o que a questão resume como “boa força”.<br>
e) Atuadores hidráulicos entregam grandes forças, por isso aparecem em prensas, escavadeiras e outras máquinas pesadas.
