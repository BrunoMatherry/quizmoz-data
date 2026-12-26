# Nome Terra — base lusófona (CPLP) (`Nome_Terra_CPLP`)

Base de validação de respostas do **Nome Terra** (QuizMoz) alargada a todos os países de língua portuguesa:
Moçambique, Angola, Cabo Verde, São Tomé e Príncipe, Guiné-Bissau, Brasil e Portugal.

Parte da base `Nome_Terra_AO` (Moçambique + Angola, já com as exclusões aplicadas) e acrescenta
**2319 palavras novas**, sobretudo de Cabo Verde, São Tomé e Príncipe, Guiné-Bissau, Brasil e Portugal.

> Estado: preparado localmente para revisão. **Não foi enviado para o GitHub.**
> As bases `Nome_Terra_ab` (Moçambique) e `Nome_Terra_AO` (Angola) **não foram alteradas**.

## Estrutura (igual à `Nome_Terra_AO`)

```
Nome_Terra_CPLP/
  a.json … z.json      # 26 ficheiros, um por letra
```

Cada ficheiro é um objecto JSON com as mesmas 20 chaves, pela mesma ordem:
`Nome, País, Cidade, Cor, Animal, Alimento, Objeto, Profissão, Carro, Cantor, Marca, Filme, Ator, Novela, Personagem, Capital, Música, Roupa, Parte do Corpo, Instrumento`.
Formato igual ao da base de Angola: indentação de 2 espaços, UTF-8 com acentos, nova linha no fim.

O jogo normaliza as respostas (minúsculas → remove acentos com NFD → fica só `a-z0-9`).
Cada palavra está no ficheiro da sua primeira letra normalizada e não há duplicados depois da normalização
dentro de cada categoria. Mantém-se a grafia com acentos.

## Totais

| | Palavras |
|---|---|
| Base de partida (`Nome_Terra_AO`) | 14 228 |
| Palavras novas | 2 319 |
| **Total `Nome_Terra_CPLP`** | **16 547** |

## Contagens por categoria

| Categoria | Base AO | Novas | Total |
|---|---:|---:|---:|
| Nome | 2104 | 128 | 2232 |
| País | 303 | 0 | 303 |
| Cidade | 1724 | 494 | 2218 |
| Cor | 365 | 0 | 365 |
| Animal | 715 | 66 | 781 |
| Alimento | 863 | 180 | 1043 |
| Objeto | 792 | 31 | 823 |
| Profissão | 742 | 16 | 758 |
| Carro | 557 | 24 | 581 |
| Cantor | 1243 | 310 | 1553 |
| Marca | 643 | 165 | 808 |
| Filme | 609 | 127 | 736 |
| Ator | 839 | 307 | 1146 |
| Novela | 308 | 194 | 502 |
| Personagem | 645 | 76 | 721 |
| Capital | 318 | 28 | 346 |
| Música | 462 | 140 | 602 |
| Roupa | 338 | 13 | 351 |
| Parte do Corpo | 306 | 0 | 306 |
| Instrumento | 352 | 20 | 372 |
| **Total** | **14 228** | **2 319** | **16 547** |

País, Cor e Parte do Corpo não receberam palavras novas: as cores e as partes do corpo já estavam cobertas,
e não se acrescentaram países (para não repetir o caso de regiões tratadas como país).

## Palavras novas por país de origem

| País | Novas |
|---|---:|
| Brasil | 1173 |
| Portugal | 751 |
| Cabo Verde | 204 |
| Guiné-Bissau | 122 |
| São Tomé e Príncipe | 67 |
| Moçambique | 2 |
| Angola | 0 |
| **Total** | **2319** |

O país indica a origem cultural da palavra, não uma exclusividade. Angola e Moçambique já vinham da base de partida;
só entraram duas marcas moçambicanas que faltavam (Linhas Aéreas de Moçambique e Rádio Moçambique).

## O que entrou

- **Cidades e capitais:** cidades, vilas, concelhos e ilhas de Cabo Verde (Mindelo, Praia, Assomada, São Vicente, Sal, Fogo…),
  São Tomé e Príncipe (Neves, Santana, Guadalupe, Trindade…) e Guiné-Bissau (Bafatá, Gabu, Cacheu, Bolama, Bubaque…),
  mais municípios brasileiros e portugueses que faltavam. Em Capital entraram capitais de estado brasileiras (Belém, São Luís, Natal),
  capitais de distrito portuguesas (Santarém, Portalegre, Bragança) e capitais de ilha/distrito/região de CV, STP e GB.
  As capitais nacionais (Praia, São Tomé, Bissau, Brasília, Lisboa, Luanda, Maputo) já estavam na base.
- **Alimentos:** cachupa, grogue, caldo de mancarra, pratos de STP e GB, doces e pratos brasileiros e portugueses (francesinha, etc.).
- **Cantores:** músicos de CV, STP e GB (Ildo Lobo, Bana, Tcheka, Nancy Vieira, Cobiana Djazz…), brasileiros e portugueses (Carminho, David Carreira…).
- **Novelas, atores, filmes, personagens:** telenovelas brasileiras e portuguesas, atores e apresentadores, filmes lusófonos,
  personagens da Turma da Mônica, do Sítio do Picapau Amarelo, do folclore brasileiro e do Tchiloli.
- **Música:** títulos de canções e géneros (morna, coladeira, funaná, fado, samba, gumbé…).
- **Instrumentos, roupa, marcas, carros, animais, objetos, profissões e nomes próprios** dos mesmos países.

## Verificação

Cada palavra nova foi confirmada numa fonte pública, registada em `novas_palavras.csv` e resumida em `fontes.csv`:
- página da Wikipédia (título directo ou título desambiguado, ex.: `Bana (cantor)`, `Praia (Cabo Verde)`);
- listas e categorias da Wikipédia (telenovelas portuguesas e brasileiras, cidades);
- Wikcionário, para confirmar que um nome é um nome próprio;
- cópias locais de páginas da Wikipédia sobre Cabo Verde, São Tomé e Príncipe e Guiné-Bissau, para pratos, músicos e tradições sem página própria.

Palavras que já existiam na base de Angola (comparação pela forma normalizada) não foram repetidas.
Candidatas que não foi possível confirmar ficaram de fora e estão em `excluidas.csv`.

## Exclusões

Foi reaplicada a mesma lista de 15 exclusões da base de Angola (`excluidas_da_base_mz.csv`).
Nenhuma dessas palavras estava na base de partida, por isso nada foi retirado da base existente.

Nas palavras novas não entraram políticos, partidos nem figuras políticas, nem conteúdo íntimo, insultos ou conteúdo sexual.
Ficou de fora, por exemplo, "Grândola, Vila Morena" (canção associada à Revolução de 25 de Abril).
Também ficaram de fora candidatas com sentido errado (ex.: "Gisela" como cantora espanhola, "Porto" como seguradora brasileira)
e grafias repetidas ("Parati", grafia antiga de Paraty).

## Ficheiros

| Ficheiro | Conteúdo |
|---|---|
| `Nome_Terra_CPLP/a.json` … `z.json` | base final |
| `novas_palavras.csv` | palavra, categoria, letra, país, fonte |
| `fontes.csv` | fontes usadas e número de palavras novas |
| `excluidas.csv` | exclusões reaplicadas e candidatas novas não incluídas, com o motivo |
| `ferramentas/` | scripts de construção e validação |
