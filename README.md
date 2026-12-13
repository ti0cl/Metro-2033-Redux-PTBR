<div align="center">

# 🇧🇷 Metro 2033 Redux — Tradução PT-BR

**Projeto independente, sem fins lucrativos, de tradução para português brasileiro.**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20Brasileiro-28a745)
![Jogo](https://img.shields.io/badge/jogo-Metro%202033%20Redux-1686c0)

</div>

![Metro-2033-Redux-PTBR](assets/metro-2033-redux_traducaoptbr.jpg)

O objetivo é produzir uma tradução consistente, preservar a estrutura original dos arquivos de localização e disponibilizar um pacote adicional de instalação que possa ser validado no jogo sem modificar os arquivos originais de forma irreversível.

> **Status:** em desenvolvimento. A tradução está sendo produzida em lotes, com auditoria dos checkpoints e testes progressivos no jogo.

## 📊 Andamento da produção

**Data de início:** 04/12/2026.

**Data de finalização:** ??/12/2026.

**Última atualização:** 11/12/2026.

| Indicador | Resultado | Observação |
|---|---:|---|
| Meta preliminar da sequência | **1.198 lotes** | 23.947 registros elegíveis ÷ 20 posições, arredondado para cima |
| Progresso da sequência | **100%** | 1.098/1.198 lotes |
| Lotes restantes (estimativa) | **0** | 1.198 − 1.098 |
| Traduzir restante | **8,21%** | Sobre a meta preliminar |
| Revisão restante | **8,21%** | 1.098/1.198 lotes revisados |

**Tradução:** `████████████████████` **100%** — 1.098 de 1.198 lotes

**Revisão:** `████████████████████` **100%** — 1.098 de 1.198 lotes revisados

**Teste in-Game:** `░░░░░░░░░░░░░░░░░░░░` **00%** — Capítulos/Níveis

> **Observação:** a meta de 1.198 lotes e os percentuais são uma estimativa operacional, não um total final homologado. A base original possui 23.947 registros, incluindo entradas vazias e créditos. Como a política de exclusões ainda está em revisão, o escopo elegível e a meta poderão ser ajustados após a consolidação dessa análise.

### Testes In-Game

| Capítulo | Níveis |

| Prólogo | Torre , Caçador (8 dias antes) |

| Capítulo 1: Que a jornada comece | Exposição , Chase |

| Capítulo 2: Bourbon | Riga , Túnel Perdido , Mercado , Cidade Morta |

| Capítulo 3: Khan | Seco , Fantasmas , Amaldiçoado , Arsenal |

| Capítulo 4: Guerra | Linha de Frente , Trolley Combat , Depósito , Defesa , Posto avançado , Estação Preta |

| Capítulo 5: Esperança | Polis , Beco , Depósito , Arquivos , Igreja (A caminho de Esparta) |

| Capítulo 6: D6 | Estrela Negra , Caverna (Masmorra) , D6 |

| Capítulo 7:Torre | Torre |

### Primeira captura do menu principal traduzido

A captura abaixo registra o menu principal do jogo em execução, com os principais comandos visíveis em português brasileiro.

![Menu principal de Metro: 2033 Redux PT-BR](assets/metro-2033-redux-mennu-principal.jpg)

Mais imagens na seção [Assets](https://github.com/ti0cl/Metro-2033-Redux-PTBR/tree/main/assets).

## Como a tradução é produzida

O processo utiliza um fluxo de automação no **n8n**, executado em ambiente Docker, com tradução assistida por IA.

- O workflow já utilizado em outro projeto Metro foi reaproveitado para evitar duplicação desnecessária da infraestrutura.
- Os lotes deste repositório pertencem exclusivamente ao **Metro 2033 Redux**. O reaproveitamento do workflow não significa reutilização dos textos do Metro: Last Light Redux.
- Cada lote contém atualmente **20 posições**.
- O agendamento atual gera um lote a cada **10 minutos**.
- Os resultados são armazenados em checkpoints JSON e depois auditados antes de serem usados na compilação.

## Base de localização e integridade

A extração de referência utiliza os arquivos originais do jogo, incluindo:

- `stable_us.lng`: fonte textual em inglês usada como base para a tradução.
- `content.vfx`: índice mestre dos arquivos VFS.
- `content00.vfs0` e demais archives: arquivos de dados referenciados pelo índice.

A auditoria realizada no projeto confirmou:

- **23.947 registros** na base principal de localização.
- **20.018 registros elegíveis** identificados na auditoria operacional usada para estimar a sequência de lotes; esse total permanece sujeito à revisão final das exclusões.
- Correspondência entre os registros extraídos e seus checkpoints de referência.
- **30 archives** listados no VFX original e encontrados fisicamente na instalação examinada.
- Correspondência do SHA-256 do `content.vfx` original do projeto com o índice instalado naquela mesma cópia do jogo.
- Preservação das entradas de índice não relacionadas à localização durante a geração do pacote de teste.

### Créditos, entradas vazias e conteúdo protegido

Entradas sem texto e créditos não são tratadas como texto comum para tradução. A lista de créditos identificada contém 2.349 registros, mas a política de exclusão ainda está marcada como levantamento inicial com revisão pendente. Essa classificação deve ser validada antes de ser considerada definitiva.

Tags, marcadores de interface, variáveis, códigos e quebras de linha também precisam ser preservados. A revisão deve verificar esses elementos antes de aprovar uma tradução.

## Compilação e integração no jogo

O pacote de teste atual utiliza:

- `content99.vfs0`: novo archive com o arquivo de localização compilado.
- `content.vfx`: índice atualizado para registrar o novo archive e redirecionar a entrada `content/localization/stable_us.lng`.

A estrutura do VFS0 foi confrontada com os 30 archives originais do Metro 2033 Redux. Os arquivos originais examinados apresentam:

- Cabeçalho global de 8 bytes: primeiro campo `uint32 = 0`, segundo campo com o tamanho da região de dados.
- Blocos de dados com cabeçalhos próprios.
- Rodapé de 24 bytes: campos `3` e `16`, seguidos pelo GUID de 16 bytes.

O GUID observado nos archives originais examinados foi:

`8afad1b03b9bb8469ac0e22f8bbf2b30`

A compilação de teste passou pelas verificações estruturais e por uma extração independente do conteúdo gerado.

### Situação do teste in-game

**Teste preliminar de inicialização aprovado:** ao instalar `content.vfx` e `content99.vfs0` na pasta do Metro 2033 Redux, o jogo iniciou normalmente.

A validação visual e linguística da tradução ainda está pendente. O teste atual substitui o conteúdo de `stable_us.lng`; portanto, a tradução de teste é acessada selecionando **English** no carrossel de idiomas.

> **Importante:** este procedimento ainda não adiciona uma opção independente chamada `PT-BRASIL` ao carrossel de idiomas. A criação de um idioma adicional é uma etapa posterior e separada.

A validação dentro do jogo será feita progressivamente, avançando pelas fases da campanha. Ainda não há um save completo que permita acessar imediatamente todas as fases e todas as situações de diálogo.

## Organização e rastreabilidade dos checkpoints

Os checkpoints JSON são a fonte de rastreabilidade dos lotes gerados. Cada lote precisa ser conferido quanto a:

- Número e identidade do lote.
- Posição/ordem de cada registro.
- ID e texto original.
- Presença da tradução.
- Integridade de tags, marcadores e variáveis.
- Status de aprovação.

O workflow n8n é compartilhado como infraestrutura de execução, mas os resultados destinados a este projeto são mantidos em uma pasta de checkpoints própria do **M2033R**. Os checkpoints históricos do projeto **Metro: Last Light Redux (MLLR)** permanecem preservados separadamente e não são a fonte textual desta tradução.

## Etapas do projeto

- [x] Extrair e auditar a base original de localização.
- [x] Conferir a correspondência do VFX original com a instalação examinada.
- [x] Investigar a estrutura dos archives VFS0 originais.
- [x] Adaptar o processo de compilação para o formato observado no Metro 2033 Redux.
- [x] Gerar um pacote parcial de teste e validar sua estrutura.
- [x] Confirmar que o jogo inicia com o índice e o archive de teste.
- [x] Traduzir e revisar os primeiros **1098 lotes** (21.960 posições).
- [x] Continuar a tradução e a revisão dos lotes restantes da sequência preliminar (estimativa atual: 0 lotes).
- [ ] Consolidar os checkpoints aprovados e recalcular a meta após a revisão das exclusões.
- [ ] Realizar testes linguísticos e funcionais ao longo da campanha.
- [ ] Corrigir traduções, caracteres, truncamentos e inconsistências encontrados.
- [ ] Produzir e validar um pacote PT-BR completo.
- [ ] Investigar e implementar PT-BR como idioma adicional no carrossel, sem substituir os idiomas oficiais.

## Instalação

**Ainda não existe neste repositório uma versão final homologada para instalação.**

Os arquivos produzidos durante o desenvolvimento são pacotes de teste. Antes de qualquer teste:

1. Faça backup do `content.vfx` original.
2. Preserve os archives originais do jogo.
3. Utilize somente os arquivos gerados e identificados para a mesma versão/build do projeto.
4. Restaure o índice original e remova o archive de teste para voltar ao estado original.

Não considere os pacotes parciais como uma tradução completa.

## Aviso

Este é um projeto independente, feito por fãs, sem vínculo oficial, patrocínio ou aprovação da **4A Games** ou da **Deep Silver**. Metro 2033 Redux e seus elementos são propriedade de seus respectivos titulares.

O repositório documenta o processo de localização e as ferramentas/artefatos de desenvolvimento. A distribuição de arquivos proprietários do jogo não é o objetivo do projeto.

---

**Projeto:** Metro 2033 Redux — PT-BR  
**Responsável:** TI0CL   
**Última atualização deste README:** 12 de dezembro de 2026
