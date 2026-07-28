Miniguia de Estudos com NotebookLM – Fórmula 1 (Regulamento 2026)
Objetivo

O objetivo deste caderno temático é desenvolver um plano de estudos sobre unidades de potência, aerodinâmica e telemetria na Fórmula 1, utilizando o NotebookLM como ferramenta de apoio ao aprendizado.

O estudo foi desenvolvido como um hobby, com a finalidade de compreender de forma mais aprofundada o funcionamento dos carros e das estratégias adotadas pelas equipes. Com esse conhecimento, pretendo realizar análises mais precisas das corridas, interpretar dados técnicos e entender melhor o impacto das mudanças regulamentares durante as temporadas da Fórmula 1.

Fontes Utilizadas

Os materiais utilizados para compor este caderno foram selecionados a partir de documentos técnicos em PDF e conteúdos públicos relacionados ao regulamento da Fórmula 1.

https://www.ijfmr.com/papers/2025/4/53663.pdf
https://www.formula1.com/en/latest/article/2026-regulations-explained-all-you-need-to-know-about-f1s-new-power-units.14jfv7a36905uDJDdNyfQd
[Aerodynamics in Formula 1 A Literature Review.pdf](https://github.com/user-attachments/files/30476039/Aerodynamics.in.Formula.1.A.Literature.Review.pdf)
https://www.sae.org/books/analysis-techniques-racecar-data-acquisition-second-edition-r-408
https://www.topracingshop.com/blog/f1-2026-rules-explained.html

Engenharia de Prompts e "Cicatrizes"

Durante o desenvolvimento deste caderno utilizei diferentes abordagens de prompts para extrair respostas mais completas do NotebookLM. Abaixo estão alguns exemplos das perguntas utilizadas e os principais aprendizados obtidos.

Prompt 1
Como as novas regras de 2026 afetarão as ultrapassagens na F1?
Principais conclusões

As novas regras foram desenvolvidas para aumentar a quantidade de disputas roda a roda por meio da combinação de quatro fatores principais:

1. Substituição do DRS pelo Modo Ultrapassagem
O DRS deixa de existir.
O piloto que estiver a menos de um segundo do adversário poderá utilizar o Modo Ultrapassagem.
O sistema fornece energia elétrica adicional (+0,5 MJ).
Enquanto o carro da frente reduz gradualmente sua potência elétrica após aproximadamente 290 km/h, o perseguidor mantém toda a potência elétrica até cerca de 337 km/h, aumentando significativamente as chances de ultrapassagem.
2. Aerodinâmica Ativa

Dois modos passam a controlar automaticamente as asas dianteira e traseira:

Modo X (Straight Mode): reduz o arrasto aerodinâmico nas retas, aumentando a velocidade máxima e economizando energia.
Modo Z (Corner Mode): aumenta o downforce nas curvas para maximizar a aderência.

O novo regulamento também reduz o efeito do chamado ar sujo, permitindo que um carro mantenha aproximadamente 90% do downforce mesmo seguindo outro de perto.

3. Gestão Estratégica de Energia

Com a nova divisão de potência de 50% combustão e 50% elétrica, a bateria passa a ser um recurso estratégico.

Os pilotos deverão alternar entre:

voltas de recarga;
voltas de ataque;
utilização do Boost Button;
utilização do Modo Ultrapassagem.

Além disso, a retirada do MGU-H faz retornar parte do turbo lag, exigindo maior habilidade no controle do acelerador.

4. Carros Mais Ágeis

Os carros de 2026 serão:

menores;
mais leves;
mais estreitos.

Essas mudanças facilitarão disputas em circuitos travados como Mônaco e Singapura.

Prompt 2
Como a aerodinâmica ativa afetará o desempenho em curvas?
Principais conclusões

A aerodinâmica ativa permitirá que o carro altere automaticamente sua configuração conforme o trecho do circuito.

Modo Z

Nas curvas:

as asas retornam para maior inclinação;
aumenta-se o downforce;
melhora-se a aderência;
permite velocidades maiores em curvas.
Redução do ar turbulento

O novo conceito aerodinâmico permitirá que o carro perseguidor mantenha cerca de 90% da carga aerodinâmica, reduzindo o subesterço provocado pelo ar sujo.

Menos Downforce Geral

Apesar da aerodinâmica ativa, o regulamento reduz aproximadamente 30% do downforce total.

Como consequência:

carros mais ariscos;
maior exigência do piloto;
maior dificuldade em saídas de curvas.
Prompt 3
Como a gestão de energia pode afetar a corrida devido ao novo split de potência 50/50?
Principais conclusões

A gestão de energia se tornará um dos principais fatores estratégicos das corridas.

Os novos motores terão aproximadamente:

50% da potência proveniente do motor V6;
50% proveniente do sistema elétrico (MGU-K).

Isso cria novas estratégias.

Voltas de Recarga

O piloto reduz o ritmo para recuperar energia.

Voltas de Ataque

Após carregar a bateria, utiliza toda a potência disponível para ultrapassar.

Superclipping

Parte da potência do motor é desviada para recarregar a bateria mesmo com acelerador totalmente pressionado.

Lift-off Regeneration

O piloto recupera energia ao aliviar o acelerador antes da frenagem.

Prompt 4
O que é Superclipping?
Resumo

O Superclipping é uma estratégia automática de recuperação de energia.

Em vez de depender apenas das frenagens, o sistema utiliza parte da potência do motor de combustão para acionar o MGU-K como gerador elétrico.

Características:

controlado automaticamente pela ECU;
pode gerar até 250 kW de potência de recarga;
reduz discretamente a aceleração no final das retas;
prepara a bateria para novas fases de ataque.
Dificuldades Encontradas (Cicatrizes)

Durante a utilização do NotebookLM percebi alguns desafios:

respostas muito extensas quando o prompt era genérico;
excesso de detalhes técnicos em algumas consultas;
necessidade de dividir perguntas muito amplas em tópicos menores;
melhores resultados quando os prompts especificavam exatamente o aspecto desejado (motor, aerodinâmica, estratégia ou telemetria).

Esses ajustes mostraram que pequenas mudanças na formulação dos prompts impactam diretamente a qualidade das respostas obtidas.

Principais Aprendizados

Ao final do estudo foi possível compreender:

funcionamento das novas unidades de potência de 2026;
impacto da aerodinâmica ativa nas curvas e nas retas;
importância da gestão de energia durante a corrida;
funcionamento do Superclipping e do Lift-off Regeneration;
influência das novas regras nas ultrapassagens e na estratégia das equipes.

Esses conhecimentos servirão como base para acompanhar as corridas da Fórmula 1 com uma visão mais técnica e aprofundada.

# Glossário

### Downforce
Força aerodinâmica que pressiona o carro contra o solo, aumentando a aderência nas curvas.

### Drag
Resistência do ar ao movimento do veículo.

### MGU-K
Motor-gerador responsável por recuperar energia cinética durante as frenagens e fornecer potência elétrica ao carro.

### MGU-H
Motor-gerador que recuperava energia dos gases do escapamento do turbo. Foi removido no regulamento de 2026.

### Superclipping
Estratégia automática de recuperação de energia que utiliza parte da potência do motor de combustão para recarregar a bateria, mesmo com o acelerador totalmente pressionado.

### Lift-off Regeneration
Técnica de recuperação de energia em que o piloto alivia o acelerador antes da frenagem para recarregar a bateria.

### Modo X (Straight Mode)
Configuração da aerodinâmica ativa utilizada nas retas para reduzir o arrasto e aumentar a velocidade máxima.

### Modo Z (Corner Mode)
Configuração da aerodinâmica ativa utilizada nas curvas para aumentar o downforce e melhorar a aderência.

### Override
Modo de potência máxima utilizado durante ultrapassagens.

### SOC (State of Charge)
Nível de carga disponível na bateria durante a corrida.
