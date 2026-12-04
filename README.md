<div align="center">
    <a href="assets/banner.png"><img src="assets/banner.png" alt="Project Endir PT-BR — Eu sou Setsuna para PS Vita" width="900"></a>

[**Wolff's Store**](https://wolffsroom.github.io/WolffsRoomSite/) · [**Releases**](https://github.com/WolffsRoom/ProjectEndirPTBR/releases) · [**Reportar um problema**](https://github.com/WolffsRoom/ProjectEndirPTBR/issues) · [**Tradução original (PC)**](https://www.centraldetraducoes.net.br/2025/10/traducao-do-i-am-setsuna-pc.html)

# Project Endir PT-BR
*Uma história de neve e sacrifício. Agora em português, no PlayStation Vita.* <br>
*Port não oficial da tradução da **Central de Traduções** por **Wolff's Room**.*

<a href="https://github.com/WolffsRoom/ProjectEndirPTBR/releases"><img src="https://img.shields.io/github/downloads/WolffsRoom/ProjectEndirPTBR/total?style=for-the-badge&color=blue&logo=github" alt="Downloads"></a>
<a href="https://github.com/WolffsRoom/ProjectEndirPTBR/releases/latest"><img src="https://img.shields.io/github/v/release/WolffsRoom/ProjectEndirPTBR?style=for-the-badge&color=brightgreen&logo=github" alt="Última versão"></a>
<br>
<img src="https://img.shields.io/badge/IDIOMA-PT--BR-009c3b?style=for-the-badge" alt="Idioma: PT-BR">
<img src="https://img.shields.io/badge/JOGO-PCSG00756%20v1.00-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="PCSG00756 v1.00">
<img src="https://img.shields.io/badge/INSTALA%C3%87%C3%83O-rePatch-6f42c1?style=for-the-badge" alt="Instalação via rePatch">
<br>
<img src="https://img.shields.io/badge/BASE-SWITCH%20(M.I.L.)-e60012?style=for-the-badge&logo=nintendoswitch&logoColor=white" alt="Base: port Switch da M.I.L.">
<img src="https://img.shields.io/badge/PLATAFORMA-PS%20VITA-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="Plataforma: PS Vita">
<img src="https://img.shields.io/badge/ENGINE-UNITY%205-222222?style=for-the-badge&logo=unity&logoColor=white" alt="Unity 5">
<br>
</div>

---

## Conteúdo

[Sobre](#sobre-o-projeto) · [Detalhes](#detalhes) · [Capturas](#capturas-de-tela) · [Progresso](#progresso) · [O que foi feito](#o-que-foi-feito) · [Instalação](#instalação) · [Problemas conhecidos](#problemas-conhecidos) · [Ferramentas](#ferramentas-usadas) · [Créditos](#créditos) · [Aviso sobre IA](#aviso-sobre-ia)

## Sobre o projeto

**Project Endir PT-BR** é a versão em português brasileiro do **Project Endir**, que traz o jogo **I Am Setsuna** (*Ikenie to Yuki no Setsuna*, いけにえと雪のセツナ), lançado no PS Vita apenas em japonês, para o português brasileiro.

A tradução é um port do trabalho feito pela **[Central de Traduções](https://www.centraldetraducoes.net.br/2025/10/traducao-do-i-am-setsuna-pc.html)** (por **Brtraducoes** e **heraldino**) para a versão de PC. A base usada aqui foi o **[port dessa tradução para Nintendo Switch](https://www.centraldetraducoes.net.br/2025/12/traducao-do-i-am-setsuna-switch.html)**, feito pela **M.I.L. Traduções**.

O nome do projeto homenageia o **[patch em inglês do Vita](https://gbatemp.net/threads/ikenie-to-yuki-no-setsuna-i-am-setsuna-vita-localization-project.443941/)** (Ikenie to Yuki no Setsuna / I am Setsuna Vita Localization Project, de **Ignis00**), que levou o jogo japonês para o inglês e serviu de ponto de partida técnico: a DLL do patch em inglês continua sendo usada.

Nada da tradução foi refeito do zero. O trabalho deste projeto foi **adaptar** os textos, a fonte, as imagens e a interface da versão de Switch para os formatos, o layout e as limitações do jogo japonês de PS Vita.

## Detalhes

| | |
|---|---|
| **Jogo** | I Am Setsuna (いけにえと雪のセツナ) |
| **Lançamento (Vita, JP)** | 18 de fevereiro de 2016 |
| **Desenvolvedora** | Tokyo RPG Factory |
| **Publicadora** | Square Enix |
| **Tradução PT-BR** | Central de Traduções (Brtraducoes e heraldino) |
| **Port para Switch** | M.I.L. Traduções |
| **Port para PS Vita** | Wolff's Room |
| **Versão do jogo** | PCSG00756 (japonês) v1.00 |
| **Plataformas originais** | PlayStation Vita, PlayStation 4, Nintendo Switch e Microsoft Windows |
| **Formato do patch** | rePatch (`ux0:rePatch/PCSG00756/`) |
| **Senha do arquivo** | wolffsroom |
| **Ferramentas usadas** | Python (UnityPy, Pillow, NumPy, etcpak, texture2ddecoder, dnfile), psvpfstools, UABEA, AssetStudio, YACpkTool, UnPSARC e Vita3K |

## Capturas de tela

<table align="center">
<tr>
<td align="center"><a href="docs/screenshots/title-screen.png"><img src="docs/screenshots/title-screen.png" alt="Tela de título" width="300"></a><br><sub>Tela de título</sub></td>
<td align="center"><a href="docs/screenshots/village-dialogue.png"><img src="docs/screenshots/village-dialogue.png" alt="Diálogo na vila" width="300"></a><br><sub>Diálogo na vila</sub></td>
<td align="center"><a href="docs/screenshots/ship-dialogue.png"><img src="docs/screenshots/ship-dialogue.png" alt="Cena no navio" width="300"></a><br><sub>Cena no navio</sub></td>
</tr>
<tr>
<td align="center"><a href="docs/screenshots/battle-exp.png"><img src="docs/screenshots/battle-exp.png" alt="Fim de batalha" width="300"></a><br><sub>Fim de batalha</sub></td>
<td align="center"><a href="docs/screenshots/items-obtained.png"><img src="docs/screenshots/items-obtained.png" alt="Itens obtidos" width="300"></a><br><sub>Itens obtidos</sub></td>
<td align="center"><a href="docs/screenshots/talismans.png"><img src="docs/screenshots/talismans.png" alt="Equipar talismãs" width="300"></a><br><sub>Equipar talismãs</sub></td>
</tr>
</table>

<sub>Capturas feitas pelo PS Vita FAT. Resolução nativa de 960 × 544.</sub>

## Progresso

<div align="center">

| Total | Scripts | Ortografia | Gráficos | Cinemáticas | Testes |
|:---:|:---:|:---:|:---:|:---:|:---:|
| ![95%](https://geps.dev/progress/95) | ![100%](https://geps.dev/progress/100) | ![100%](https://geps.dev/progress/100) | ![90%](https://geps.dev/progress/90) | ![100%](https://geps.dev/progress/100) | ![80%](https://geps.dev/progress/80) |

</div>

> [!NOTE]
> **Gráficos:** os créditos finais continuam em inglês, como na versão de Switch, e algumas imagens de tutorial ainda não foram adaptadas.

## O que foi feito

### Textos

| Área | Adaptação |
|---|---|
| Conversão | Os ~32 mil textos da versão de Switch foram levados para as tabelas de mensagens do Vita (`parameter.cpk`), que têm outra estrutura: chaves, colunas de idioma, cenários, missões, mapas e enciclopédia. |
| Diálogos | Quebra de linha refeita pela largura real de cada letra da fonte do jogo, com páginas de no máximo 2 linhas e equilíbrio entre as linhas, sem palavras órfãs. |
| Descrições | Descrições de itens, técnicas e menus reajustadas para as caixas do Vita, com textos longos quebrados em 3 linhas quando necessário. |
| Enciclopédia | As *Crônicas da Neve* têm o texto quebrado por palavra (o jogo cortava no meio da palavra) e espaçamento entre linhas ajustado para tudo caber no painel. |
| Interface | Botões e plataforma corrigidos: "Pressione Start" no lugar de "Pressione (+)", L/R no lugar dos ícones de Switch que não existem no Vita, "Nív.", e Música/Efeitos/Vozes. |
| Créditos | Os créditos da abertura (cena da caminhada na neve) estavam gravados na própria interface e foram traduzidos: Direção Geral, Roteiro, Direção de Jogo, Direção de Som e Música, Música, Produção Executiva e Criado por. |
| Título | O rodapé da tela inicial ganhou os créditos da tradução e dos ports, em duas linhas centralizadas. |

### Fonte

A fonte bitmap do jogo (FOT-TelMinPro-D) não tinha acentos. Foram criados **50 caracteres acentuados** (á, à, â, ã, ç, é, ê, í, ó, ô, õ, ú, maiúsculas, º, ª…) a partir dos próprios traços e acentos da fonte, e eles foram inseridos no atlas e no mapa de caracteres do jogo.

<div align="center">
  <a href="docs/font/glyphs.png"><img src="docs/font/glyphs.png" alt="Caracteres acentuados criados para a fonte do jogo" width="820"></a>
  <br>
  <a href="docs/font/sample.png"><img src="docs/font/sample.png" alt="Amostra de texto em português na fonte do jogo" width="820"></a>
  <p><sub>Glifos gerados a partir da fonte original do PS Vita, renderizados com o atlas do patch.</sub></p>
</div>

### Gráficos

| Item | Adaptação |
|---|---|
| Logo da tela de título | O logo "Eu sou Setsuna." e o selo da Central de Traduções vieram do Switch. A textura passou para 1024 × 512, o selo ficou maior e as cores foram corrigidas. |
| Logo da abertura | Logo em português na cena de abertura, com o recorte do sprite refeito para não cortar a palavra. |
| Game Over | Texto "Game Over" traduzido. |
| Rótulos de status | "Efeito Bônus" e "Bônus de Fluxo" ganharam botões mais largos. "Equipado", "Experiência", "Inteligência", "Ataque/Defesa Física/Mágica" e outros foram ajustados para caber nos botões das janelas de equipamento, da loja e da enciclopédia. |

### Técnico

- O jogo usa Unity 5 no Vita. Os arquivos foram modificados **sem recompilar o jogo**:
  - Os objetos dentro dos `.assets` foram editados no lugar, preservando todo o resto byte a byte.
  - O `archive.psarc` foi refeito na mesma ordem do original japonês.
  - O `parameter.cpk` foi refeito com um gerador CRI próprio, que reproduz o original de forma idêntica.
- A DLL do patch em inglês foi mantida, já que no Vita o código do jogo é compilado AOT e não pode ser alterado com segurança. Só duas strings dela foram ajustadas.
- O patch é aplicado pelo **rePatch**. Nenhum arquivo do jogo original é sobrescrito.

## Instalação

### Requisitos

- PS Vita / PS TV desbloqueado (HENkaku / Ensō / h-encore).
- Plugins **NoNpDrm** e **rePatch** instalados.
- **I Am Setsuna** japonês: *Ikenie to Yuki no Setsuna*, **PCSG00756**, versão **1.00**.
- VitaShell ou FTP.

### Passo a passo

1. Baixe o patch em [Releases](https://github.com/WolffsRoom/ProjectEndirPTBR/releases) e extraia (senha: `wolffsroom`).
2. Copie a pasta `PCSG00756` para `ux0:rePatch/`. O resultado deve ser:

~~~text
ux0:rePatch/PCSG00756/
├── archive.psarc
└── Media/
    ├── Managed/Assembly-CSharp.dll
    └── StreamingAssets/PSVita/parameter.cpk
~~~

3. Se você já tinha o patch em inglês em `ux0:rePatch/PCSG00756/`, substitua os arquivos.
4. Reinicie o Vita (ou recarregue os plugins) e abra o jogo.

> [!TIP]
> **Vita3K:** copie os mesmos arquivos para a pasta do jogo instalado (`ux0/app/PCSG00756/`), substituindo os originais. Faça backup antes.

Não é necessário mexer em `ux0:data/`. Saves existentes continuam funcionando.

## Problemas conhecidos

- Os **créditos finais** estão em inglês, como na versão de Switch, que também não os traduziu.
- Algumas **imagens de tutorial** continuam com o texto original.
- Algumas descrições longas ficam justas na caixa de texto.
- Rótulos com duas palavras nas janelas de equipamento ("Ataque Físico" etc.) aparecem em duas linhas menores para caber nos botões.
- Validado no **Vita3K**. O teste completo em **PS Vita físico** ainda está pendente: relatos são bem-vindos.

### Reportando problemas

Abra uma [Issue](https://github.com/WolffsRoom/ProjectEndirPTBR/issues) com:
- uma captura ou vídeo curto;
- onde aconteceu (capítulo, menu ou cena);
- se foi no Vita físico ou no Vita3K.

## Ferramentas usadas

| Ferramenta | Uso |
|---|---|
| **Python** (UnityPy, Pillow, NumPy, etcpak, texture2ddecoder, dnfile) | Conversão de textos, quebra de linha, fonte, texturas, patch dos `.assets`, CPK e PSARC |
| **psvpfstools** (fork do Vita3K) | Decriptação do jogo para análise |
| **UABEA / AssetStudio** | Inspeção dos assets Unity |
| **YACpkTool / UnPSARC** | Extração do `parameter.cpk` e do `archive.psarc` |
| **Vita3K Enhanced** | Testes e capturas |

~~~text
Tradução PC (Central de Traduções)
          |
          v
Port Switch (M.I.L.) ──► textos, fonte e imagens em PT-BR
          |
          v
Conversão para o formato do Vita (PCSG00756 JP)
          |
          +-- parameter.cpk (textos, quebra de linha, páginas)
          +-- archive.psarc (fonte acentuada, logos, interface, créditos)
          +-- Assembly-CSharp.dll (patch EN)
          |
          v
rePatch ──► Vita3K / PS Vita
~~~

## Créditos

### Jogo original

- **Tokyo RPG Factory**: desenvolvimento de I Am Setsuna.
- **Square Enix**: publicação.

Apoie os criadores comprando o jogo original.

### Tradução para PT-BR (Central de Traduções)

- **Administração:** Brtraducoes
- **Tradução:** Brtraducoes e heraldino
- **Revisão:** Brtraducoes, Joapper e denis (M.I.L. Traduções)
- **Edição gráfica:** Brtraducoes, danramone, Joapper, eviltrainer e denis (M.I.L. Traduções)
- **Testes:** Brtraducoes e Joapper
- **Ferramentas:** Brtraducoes, Delutto e denis
- **Instalador (PC):** Brtraducoes e TyAgO-ExTrEmE
- **Logo em português:** eviltrainer

### Port para Nintendo Switch

- **[M.I.L. Traduções](https://www.centraldetraducoes.net.br/2025/12/traducao-do-i-am-setsuna-switch.html)**: port da tradução para o Switch, base desta versão.

### Patch em inglês do Vita

- **Ignis00** ([I am Setsuna Vita Localization Project](https://gbatemp.net/threads/ikenie-to-yuki-no-setsuna-i-am-setsuna-vita-localization-project.443941/)): patch em inglês da versão japonesa, cuja DLL é usada aqui.

### Port para PS Vita

- **Wolff's Room**: adaptação para o Vita, conversão de textos, fonte acentuada, gráficos, interface, testes e empacotamento.
- **Comunidade de homebrew do PS Vita**: ferramentas, documentação e suporte (NoNpDrm, rePatch, VitaShell, Vita3K, psvpfstools).

## Aviso sobre IA

**Claude (Anthropic)** foi usado como ferramenta de apoio no desenvolvimento deste port.

A IA contribuiu com análise de formatos (CPK, PSARC, assets Unity), escrita dos scripts de conversão e build, ajuste de quebra de linha e interface, geração de glifos acentuados, testes guiados no Vita3K, documentação e a arte de divulgação. **A tradução em si não foi gerada por IA:** ela é inteiramente da Central de Traduções. As decisões, a integração, os testes e a publicação são de responsabilidade de Wolff's Room. Problemas restantes estão documentados acima.

## Aviso legal

I Am Setsuna e seus personagens, arte, música, textos e demais conteúdos pertencem à Square Enix e à Tokyo RPG Factory. A tradução pertence à Central de Traduções.

Este é um projeto de fãs, independente e não oficial. Ele não é afiliado à Square Enix, à Tokyo RPG Factory, à Sony Interactive Entertainment nem à Unity, nem endossado por elas. O repositório não distribui o jogo: para usar o patch é necessário possuir o jogo original.

<div align="center">

---

</div>

<div align="center" style="background-color: #000000; border: 2px solid #ffffff; border-radius: 12px; padding: 20px; color: #ffffff;">

  <a href="https://wolffsroom.github.io/WolffsRoomSite/">
    <img src="https://github.com/user-attachments/assets/57c4ecdc-c759-41d9-9105-6c10487aad6b" alt="Wolff's Room" width="140">
  </a>

  <p>
    <b>Wolff's Room</b>
  </p>

</div>
