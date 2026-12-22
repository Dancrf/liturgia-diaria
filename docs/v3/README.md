# Liturgia Diária • V3

A V3 retorna a `data` e um array de `celebracoes`. Cada celebração tem suas próprias orações, antífonas e leituras.

[Estrutura da resposta](estrutura.md) · Propriedades, tipos de dados e campos opcionais.

## Consultas

```http
GET https://liturgia.up.railway.app/v3/
GET https://liturgia.up.railway.app/v3/02-04-2026
GET https://liturgia.up.railway.app/v3/?dia=16&mes=05&ano=2027
GET https://liturgia.up.railway.app/v3/?periodo=3
```

Sem parâmetros, a API retorna a liturgia de hoje pelo horário de Brasília. Para consultar outra data, use `DD`, `DD-MM` ou `DD-MM-AAAA` na URL ou informe os parâmetros abaixo.

| Parâmetro | Descrição |
| --- | --- |
| `dia` | Obrigatório na consulta por data. Aceita um ou dois algarismos. |
| `mes` | Mês com um ou dois algarismos. Se omitido, usa o mês atual. |
| `ano` | Ano com quatro algarismos. Se omitido, usa o ano atual. |
| `periodo` | Número inteiro positivo de dias a partir de hoje, limitado a sete. |

A consulta por período retorna um array, mesmo com `periodo=1`. Se houver uma data na consulta, ela tem prioridade sobre `periodo` e o retorno é um único objeto.

## Celebrações

Em alguns dias, o sacerdote pode optar pela liturgia do dia ou pela memória facultativa de um santo. Há também datas com Missas distintas, cada uma com suas próprias leituras e orações. Em ambos os casos, a API retorna cada celebração em um item do array `celebracoes`.

O campo `principal` permite que aplicações que exibem apenas uma liturgia por dia saibam qual apresentar por padrão. Uma única celebração recebe `true`. As demais recebem `false` e continuam disponíveis para consulta conforme a Missa escolhida pelo sacerdote.

### Exemplo de resposta: Quinta-feira Santa

