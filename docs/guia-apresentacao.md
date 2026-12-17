# Guião da apresentação: TP3 QoSI (mecanismos de QoS com VNFs)

## Como usar

O André apresenta o problema e a arquitetura (cerca de 3 min 30 s), o Diogo faz a demonstração ao vivo (cerca de 5 min) e o Francisco apresenta os resultados e a conclusão (cerca de 4 min). Total: cerca de 12 min 30 s, mais as perguntas.

- O limite de tempo do TP3 não está no enunciado; no TP1 era 15 minutos. Confirmem com o docente. Se forem 10 minutos, usem os cortes indicados no fim de cada parte.
- O texto está escrito para ser dito em voz alta, não lido palavra a palavra. Usem-no para ensaiar e fiquem com as frases-chave.
- **[ecrã]** diz o que deve estar a ser mostrado; entre parênteses retos estão os gestos.
- Os comandos e o que se vê em cada passo da demonstração estão explicados em pormenor no [guia de demonstração](guia-demonstracao.md).

## Preparação

Na véspera, seguir a secção 2 do [guia de demonstração](guia-demonstracao.md): `sudo make test` com 26/26, `sudo make monitoring` e o Grafana a abrir. Ensaiar a apresentação inteira uma vez, com cronómetro.

Dez minutos antes:

1. Computador ligado à corrente e aplicações pesadas fechadas.
2. Topologia já arrancada sem QoS, porque demora cerca de 20 s:

   ```bash
   sudo make run PROFILE=baseline
   ```

3. Janelas abertas, por esta ordem:
   - o [relatório final](relatorio/relatorio.pdf), na Figura 1 (topologia);
   - o terminal com a consola `containernet>`, com a letra aumentada para se ler ao fundo da sala;
   - o Grafana em http://localhost:3000, com o intervalo "Last 5 minutes";
   - a pasta `results/full/figures`, com `load.png`, `policing.png` e `flood.png`;
   - o [vídeo de demonstração](video/demonstracao.mp4), como plano B.

## André: problema e arquitetura (≈ 3 min 30 s)

### Abertura (≈ 30 s)

**[ecrã]** primeira página do relatório final.

Boa tarde. Somos o André Pinto, o Diogo Pinto e o Francisco Lage, do grupo PL11. O nosso trabalho implementa mecanismos de QoS como funções de rede virtualizadas. A pergunta é simples: se tirarmos o QoS de dentro do router e o passarmos para software, em contentores, continua a funcionar, e quanto custa? A resposta curta: funciona, o atraso da voz desce de 109 para 5 milissegundos, e o custo é pequeno para uma ligação de acesso.

### O problema (≈ 45 s)

Numa ligação congestionada há uma só fila. Um download TCP enche-a, e um pacote de voz que chega fica à espera atrás de cerca de cem pacotes de 1500 bytes. A 10 Mbit/s, isso são mais de 100 ms, e a recomendação Y.1541 pede no máximo 100 ms para voz.

Tradicionalmente isto resolve-se com equipamento dedicado: listas de acesso, policiadores e filas no router. Em NFV, essas funções passam a ser software, as VNFs, que se criam e reconfiguram em segundos.

### A arquitetura (≈ 1 min 30 s)

**[ecrã]** Figura 1 do relatório.

Esta é a rede que emulámos com o Containernet. [apontar para a esquerda] Os clientes: um de VoIP, um de vídeo, um de downloads TCP e o h_x, que não está autorizado. [apontar para a direita] Os servidores. [apontar para o meio] E a cadeia de serviço: quatro VNFs, cada uma num contentor Docker, por onde passa todo o tráfego, por esta ordem. Seguimos a arquitetura DiffServ: marcar à entrada e tratar por classes no ponto de congestionamento.

[apontar para cada caixa] A VNF1 é o classificador: com nftables, marca o campo DSCP. EF para a voz, AF31 para o vídeo e zero para o resto. A VNF2 é a firewall: política default-deny, só passam os clientes e as portas autorizados. A VNF3 faz duas coisas. À entrada, policia: um token bucket por classe, que descarta o que excede o contrato. À saída, que é o gargalo de 10 Mbit/s, agenda com HTB em três classes, com a voz servida primeiro. A VNF4 monitoriza: conta os pacotes por classe. [apontar para baixo] O Prometheus e o Grafana recolhem as métricas de todas as VNFs, numa rede de gestão à parte.

### Duas decisões (≈ 45 s)

Primeira: usámos só mecanismos nativos do Linux, nftables e tc. São os mesmos de um router Linux real e são fáceis de inspecionar.

Segunda: tudo é definido num ficheiro de configuração. A ordem das VNFs, os parâmetros e cinco perfis, de "sem QoS" a "cadeia completa", estão no `config/chain.yaml`. Mudar de perfil é reconfigurar as VNFs sem tocar na topologia, e 26 testes automáticos verificam cada VNF isoladamente.

É isso que o Diogo vos vai mostrar ao vivo.

*Se o tempo for curto:* reduzir "Duas decisões" à última frase.

