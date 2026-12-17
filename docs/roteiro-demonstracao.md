# Roteiro da demonstração ao professor

Uma pessoa mostra o funcionamento completo em cerca de 15 minutos, neste PC. Os passos estão pela ordem em que se fazem: para cada um, o comando a escrever, o que aparece e o que dizer.

- Os valores em "O que aparece" foram medidos neste PC, com esta sequência exata, a 17/12/2026. Variam um pouco de corrida para corrida.
- Os passos marcados *(opcional)* podem ser saltados se o tempo apertar.
- Os comandos a partir do passo 1 escrevem-se na consola `containernet>`, exceto onde se indica o browser.
- A sequência inteira, sem falar, demora cerca de 2 minutos e meio; o resto do tempo é explicação.

## Antes de entrar (15 minutos antes)

1. Ligar o PC à corrente e fechar aplicações pesadas. Com o processador ocupado, o atraso medido fica irregular.
2. Abrir o Windows Terminal (ou o PowerShell) e entrar na distribuição do trabalho:

   ```bash
   wsl -d qosi
   ```

   ```bash
   cd /mnt/c/Users/User/qosi
   ```

3. Correr os testes (cerca de 2 minutos). Tem de terminar com `26/26 verificações passaram`. Deixar este separador aberto: se o professor perguntar como sabem que cada VNF funciona, é esta a resposta.

   ```bash
   sudo make test
   ```

4. Arrancar a monitorização. Responde com os endereços do Prometheus e do Grafana.

   ```bash
   sudo make monitoring
   ```

5. No browser, abrir três separadores:
   - http://localhost:3000: o dashboard "QoSI TP3: cadeia de VNFs" (abre sem login), com o intervalo "Last 5 minutes";
   - http://localhost:9090/targets: a lista de VNFs do Prometheus (só mostra dados quando a topologia estiver a correr);
   - a pasta `C:\Users\User\qosi\results\full\figures` no Explorador, com `load.png`, `policing.png` e `flood.png`.
6. No terminal, abrir um separador novo (repetir o passo 2) e aumentar o tamanho da letra (Ctrl e +), para o professor conseguir ler.
7. Ter o vídeo `C:\Users\User\qosi\docs\video\demonstracao.mp4` à mão, como plano B.

## A demonstração

### 0. Abertura (30 s)

O que dizer: "Construímos um sistema de QoS DiffServ em que cada função de rede é uma VNF, um contentor Docker. Quatro VNFs em cadeia: o classificador marca o DSCP, a firewall bloqueia quem não está autorizado, a VNF3 policia e agenda as filas no gargalo de 10 Mbit/s, e o monitor conta o tráfego por classe. Vou mostrar primeiro a rede sem QoS e depois com a cadeia ativa."

### 1. Arrancar a topologia (1 min)

```bash
sudo make run PROFILE=baseline
```

O que aparece (cerca de 20 s): primeiro a lista das imagens Docker (já construídas, por isso é rápido), depois a criação dos nós (`h_voip`, `h_video`, `h_bulk`, `h_x`, os três servidores, `vnf1` a `vnf4` e `r1`), depois `*** perfil 'baseline'`, com cada VNF em `modo de passagem` e a VNF3 com `fila FIFO única a 10mbit`, e por fim a consola `containernet>`.

O que dizer: "O script lê o ficheiro de configuração `config/chain.yaml`, cria os contentores, liga-os pela ordem da cadeia e configura cada VNF. Com o perfil `baseline`, as VNFs estão em modo de passagem: é a rede sem QoS, com uma única fila no gargalo."

### 2. A cadeia de serviço (40 s)

```
h_voip traceroute -n 10.0.2.11
```

O que aparece: seis saltos. 10.0.1.1, 10.0.10.2, 10.0.11.2 e 10.0.12.2 são as quatro VNFs; 10.0.13.2 é o router do núcleo `r1`; 10.0.2.11 é o servidor de VoIP. Os saltos 5 e 6 têm cerca de 10 e 20 ms por causa do atraso do núcleo.

O que dizer: "Cada VNF é um salto IP, e todo o tráfego dos clientes é obrigado a atravessar a cadeia por esta ordem."

### 3. A rede sem QoS (1 min)

```
traffic 20
```

O que aparece (20 s depois):

| Fluxo | Valor medido |
|---|---|
| VoIP | atraso p95 cerca de 110 ms, perdas cerca de 0,6% |
| Vídeo | atraso p95 cerca de 109 ms, perdas cerca de 0,4% |
| TCP | cerca de 5,66 Mbit/s |

O que dizer, enquanto corre: "Isto gera 20 segundos de uma chamada VoIP de 80 kbit/s, vídeo a 4 Mbit/s e quatro downloads TCP. O nosso gerador põe em cada pacote um número de sequência e o instante de envio; o recetor calcula o atraso, a variação e as perdas."

O que dizer, no resultado: "O TCP enche a única fila do gargalo e todos esperam o mesmo. A voz tem 110 ms de atraso, acima dos 100 ms que a Y.1541 recomenda."