A consulta de [2 de abril de 2026](https://liturgia.up.railway.app/v3/02-04-2026) retorna a Missa do Crisma e a Missa Vespertina da Ceia do Senhor. O trecho abaixo mostra os dados de identificação e o início da oração da coleta de cada Missa.

```json
{
  "data": "02/04/2026",
  "celebracoes": [
    {
      "id": "missa-do-crisma-5-feira-da-semana-santa",
      "liturgia": "Missa do Crisma - 5ª feira da Semana Santa",
      "cor": "Branco",
      "principal": false,
      "oracoes": {
        "coleta": "Ó Deus, que ungistes o vosso Filho único com o Espírito Santo…"
      }
    },
    {
      "id": "missa-vespertina-da-ceia-do-senhor-5-feira-da-semana-santa",
      "liturgia": "Missa Vespertina da Ceia do Senhor - 5ª feira da Semana Santa",
      "cor": "Branco",
      "principal": true,
      "oracoes": {
        "coleta": "Ó Pai, estamos reunidos para a santa Ceia…"
      }
    }
  ]
}
```

Neste exemplo, a Missa da Ceia do Senhor é a principal, embora apareça em segundo lugar. Por isso, a seleção deve considerar o valor de `principal` e não a posição no array. Para listar as duas Missas, use `liturgia` como nome e `id` como identificador.

<details>
<summary>Ver a resposta completa das duas Missas (02/04/2026)</summary>

```json
{
  "data": "02/04/2026",
  "celebracoes": [
    {
      "id": "missa-do-crisma-5-feira-da-semana-santa",
      "liturgia": "Missa do Crisma - 5ª feira da Semana Santa",
      "cor": "Branco",
      "principal": false,
      "oracoes": {
        "coleta": "Ó Deus, que ungistes o vosso Filho único com o Espírito Santo e o constituístes Cristo e Senhor, concedei que, participando da sua consagração, sejamos no mundo testemunhas da redenção que ele nos trouxe. Por nosso Senhor Jesus Cristo, vosso Filho, que é Deus, e conosco vive e reina, na unidade do Espírito Santo, por todos os séculos dos séculos.",
        "oferendas": "Nós vos pedimos, Senhor, que a força deste sacrifício apague a nossa antiga culpa, renove nossa vida e nos traga a salvação. Por Cristo, nosso Senhor.",
        "comunhao": "Nós vos suplicamos, Deus todo-poderoso, que, renovados pelos vossos sacramentos, possamos nos tornar o bom odor do Cristo. Ele, que vive e reina pelos séculos dos séculos.",
        "extras": []
      },
      "antifonas": {
        "entrada": "Jesus Cristo fez de nós um reino, sacerdotes para seu Deus e Pai, a ele a glória e poder, em eternidade. Amém. (Cf. Ap 1,6)",
        "comunhao": "Cantarei eternamente as misericórdias do Senhor; de geração em geração anunciarei a vossa verdade. (Cf. Sl 88,2)"
      },
      "leituras": [
        {
          "ordem": 1,
          "tipo": "leitura",
          "rotulo": "Primeira Leitura",
          "opcoes": [
            {
              "referencia": "Is 61,1-3a.6a.8b-9",
              "titulo": "Leitura do Livro do Profeta Isaias",
              "texto": "1O Espírito do Senhor Deus está sobre mim, porque o Senhor me ungiu; enviou-me para dar a boa-nova aos humildes, curar as feridas da alma, pregar a redenção para os cativos e a liberdade para os que estão presos; 2para proclamar o tempo da graça do Senhor e o dia da vingança do nosso Deus; para consolar todos os que choram, 3apara reservar e dar aos que sofrem por Sião uma coroa, em vez de cinza, o óleo da alegria, em vez da aflição. 6aVós sois os sacerdotes do Senhor, chamados ministros de nosso Deus. 8bEu os recompensarei por suas obras segundo a verdade, e farei com eles uma aliança perpétua. 9Sua descendência será conhecida entre as nações, e seus filhos se fixarão no meio dos povos; quem os vir há de reconhecê-los como descendentes abençoados por Deus."
            }
          ]
        },
        {
          "ordem": 2,
          "tipo": "salmo",
          "rotulo": "Salmo Responsorial",
          "opcoes": [
            {
              "referencia": "Sl 88(89)",
              "refrao": "Senhor, eu cantarei eternamente o vosso amor.",
              "texto": "— Encontrei e escolhi a Davi, meu servidor, * e o ungi, para ser rei, com meu óleo consagrado. Estará sempre com ele minha mão onipotente, * e meu braço poderoso há de ser a sua força.\n— Minha verdade e meu amor estarão sempre com ele, * sua força e seu poder por meu nome crescerão. Ele, então, me invocará: Ó Senhor, vós sois meu Pai, * sois meu Deus, sois meu Rochedo onde encontro a salvação!"
            }
          ]
        },
        {
          "ordem": 3,
          "tipo": "leitura",
          "rotulo": "Segunda Leitura",
          "opcoes": [
            {
              "referencia": "Ap 1,5-8",
              "titulo": "Leitura do Livro do Apocalipse de São João:",
              "texto": "A vós graça e paz 5da parte de Jesus Cristo, a testemunha fiel, o primeiro a ressuscitar dentre os mortos, o soberano dos reis da terra. A Jesus, que nos ama, que por seu sangue nos libertou dos nossos pecados 6e que fez de nós um reino, sacerdotes para seu Deus e Pai, a ele a glória e o poder, em eternidade. Amém. 7Olhai! Ele vem com as nuvens, e todos os olhos o verão – também aqueles que o traspassaram. Todas as tribos da terra baterão no peito por causa dele. Sim. Amém! 8“Eu sou o Alfa e o Ômega”, diz o Senhor Deus, “aquele que é, que era e que vem, o Todo-poderoso”"
            }
          ]
        },
        {
          "ordem": 4,
          "tipo": "aclamacao",
          "rotulo": "Aclamação ao Evangelho",
          "opcoes": [
            {
              "referencia": "Is 61,1 (Lc 4,18)",
              "refrao": "Louvor e honra a vós, Senhor Jesus.",
              "texto": "O Espírito do Senhor sobre mim fez a sua unção, enviou-me aos empobrecidos a fazer feliz proclamação!"
            }
          ]
        },
        {
          "ordem": 5,
          "tipo": "evangelho",
          "rotulo": "Evangelho",
          "opcoes": [
            {
              "referencia": "Lc 4,16-21",
              "titulo": "Proclamação do Evangelho de Jesus Cristo ✠ segundo Lucas",
              "texto": "Naquele tempo, 16veio Jesus à cidade de Nazaré, onde se tinha criado. Conforme seu costume, entrou na sinagoga no sábado e levantou-se para fazer a leitura. 17Deram-lhe o livro do profeta Isaías. Abrindo o livro, Jesus achou a passagem em que está escrito: 18“O Espírito do Senhor está sobre mim, porque ele me consagrou com a unção para anunciar a boa-nova aos pobres; enviou-me para proclamar a libertação aos cativos e aos cegos a recuperação da vista; para libertar os oprimidos 19e para proclamar um ano da graça do Senhor”. 20Depois fechou o livro, entregou-o ao ajudante e sentou-se. Todos os que estavam na sinagoga tinham os olhos fixos nele. 21Então começou a dizer-lhes: “Hoje se cumpriu esta passagem da Escritura que acabastes de ouvir”."
            }
          ]
        }
      ]
    },
    {
      "id": "missa-vespertina-da-ceia-do-senhor-5-feira-da-semana-santa",
      "liturgia": "Missa Vespertina da Ceia do Senhor - 5ª feira da Semana Santa",
      "cor": "Branco",
      "principal": true,
      "oracoes": {
        "coleta": "Ó Pai, estamos reunidos para a santa Ceia, na qual o vosso Filho Unigênito, ao entregar-se à morte, deu à sua Igreja um novo e eterno sacrifício, como banquete do seu amor. Concedei-nos, por mistério tão excelso, chegar à plenitude da caridade e da vida. Por nosso Senhor Jesus Cristo, vosso Filho, que é Deus, e convosco vive e reina, na unidade do Espírito Santo, por todos os séculos dos séculos.",
        "oferendas": "Concedei-nos, Senhor, a graça de participar dignamente destes santos mistérios, pois todas as vezes que celebramos o memorial do sacrifício do vosso Filho, realiza-se em nós a obra da redenção. Por Cristo, nosso Senhor.",
        "comunhao": "Ó Deus todo-poderoso, assim como hoje nos renovastes pela Ceia do vosso Filho, dai-nos ser eternamente saciados no banquete do seu reino. Por Cristo, nosso Senhor.",
        "extras": []
      },
      "antifonas": {
        "entrada": "Nós, porém, devemos gloriar-nos na cruz de nosso Senhor Jesus Cristo; nele está a salvação, nossa vida e ressurreição; por ele somos salvos e libertos. (Cf. Gl 6, 14)",
        "comunhao": "Isto é o meu Corpo entregue por vós. Este cálice é a nova aliança no meu sangue, diz o Senhor. Todas as vezes que dele beberdes fazei-o em memória de mim. (1Cor 11, 24. 25)"
      },
      "leituras": [
        {
          "ordem": 1,
          "tipo": "leitura",
          "rotulo": "Primeira Leitura",
          "opcoes": [
            {
              "referencia": "Ex 12, 1-8. 11-14",
              "titulo": "Leitura do Livro do Êxodo",
              "texto": "Naqueles dias, 1o Senhor disse a Moisés e a Aarão no Egito: 2“Este mês será para vós o começo dos meses; será o primeiro mês do ano. 3Falai a toda a comunidade dos filhos de Israel, dizendo: ‘No décimo dia deste mês, cada um tome um cordeiro por família, um cordeiro para cada casa. 4Se a família não for bastante numerosa para comer um cordeiro, convidará também o vizinho mais próximo, de acordo com o número de pessoas. Deveis calcular o número de comensais, conforme o tamanho do cordeiro. 5O cordeiro será sem defeito, macho, de um ano. Podereis escolher tanto um cordeiro, como um cabrito: 6e devereis guardá-lo preso até ao dia catorze deste mês. Então toda a comunidade de Israel reunida o imolará ao cair da tarde. 7Tomareis um pouco do seu sangue e untareis os marcos e a travessa da porta, nas casas em que o comerdes. 8Comereis a carne nessa mesma noite, assada ao fogo, com pães ázimos e ervas amargas. 11Assim devereis comê-lo: com os rins cingidos, sandálias nos pés e cajado na mão. E comereis às pressas, pois é a Páscoa, isto é, a ‘Passagem’ do Senhor!,12E naquela noite passarei pela terra do Egito e ferirei na terra do Egito todos os primogênitos, desde os homens até os animais; e infligirei castigos contra todos os deuses do Egito, eu, o Senhor. 13O sangue servirá de sinal nas casas onde estiverdes. Ao ver o sangue, passarei adiante, e não vos atingirá a praga exterminadora, quando eu ferir a terra do Egito. 14Este dia será para vós uma festa memorável em honra do Senhor, que haveis de celebrar por todas as gerações, como instituição perpétua’”."
            }
          ]
        },
        {
          "ordem": 2,
          "tipo": "salmo",
          "rotulo": "Salmo Responsorial",
          "opcoes": [
            {
              "referencia": "Sl 115",
              "refrao": "O cálice por nós abençoado é a nossa comunhão com o sangue do Senhor.",
              "texto": "— Que poderei retribuir ao Senhor Deus por tudo aquilo que ele fez em meu favor? Elevo o cálice da minha salvação, invocando o nome santo do Senhor.\n— É sentida por demais pelo Senhor a morte de seus santos, seus amigos. Eis que sou o vosso servo, ó Senhor, mas me quebrastes os grilhões da escravidão!\n— Por isso oferto um sacrifício de louvor, invocando o nome santo do Senhor. Vou cumprir minhas promessas ao Senhor na presença de seu povo reunido."
            }
          ]
        },
        {
          "ordem": 3,
          "tipo": "leitura",
          "rotulo": "Segunda Leitura",
          "opcoes": [
            {
              "referencia": "1Cor 11, 23-26",
              "titulo": "Leitura da Primeira Carta de São Paulo aos Coríntios",
              "texto": "Irmãos: 23O que eu recebi do Senhor, foi isso que eu vos transmiti: Na noite em que foi entregue, o Senhor Jesus tomou o pão 24e, depois de dar graças, partiu-o e disse: “Isto é o meu corpo que é dado por vós. Fazei isto em minha memória”. 25Do mesmo modo, depois da ceia, tomou também o cálice e disse: “Este cálice é a nova aliança, em meu sangue. Todas as vezes que dele beberdes, fazei isto em minha memória”. 26Todas as vezes, de fato, que comerdes deste pão e beberdes deste cálice, estareis proclamando a morte do Senhor, até que ele venha."
            }
          ]
        },
        {
          "ordem": 4,
          "tipo": "aclamacao",
          "rotulo": "Aclamação ao Evangelho",
          "opcoes": [
            {
              "referencia": "Jo 13,34",
              "refrao": "Glória a vós, ó Cristo, Verbo de Deus.",
              "texto": "Eu vos dou este novo Mandamento, nova ordem agora vos dou, que, também, vos ameis uns aos outros, como eu vos amei, diz o Senhor."
            }
          ]
        },
        {
          "ordem": 5,
          "tipo": "evangelho",
          "rotulo": "Evangelho",
          "opcoes": [
            {
              "referencia": "Jo 13, 1-15",
              "titulo": "Proclamação do Evangelho de Jesus Cristo ✠ segundo João",
              "texto": "Era antes da festa da Páscoa. Jesus sabia que tinha chegado a sua hora de passar deste mundo para o Pai; tendo amado os seus que estavam no mundo, amou-os até o fim.\n2Estavam tomando a ceia. O diabo já tinha posto no coração de Judas, filho de Simão Iscariotes, o propósito de entregar Jesus. 3Jesus, sabendo que o Pai tinha colocado tudo em suas mãos e que de Deus tinha saído e para Deus voltava, 4levantou-se da mesa, tirou o manto, pegou uma toalha e amarrou-a na cintura. 5Derramou água numa bacia e começou a lavar os pés dos discípulos, enxugando-os com a toalha com que estava cingido. 6Chegou a vez de Simão Pedro. Pedro disse: “Senhor, tu me lavas os pés?” 7Respondeu Jesus: “Agora, não entendes o que estou fazendo; mais tarde compreenderás”.\n8Disse-lhe Pedro: “Tu nunca me lavarás os pés!” Mas Jesus respondeu: “Se eu não te lavar, não terás parte comigo”. 9Simão Pedro disse: “Senhor, então lava não somente os meus pés, mas também as mãos e a cabeça”.\n10Jesus respondeu: “Quem já se banhou não precisa lavar senão os pés, porque já está todo limpo. Também vós estais limpos, mas não todos”.\n11Jesus sabia quem o ia entregar; por isso disse: “Nem todos estais limpos”.\n12Depois de ter lavado os pés dos discípulos, Jesus vestiu o manto e sentou-se de novo. E disse aos discípulos: “Compreendeis o que acabo de fazer? 13Vós me chamais Mestre e Senhor, e dizeis bem, pois eu o sou. 14Portanto, se eu, o Senhor e Mestre, vos lavei os pés, também vós deveis lavar os pés uns dos outros. 15Dei-vos o exemplo, para que façais a mesma coisa que eu fiz”."
            }
          ]
        }
      ]
    }
  ]
}
```

</details>

## Leituras

O array `leituras` segue a ordem da Missa. Cada item contém `ordem`, `tipo`, `rotulo` e `opcoes`.

| `tipo` | Exemplos de `rotulo` |
| --- | --- |
| `leitura` | Primeira Leitura, Segunda Leitura, Epístola |
| `salmo` | Salmo Responsorial |
| `aclamacao` | Aclamação ao Evangelho |
| `evangelho` | Evangelho |
| `extra` | Proclamação da Páscoa, Sequência de Pentecostes |

### Propriedades de cada opção

O array `opcoes` contém pelo menos um objeto, e `texto` é o único campo obrigatório de cada opção. Na aclamação, `texto` traz o versículo, `refrao` traz a resposta e `referencia` pode ser `null` quando a fonte não indica uma passagem bíblica, como acontece em algumas solenidades que usam aclamações da tradição litúrgica da Igreja.

Em uma leitura do tipo `extra`, o nome do texto, como “Proclamação da Páscoa (Exulte)”, fica em `rotulo`, no mesmo nível de `opcoes`.

### Exemplo de leitura com mais de uma opção

Na [Vigília Pascal de 4 de abril de 2026](https://liturgia.up.railway.app/v3/04-04-2026), a Proclamação da Páscoa é o primeiro item de `leituras`. Por isso, a Primeira Leitura, do Livro do Gênesis, aparece com `ordem` igual a 2.

O array `opcoes` reúne as formas disponíveis para cada texto. A Proclamação tem uma única opção. Já a leitura do Gênesis pode ser proclamada na forma longa ou na forma breve, ambas na mesma posição da celebração.

O exemplo mostra os dois primeiros itens de `leituras`, com os textos abreviados.

```json
{
  "leituras": [
    {
      "ordem": 1,
      "tipo": "extra",
      "rotulo": "Proclamação da Páscoa (Exulte)",
      "opcoes": [
        {
          "texto": "Exulte o céu, e os anjos triunfantes, mensageiros de Deus, desçam cantando…"
        }
      ]
    },
    {
      "ordem": 2,
      "tipo": "leitura",
      "rotulo": "Primeira Leitura",
      "opcoes": [
        {
          "referencia": "Gn 1, 1-2, 2 (Forma longa)",
          "titulo": "Leitura do Livro do Gênesis",
          "texto": "No princípio Deus criou o céu e a terra.…"
        },
        {
          "referencia": "Gn 1, 1. 26-31a (Mais breve)",
          "titulo": "Leitura do Livro do Gênesis",
          "texto": "No princípio, Deus criou o céu e a terra.…"
        }
      ]
    }
  ]
}
```

<details>
<summary>Ver a Proclamação da Páscoa e as duas formas da Primeira Leitura na íntegra</summary>

```json
{
  "leituras": [
    {
      "ordem": 1,
      "tipo": "extra",
      "rotulo": "Proclamação da Páscoa (Exulte)",
      "opcoes": [
        {
          "texto": "Exulte o céu, e os anjos triunfantes, mensageiros de Deus, desçam cantando; façam soar trombetas fulgurantes, A vitória de um Rei anunciando.\nAlegre-se também a terra amiga, que meia há tantas luzes resplandece; e, vendo dissipar-se a treva antiga, ao som do eterno Rei brilha e se aquece.\nQue a Mãe Igreja alegre-se igualmente, erguendo as velas deste fogo novo, e escute, reboando de repente, o júbilo cantado pelo povo.\nE vós, que estais aqui, irmãos queridos, em torno desta chama reluzente, erguei os corações e, assim unidos, invoquemos o Deus onipotente.\nEle, que por seus dons nada reclama, quis que entre os seus levitas me encontrasse: para cantar a glória desta chama, de sua luz um raio me traspasse!\n\n– O Senhor esteja convosco.\n– Ele está no meio de nós.\n– Corações ao alto.\n– O nosso coração está em Deus.\n– Demos graças ao Senhor, nosso Deus.\n– É nosso dever e nossa salvação.\n\nSim, verdadeiramente é bom e justo Cantar o Pai de todo o coração, e celebrar seu filho Jesus Cristo, tornado para nós um novo Adão.\nFoi ele quem pagou do outro a culpa, quando por nós à morte se entregou: para pagar o antigo documento, na cruz todo o seu sangue derramou.\nPois eis agora a Páscoa, nossa festa, em que o real Cordeiro se imolou: marcando nossas portas, nossas almas, com seu divino sangue nos salvou.\nEsta é, Senhor, a noite em que do Egito retirastes os filhos de Israel, transpondo o Mar Vermelho a pé enxuto, rumo a terra onde correm leite e mel.\nÓ noite em que a coluna luminosa as trevas do pecado dissipou, e aos que creem no Cristo em toda a terra em novo povo eleito congregou!\nÓ noite em que Jesus rompeu o inferno, ao ressurgir da morte vencedor: de que nos valeria ter nascido, se não nos resgatasse em seu amor?\nÓ Deus, quão estupenda caridade vemos no vosso gesto fulgurar: Não hesitais em dar o próprio Filho, para a culpa dos servos resgatar.\nÓ pecado de Adão indispensável, pois Cristo o dissolve em seu amor; ó culpa tão feliz, que há merecido a graça de um tão grande Redentor!\nSó tu, noite feliz, soubeste a hora em que o Cristo da morte ressurgia; e é por isso que de ti foi escrito: A noite será luz para o meu dia! Pois esta noitlava todo o crime, liberta o pecador do seus grilhões; dissipa o ódio e dobra os poderosos, enche de luz e paz os corações.\nÓ noite de alegria verdadeira, que prostra o Faraó e ergue os Hebreus, que une de novo ao céu a terra inteira, pondo treva humana a luz de Deus.\nNa graça desta noite o vosso povo acende um sacrifício de louvor; acolhei, ó Pai Santo, o fogo novo: não perde, ao dividir-se, o seu fulgor.\nO círio que acendeu as nossas velas possa esta noite toda fulgurar; misture sua luz à das estrelas, cintile quando o dia despontar.\nQue ele possa agradar-vos como o Filho, que triunfou da morte e vence o mal: Deus, que a todos acende no seu brilho, e um dia voltará, sol triunfal.\nAS: Amém"
        }
      ]
    },
    {
      "ordem": 2,
      "tipo": "leitura",
      "rotulo": "Primeira Leitura",
      "opcoes": [
        {
          "referencia": "Gn 1, 1-2, 2 (Forma longa)",
          "titulo": "Leitura do Livro do Gênesis",
          "texto": "No princípio Deus criou o céu e a terra. 2A terra estava deserta e vazia, as trevas cobriam a face do abismo e o Espírito de Deus pairava sobre as águas. 3Deus disse: “Faça-se a luz!” E a luz se fez. 4Deus viu que a luz era boa e separou a luz das trevas. 5E à luz Deus chamou “dia” e às trevas, “noite”. Houve uma tarde e uma manhã: primeiro dia. 6Deus disse: “Faça-se um firmamento entre as águas, separando umas das outras”. 7E Deus fez o firmamento, e separou as águas que estavam embaixo das que estavam em cima do firmamento. E assim se fez. 8Ao firmamento Deus chamou “céu”. Houve uma tarde e uma manhã: segundo dia. 9Deus disse: “Juntem-se as águas que estão debaixo do céu num só lugar e apareça o solo enxuto!” E assim se fez. 10Ao solo enxuto Deus chamou “terra” e ao ajuntamento das águas, “mar”. E Deus viu que era bom. 11Deus disse: “A terra faça brotar vegetação e plantas que deem semente, e árvores frutíferas que deem fruto segundo a sua espécie, que tenham nele a sua semente sobre a terra”. E assim se fez. 12E a terra produziu vegetação e plantas que trazem semente segundo a sua espécie, e árvores que dão fruto tendo nele a semente da sua espécie. E Deus viu que era bom. 13Houve uma tarde e uma manhã: terceiro dia. 14Deus disse: “Façam-se luzeiros no firmamento do céu, para separar o dia da noite. Que sirvam de sinais para marcar as festas, os dias e os anos, 15e que resplandeçam no firmamento do céu e iluminem a terra”. E assim se fez. 16Deus fez os dois grandes luzeiros: o luzeiro maior para presidir o dia, e o luzeiro menor para presidir à noite, e as estrelas. 17Deus colocou-os no firmamento do céu para alumiar a terra, 18para presidir ao dia e à noite e separar a luz das trevas. E Deus viu que era bom. 19E houve uma tarde e uma manhã: quarto dia. 20Deus disse: “Fervilhem as águas de seres animados de vida e voem pássaros sobre a terra, debaixo do firmamento do céu”. 21Deus criou os grandes monstros marinhos e todos os seres vivos que nadam, em multidão, nas águas, segundo as suas espécies, e todas as aves, segundo as suas espécies. E Deus viu que era bom. 22E Deus os abençoou, dizendo: “Sede fecundos e multiplicai-vos e enchei as águas do mar, e que as aves se multipliquem sobre a terra”. 23Houve uma tarde e uma manhã: quinto dia. 24Deus disse: “Produza a terra seres vivos segundo as suas espécies, animais domésticos, répteis e animais selvagens, segundo as suas espécies”. E assim se fez. 25Deus fez os animais selvagens, segundo as suas espécies, os animais domésticos, segundo as suas espécies e todos os répteis do solo, segundo as suas espécies. E Deus viu que era bom. 26Deus disse: “Façamos o homem à nossa imagem e segundo a nossa semelhança, para que domine sobre os peixes do mar, sobre as aves do céu, sobre os animais de toda a terra, e sobre todos os répteis que rastejam sobre a terra”. 27E Deus criou o homem à sua imagem, à imagem de Deus ele o criou: homem e mulher os criou. 28E Deus os abençoou e lhes disse: “Sede fecundos e multiplicai-vos, enchei a terra e submetei-a! Dominai sobre os peixes do mar, sobre os pássaros do céu e sobre todos os animais que se movem sobre a terra”. 29E Deus disse: “Eis que vos entrego todas as plantas que dão semente sobre a terra, e todas as árvores que produzem fruto com sua semente, para vos servirem de alimento. 30E a todos os animais da terra, e a todas as aves do céu, e a tudo o que rasteja sobre a terra e que é animado de vida, eu dou todos os vegetais para alimento”. E assim se fez. 31E Deus viu tudo quanto havia feito, e eis que tudo era muito bom. Houve uma tarde e uma manhã: sexto dia. 2, 1E assim foram concluídos o céu e a terra com todo o seu exército. 2No sétimo dia, Deus considerou acabada toda a obra que tinha feito; e no sétimo dia descansou de toda a obra que fizera."
        },
        {
          "referencia": "Gn 1, 1. 26-31a (Mais breve)",
          "titulo": "Leitura do Livro do Gênesis",
          "texto": "No princípio, Deus criou o céu e a terra. 26Deus disse: “Façamos o homem à nossa imagem e segundo a nossa semelhança, para que domine sobre os peixes do mar, sobre as aves do céu, sobre os animais de toda a terra, e sobre todos os répteis que rastejam sobre a terra”. 27E Deus criou o homem à sua imagem, à imagem de Deus ele o criou: homem e mulher os criou. 28E Deus os abençoou e lhes disse: “Sede fecundos e multiplicai-vos, enchei a terra e submetei-a! Dominai sobre os peixes do mar, sobre os pássaros do céu e sobre todos os animais que se movem sobre a terra”. 29E Deus disse: “Eis que vos entrego todas as plantas que dão semente sobre a terra, e todas as árvores que produzem fruto com sua semente, para vos servirem de alimento. 30E a todos os animais da terra, e a todas as aves do céu, e a tudo o que rasteja sobre a terra e que é animado de vida, eu dou todos os vegetais para alimento”. E assim se fez. 31E Deus viu tudo quanto havia feito, e eis que tudo era muito bom. Houve uma tarde e uma manhã: sexto dia."
        }
      ]
    }
  ]
}
```
</details>

## Orações e antífonas

Em cada celebração, as orações ficam em `oracoes.coleta`, `oracoes.oferendas` e `oracoes.comunhao`. As antífonas ficam em `antifonas.entrada` e `antifonas.comunhao`.

### Exemplo de celebração com orações extras

Na [Vigília Pascal de 4 de abril de 2026](https://liturgia.up.railway.app/v3/04-04-2026), a bênção do fogo é o primeiro item do array `oracoes.extras`. O exemplo abrevia os demais campos e mostra apenas essa oração extra.

```json
{
  "oracoes": {
    "coleta": "Não há Oração da Coleta. …",
    "oferendas": "Acolhei, Senhor…",
    "comunhao": "Derramai em nós, Senhor, o Espírito do vosso amor…",
    "extras": [
      {
        "titulo": "Benção do fogo",
        "texto": "Ó Deus, que pelo vosso Filho trouxestes o clarão da vossa luz àqueles que creem, santificai ✠ este fogo novo. Concedei que a festa da Páscoa acenda em nós tal desejo do céu, que possamos chegar purificados à festa da luz eterna. Por Cristo, nosso Senhor."
      }
    ]
  }
}
```

## Erros de consulta

- **400** — Data ou período inválido.
- **404** — Nenhuma liturgia disponível para a data ou o período solicitado.

[Início](../../README.md) · [Swagger UI](https://liturgia.up.railway.app/docs)