## Diogo: demonstração ao vivo (≈ 5 min)

**[ecrã]** terminal com a consola `containernet>`; o Grafana numa janela ao lado.

### A cadeia (≈ 40 s)

```
h_voip traceroute -n 10.0.2.11
```

A topologia já está a correr, sem QoS: as VNFs estão em modo de passagem. [apontar para a saída] O traceroute mostra seis saltos: as quatro VNFs, o router do núcleo e o servidor. Cada VNF é um salto IP, e não há outro caminho.

### Sem QoS (≈ 1 min)

```
traffic 20
```

Este comando gera durante 20 segundos uma chamada de voz, vídeo a 4 Mbit/s e quatro downloads TCP.

Enquanto corre: o nosso gerador põe em cada pacote um número de sequência e o instante de envio, e o recetor calcula o atraso, a sua variação e as perdas. Como todos os contentores leem o mesmo relógio da máquina, o atraso num sentido é exato, sem sincronização.

[quando aparecer o resultado] O atraso da voz, no percentil 95, está perto de 110 ms, acima dos 100 da Y.1541, e há algumas perdas em voz e vídeo.

### Com a cadeia completa (≈ 1 min 15 s)

```
profile full
```

Mudamos para a cadeia completa. [apontar para as mensagens] A topologia é a mesma; cada VNF recebeu outra configuração.

```
traffic 20
```

[quando aparecer o resultado] A voz desce para cerca de 5 ms, que é só o atraso do núcleo, e deixa de haver perdas em voz e vídeo. E o TCP continua com cerca de 5,6 Mbit/s: não perdeu débito.

### Controlo de acesso (≈ 30 s)

```
h_x ping -c 2 -W 1 10.0.2.11
```

O h_x não está na lista de clientes autorizados: 100% de perdas. A firewall descarta-o logo na VNF2.

### Policiamento e monitorização (≈ 1 min 30 s)

```
traffic 20 stress
```

Agora o vídeo envia 6 Mbit/s, acima dos 5 contratados, e o h_x tenta enviar 2 Mbit/s.

**[ecrã]** mudar para o Grafana enquanto corre.

[apontar para o painel do policiador] Aqui: cerca de 100 pacotes por segundo descartados na classe AF31, que é o excesso do vídeo. [apontar para o painel da firewall] Aqui: cerca de 200 por segundo bloqueados, que é o tráfego do h_x. E a classe EF, a voz, não tem descartes.

**[ecrã]** voltar ao terminal.

[quando aparecer o resultado] O vídeo fica nos 5 Mbit/s, com cerca de 16% de perdas, que é o excesso. Nenhum pacote do h_x chega. E a voz continua nos 5 ms.

Isto foi uma corrida de 20 segundos. O Francisco mostra o que medimos em 420.

*Se o tempo for curto:* saltar o traceroute e o ping do h_x; o `traffic 20 stress` já mostra a firewall.

*Se a demonstração falhar:* abrir o vídeo de demonstração em 1:08 (demonstração no terminal) ou em 4:47 (Grafana) e comentar por cima com o mesmo texto.

## Francisco: resultados e conclusão (≈ 4 min)

### O método (≈ 30 s)

**[ecrã]** `load.png`.

Para os resultados não nos ficámos por uma corrida. Uma campanha automática correu dez cenários: 420 corridas de 60 segundos, cinco repetições por ponto, com intervalos de confiança de 95%. Tudo se reproduz com um comando.

### Carga crescente (≈ 1 min)

[apontar para o gráfico do atraso] Aqui aumentamos o número de downloads TCP. Sem QoS, o atraso da voz fica nos 109 ms; com QoS, fica nos 5 ms, com um ou com oito downloads.

[apontar para o gráfico do débito TCP] O TCP fica com 5,58 Mbit/s com a cadeia e 5,60 sem ela. A diferença é a voz e o vídeo que deixaram de se perder. O custo existe, mas está noutro sítio: o atraso da classe best effort quase duplica, de 109 para 198 ms.

### Vídeo fora do perfil (≈ 50 s)

**[ecrã]** `policing.png`.

Aqui a fonte de vídeo envia até 12 Mbit/s, contra 5 contratados. Sem QoS, quem envia mais fica com mais: o TCP fica sem débito e a voz perde 38% dos pacotes.

Os perfis mostram que os mecanismos se completam. Só com policiamento, o débito fica protegido, mas a voz continua nos 107 ms, porque a fila é única. Só com agendamento, a voz fica bem, mas o vídeo passa a ter 176 ms de atraso. Com os dois, o excesso é cortado à entrada e o vídeo que passa tem 6 ms.

### Tráfego não autorizado (≈ 30 s)

**[ecrã]** `flood.png`.

Com 12 Mbit/s de tráfego não autorizado, o agendamento protege a voz e o vídeo, mas não o TCP, que compete com esse tráfego na mesma classe. Só a firewall o protege: 5,6 Mbit/s. Na qualidade da chamada, o MOS estimado fica em 4,4 com a cadeia e desce para 1,4 sem QoS.