### 4. Ligar a cadeia completa (30 s)

```
profile full
```

O que aparece: uma linha por VNF:
- `vnf1: classifier: ativo (UDP 5004 -> EF, UDP 5006 -> AF31, resto -> BE)`
- `vnf2: firewall: ativa (clientes autorizados: 10.0.1.11, 10.0.1.12, 10.0.1.13)`
- `vnf3: qos: agendamento HTB ativo (EF 1mbit prioritário; AF31 5mbit; BE 4mbit; total 10mbit)` e `policiamento ativo (EF 200kbit; AF31 5mbit)`
- `vnf4: monitor: ativo`

O que dizer: "A topologia é a mesma; só mudou a configuração de cada VNF. É a vantagem de as funções serem software."

### 5. A rede com QoS (1 min)

```
traffic 20
```

O que aparece:

| Fluxo | Valor medido |
|---|---|
| VoIP | atraso p95 cerca de 5,3 ms, perdas 0% |
| Vídeo | atraso p95 cerca de 5,2 ms, perdas 0% |
| TCP | cerca de 5,61 Mbit/s |

O que dizer: "O mesmo tráfego. A voz desce de 110 para 5 ms, que é só o atraso do núcleo, e deixa de haver perdas. E o TCP continua com o mesmo débito: o que a voz e o vídeo ganharam não foi tirado ao TCP."

### 6. Classificação (1 min)

```
vnf1 nft list counters
```

O que aparece: os contadores do classificador: `voip` com 1005 pacotes, `video` com 8005 e `other` com cerca de 16 900.

```
vnf4 nft list counters
```

O que aparece: os contadores do monitor, no fim da cadeia: `class_ef` com 1005 pacotes, `class_af31` com 8005 e `class_be` com cerca de 12 450.

O que dizer: "A VNF1 marca o DSCP: EF para a voz, AF31 para o vídeo, zero para o resto. A VNF4 já não olha para portas, só para a marca. Os números batem certo: a marcação feita à entrada chegou ao fim da cadeia." Se perguntarem porque `other` é maior do que `class_be`: a VNF1 conta também o tráfego de volta (os ACK do TCP); a VNF4 só conta o sentido dos clientes para os servidores.

### 7. Controlo de acesso (1 min)

```
h_x ping -c 2 -W 1 10.0.2.11
```

O que aparece: `2 packets transmitted, 0 received, 100% packet loss`.

```
h_voip ping -c 2 10.0.2.11
```

O que aparece: duas respostas com cerca de 10 ms e `0% packet loss`.

```
vnf2 nft list counter ip firewall dropped
```

O que aparece: `packets 2 bytes 168`, os dois pings do `h_x`.

O que dizer: "A firewall tem política default-deny: só passam os clientes e as portas da lista. O `h_x` não está na lista, e cada pacote descartado fica contado."

### 8. Policiamento, com o Grafana (2 min)

```
traffic 20 stress
```

Logo a seguir, mudar para o separador do Grafana enquanto o tráfego corre.

O que dizer: "Agora o vídeo envia 6 Mbit/s, acima dos 5 contratados, e o `h_x` tenta enviar 2 Mbit/s."

O que aparece no Grafana (painéis a atualizar de segundo a segundo):
- "Descartes do policiador": cerca de 100 pacotes por segundo na classe AF31 (o excesso do vídeo) e nenhum em EF;
- "Firewall": cerca de 200 pacotes por segundo em `dropped` (o tráfego do `h_x`);
- "Débito à saída da cadeia": a classe AF31 presa nos 5 Mbit/s.

Voltar ao terminal. O que aparece:

| Fluxo | Valor medido |
|---|---|
| VoIP | atraso p95 cerca de 5,3 ms, perdas 0% |
| Vídeo | 5,04 Mbit/s recebidos, perdas cerca de 16% |
| TCP | cerca de 4,6 Mbit/s |
| `h_x` | 4000 pacotes enviados, 0 entregues |

O que dizer: "O policiador descarta o excesso de quem não cumpre o contrato, e só esse. A voz continua nos 5 ms e o tráfego não autorizado não passa."

### 9. Os policiadores da VNF3 (1 min)

```
vnf3 tc -s filter show dev vnf3-in parent ffff:
```

O que aparece: dois filtros. O primeiro tem `police ... rate 200Kbit burst 10Kb` e `dropped 0`: é o de EF, a voz. O segundo tem `police ... rate 5Mbit burst 100Kb` e cerca de `dropped 1919`: é o de AF31, o vídeo.

O que dizer: "São token buckets à entrada da VNF3, um por classe. O balde enche ao débito contratado e cada pacote gasta fichas; sem fichas, o pacote é descartado. O tamanho do balde é a rajada tolerada."

### 10. O agendamento da VNF3 (1 min)

```
vnf3 tc -s class show dev vnf3-out
```