### Otimização e custo (≈ 45 s)

A otimização deu três regras simples. Filas curtas: filas maiores não dão mais débito, só mais atraso, de 44 ms com 20 pacotes para 592 ms com 300. Débito garantido igual ao contratado: com só 3 Mbit/s para o vídeo perdem-se 35% dos pacotes. E o balde do policiador tem de caber a maior rajada legítima: com 5 kB, descartam-se 75% de um vídeo que cumpre o contrato.

Quanto ao custo da virtualização: sem gargalo, a cadeia encaminha 3,3 Gbit/s, contra 9,2 em encaminhamento direto, e acrescenta 0,03 ms. Para uma ligação de 10 Mbit/s é irrelevante.

### Conclusão (≈ 30 s)

**[ecrã]** conclusão do relatório final (secção 6).

Em resumo: os cinco aspetos de QoS do enunciado, em quatro VNFs, numa cadeia configurável por um ficheiro. A lição principal é que os mecanismos se completam: o agendamento garante o atraso, o policiamento a equidade e a firewall protege a classe sem garantias. Como trabalho futuro, propomos um orquestrador que vigie e escale as VNFs.

Obrigado, ficamos à disposição para perguntas.

*Se o tempo for curto:* em "Otimização e custo", dizer só a frase do custo da virtualização.

## Preparação para perguntas

Respostas curtas. Quem responde: o André para a arquitetura e as VNFs, o Diogo para a medição e a demonstração, o Francisco para os resultados e as limitações. As respostas mais longas estão na secção 6 do [guia de demonstração](guia-demonstracao.md); todos devem conseguir responder a todas.

| Pergunta provável | Resposta curta | Quem |
|---|---|---|
| Porque é que isto é NFV? | Cada função é software num contentor, em hardware comum. A infraestrutura é o Docker, o Open vSwitch e o Containernet; o `qosnet.py` faz o papel de orquestrador, criando e configurando as VNFs a partir do `chain.yaml`. | André |
| Porque nftables e tc, e não SDN? | São os mecanismos nativos de QoS do Linux, os mesmos de um router real, e fáceis de explicar. O Open vSwitch é só o comutador. | André |
| Porque é que a classe EF está limitada a 1 Mbit/s? | Uma classe com prioridade absoluta e sem limite pode deixar as outras sem serviço. O limite no HTB e o policiador de 200 kbit/s à entrada impedem isso. | André |
| Porque é que a VNF1 remarca o que já vem marcado? | Na fronteira de um domínio DiffServ não se confia na marcação de fora; senão qualquer cliente marcava o seu tráfego como EF. | André |
| Como se troca a ordem das VNFs ou se junta uma? | Edita-se a lista `chain` no `config/chain.yaml`; endereços e rotas são gerados a partir dela. Uma VNF nova é uma pasta com um `Dockerfile` e um script `start`. | André |
| Onde está o congestionamento? | Na saída da VNF3, limitada a 10 Mbit/s. As outras ligações são muito mais rápidas. | Diogo |
| Porque é que sem QoS o atraso é cerca de 110 ms? | A fila tem 100 pacotes: 100 × 1500 bytes a 10 Mbit/s são 120 ms a esvaziar, mais os 5 ms do núcleo. | Diogo |
| Como medem o atraso num sentido sem sincronizar relógios? | Emissor e recetor estão na mesma máquina e leem o mesmo relógio monotónico. Numa rede real seria preciso GPS ou PTP. | Diogo |
| Como medem o débito do TCP? | Com os bytes confirmados pelo recetor, lidos com `ss` no cliente, só enquanto os fluxos UDP estão presentes. É débito útil. | Diogo |
| O policiador de EF está a 200 kbit/s; porque passam 216 no teste? | O balde começa cheio (10 kB); num teste de 5 s essas fichas iniciais somam cerca de 16 kbit/s. | Diogo |
| A cadeia tem custo para o TCP? | No débito, não: 5,58 contra 5,60 Mbit/s. O custo está no atraso da classe best effort, que passa de 109 para 198 ms. | Francisco |
| Porque é que o MOS quase não muda só com carga TCP? | Com 110 ms e menos de 1% de perdas a chamada ainda é boa; o modelo E só penaliza muito acima de 177 ms. O MOS cai com perdas grandes. | Francisco |
| Porque variam tanto as perdas sem QoS? | Com uma fila única e descarte à cauda, quem perde depende do instante em que cada pacote chega à fila cheia. | Francisco |
| O QoS resolve problemas no núcleo? | Não. Retira o atraso da fila, mas o atraso e as perdas do núcleo acontecem depois da cadeia e afetam todos por igual. | Francisco |
| Quais são as limitações? | Emulação numa só máquina, tráfego sintético, classificação por portas, cadeia estática e MOS estimado. Cada VNF é um ponto único de falha. | Francisco |
| Usaram IA? | Sim, a UC permite e já o tínhamos dito ao professor. O que conta é sabermos explicar cada parte. | Todos |