O que aparece: quatro classes HTB.
- `1:1`: a raiz, `rate 10Mbit`, que é o gargalo.
- `1:10`: EF, com `prio 0` e `rate 1Mbit ceil 1Mbit`, sem descartes.
- `1:20`: AF31, com `rate 5Mbit ceil 10Mbit`.
- `1:30`: BE, com `rate 4Mbit ceil 10Mbit` e cerca de 200 descartes (é o TCP, que se ajusta às perdas).

O que dizer: "À saída, que é o gargalo, o HTB divide os 10 Mbit/s em três classes. A voz é servida primeiro, mas está limitada a 1 Mbit/s para nunca deixar as outras sem serviço. O vídeo tem 5 garantidos e o best effort 4; o que sobra é emprestado."

### 11. Os mecanismos completam-se *(opcional, 1 min 30 s)*

```
profile policeonly
```

```
traffic 20 stress
```

O que aparece: o perfil só com classificação e policiamento (firewall em passagem, `sem agendamento (fila FIFO única)`). No resultado:

| Fluxo | Valor medido |
|---|---|
| VoIP | atraso p95 cerca de 107 ms, perdas cerca de 1,8% |
| Vídeo | 4,98 Mbit/s, perdas cerca de 17% |
| TCP | cerca de 2,8 Mbit/s |
| `h_x` | 3961 de 4000 pacotes entregues |

O que dizer: "Só com policiamento, o vídeo continua limitado aos 5 Mbit/s, mas a fila volta a ser única e a voz volta aos 107 ms. E sem a firewall o `h_x` passa e tira débito ao TCP. Cada mecanismo resolve uma coisa diferente: são precisos todos."

Voltar à cadeia completa:

```
profile full
```

### 12. Monitorização (40 s)

No browser, separador http://localhost:9090/targets.

O que aparece: quatro alvos `172.17.0.9:9100` a `172.17.0.12:9100`, um por VNF (`vnf1` a `vnf4`), todos `UP`.

O que dizer: "Cada VNF tem um pequeno exportador em Python que publica os contadores do nftables e as estatísticas das filas do tc numa rede de gestão à parte. O Prometheus recolhe-os de segundo a segundo e o Grafana desenha-os, como vimos no passo 8."

### 13. Sair (20 s)

```
exit
```

O que aparece: `*** Stopping ...` e, no fim, `*** Done`. Todos os contentores são removidos.

### 14. Resultados da campanha (2 min)

No Explorador, abrir `load.png`, depois `policing.png` e `flood.png`.

O que dizer: "O que mostrei foram corridas de 20 segundos. Para os resultados do relatório, uma campanha automática correu dez cenários: 420 corridas de 60 segundos, cinco repetições por ponto, com intervalos de confiança de 95%."

- `load.png`: "Com 1 a 8 downloads TCP, a voz fica nos 5 ms com QoS e nos 109 ms sem QoS. O TCP fica com 5,58 Mbit/s com a cadeia e 5,60 sem ela; o custo está no atraso da classe best effort, que passa de 109 para 198 ms."
- `policing.png`: "Com o vídeo a 12 Mbit/s e sem QoS, o TCP fica sem débito e a voz perde 38%. Com policiamento e agendamento, o vídeo é cortado nos 5 Mbit/s e o TCP mantém 4,6."
- `flood.png`: "Com 12 Mbit/s não autorizados, só a firewall protege o TCP: 5,6 Mbit/s com a cadeia completa."

### 15. Fecho (20 s)

O que dizer: "Em resumo: os cinco aspetos de QoS em quatro VNFs, numa cadeia configurável por um ficheiro. O agendamento garante o atraso, o policiamento a equidade e a firewall protege a classe sem garantias. A virtualização custa débito máximo (3,3 Gbit/s contra 9,2 em encaminhamento direto), o que é irrelevante numa ligação de 10 Mbit/s."

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| `docker: command not found` | Está aberta a distribuição errada: `exit` e depois `wsl -d qosi` |
| `permission denied` ao ligar ao Docker | Faltou o `sudo` antes do `make` |
| `make: *** No rule to make target` | Não está na pasta do repositório: `cd /mnt/c/Users/User/qosi` |
| A topologia não arranca ou fica presa | Ctrl+C ou `exit`; depois `sudo make clean` e voltar ao passo 1 |
| O Grafana não abre | `sudo make monitoring` de novo e recarregar a página |
| O Grafana abre sem dados | A topologia tem de estar a correr; confirmar o intervalo "Last 5 minutes" |
| Os atrasos estão muito irregulares | Fechar aplicações, confirmar a corrente e repetir o `traffic 20` |
| Não há tempo ou nada funciona | Mostrar o vídeo: a demonstração no terminal começa em 1:08 e o Grafana em 4:47 |
| O professor pede para correr os testes | Sair primeiro da topologia (`exit`) e depois `sudo make test` (cerca de 2 minutos) |

## Perguntas

As respostas às perguntas mais prováveis estão na secção 6 do [guia de demonstração](guia-demonstracao.md) e na tabela do fim do [guião da apresentação](guia-apresentacao.md).
