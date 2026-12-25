# Retro PC Central

Transformando um PC de mesa antigo numa central única, controlada do
sofá, para revisitar os jogos que marcaram minha infância e
adolescência.

A interface é o [Playnite](https://playnite.link/) com o tema Aniki
ReMake: abre direto em tela cheia, visual escuro e minimalista, jogo
selecionado em destaque sobre o fundo de gameplay, fileira de capas na
parte inferior e filtros por console navegáveis pelo controle. Por
trás da biblioteca, um emulador para cada sistema, cada um auditado e
ajustado para este hardware específico.

![Tela inicial](assets/01-home.png)

![Biblioteca com jogo em destaque](assets/02-library.png)

![Jogo rodando](assets/03-game-running.png)

## Hardware

Modesto e antigo de propósito — a parte interessante do projeto foi
extrair o melhor desempenho possível sem trocar nenhuma peça:

- Intel Core i7-8700 (2017, 6 núcleos / 12 threads)
- 40 GB de RAM
- NVIDIA GeForce RTX 2060 (6 GB)
- Monitor 1920x1080 a 60 Hz
- Controle de Xbox 360 com fio

O gargalo recorrente não é a placa de vídeo. Emulação pesada depende
de um núcleo só do processador traduzindo o console original em tempo
real, então a maioria das decisões abaixo é sobre folga de CPU,
engasgo de compilação de shaders e latência de apresentação — não
força gráfica bruta.

## Emuladores

| Sistema | Emulator | Notas |
|---|---|---|
| PlayStation | DuckStation | Vulkan, 4x internal resolution |
| PlayStation 2 | PCSX2 2.8.2 | Vulkan, 3x upscale, MTVU |
| PSP | PPSSPP 2.0.2 | Vulkan, 4x internal resolution |
| PlayStation 3 | RPCS3 | Vulkan, 720p x 150% = 1080p |
| PS Vita | Vita3K | Vulkan, 2x resolution |
| Xbox (original) | xemu | Custom launcher script, XISO cache |
| Xbox 360 | Xenia Canary | 2x draw resolution, async shaders |
| GameCube / Wii | Dolphin | Vulkan, 3x, hybrid ubershaders |
| Wii U | Cemu 2.6 | Vulkan, async shader compile |
| Nintendo 3DS | Azahar | OpenGL, 4x resolution |
| Nintendo DS | melonDS | OpenGL, 4x scale |
| Nintendo Switch | Ryujinx | Vulkan, docked 1080p |
| Dreamcast | Flycast | 4x internal resolution |
| Arcade | MAME | bgfx/Vulkan, low-latency |
| Multi-system | RetroArch 1.22.2 | Vulkan video driver |
| Point-and-click | ScummVM | OpenGL, aspect-correct |
| DOS | DOSBox Staging | OpenGL output, sharp shader |
| Amiga | WinUAE | Direct3D filter, autoscale |

## Decisões de desempenho

Uma auditoria completa em 25/12/2026 cobriu 19 emuladores: 11
ajustados, 6 já ótimos, 2 só auditados. Nenhum número de FPS é
afirmado sem medição; os valores documentados aqui são de
configuração, verificados por releitura de cada arquivo após a edição,
com backups datados ao lado de cada arquivo alterado.

Destaques:

- **Vulkan primeiro** onde ele é o caminho recomendado em NVIDIA
  (PCSX2, PPSSPP, Dolphin, RPCS3, Vita3K, Cemu, Ryujinx, RetroArch).
- **Resolução interna casada com 1080p**, não além: PCSX2 3x,
  PPSSPP 4x (1920x1088), RPCS3 720p x 150%, Vita3K 2x, Dolphin 3x.
  Supersampling além do painel custa GPU sem ganho visível.
- **Engasgo de shader como problema de primeira classe**: ubershaders
  híbridos com compilação antes de começar no Dolphin, compilação
  assíncrona em Cemu/RPCS3/Xenia/Azahar, caches de shader persistentes
  onde existem.
- **Sem hacks agressivos de velocidade no global**: sem EE cycle skip
  no PCSX2, sem run-ahead no RetroArch, sem frame skip no PPSSPP.
  Isso pertence a ajustes por jogo.
- **Latência**: RetroArch em Vulkan com áudio a 32 ms, MAME com
  `lowlatency = 1`, leitura tardia de input, waitable swapchains.
- **O bug real geralmente é o caminho**: vários emuladores nunca
  tinham sido abertos, ou a configuração vivia numa pasta que o
  emulador nunca lê (redirecionamento de pastas conhecidas, layouts
  portátil vs. instalado, pastas de gerenciador de pacotes que somem
  num upgrade). Achar o diretório real de configuração importou mais
  que qualquer ajuste isolado.

Detalhes por emulador: [docs/performance.md](docs/performance.md).
Falhas reais e correções: [docs/troubleshooting.md](docs/troubleshooting.md).

## O lançador do Xbox

Jogos de Xbox clássico arquivados como `.7z` (layout de pasta
HDD-ready) não são montados pelo xemu, que espera uma imagem de
disco. O `scripts/open-xbox.ps1` faz a ponte: na primeira abertura,
extrai o arquivo uma única vez, gera um XISO com o extract-xiso e
guarda num cache com teto de tamanho (80 GB por padrão, apagando
primeiro as imagens geradas mais antigas). Arquivos ISO/XISO abrem
direto. Os arquivos de origem nunca são movidos nem apagados.

Medido nesta máquina: primeira abertura de 11 s num título pequeno,
49 s num grande, cerca de um minuto num jogo típico; as seguintes
abrem direto do cache.

## Reproduza

Veja [docs/reproduce.md](docs/reproduce.md) para a montagem passo a
passo: interface, organização de pastas, escolha dos emuladores,
método de auditoria e ligação do lançador no Playnite.

Templates de configuração com os valores de desempenho documentados
ficam em [`config/`](config/). São exemplos para adaptar, não
arquivos prontos para colar: caminhos, seleção de BIOS e mapeamento
de controle são específicos de cada máquina.

## Aviso legal

Emulador é software legal. Pirataria é crime. Este projeto apenas
organiza, para uso pessoal e preservação, jogos e consoles que são
meus. Nada aqui substitui comprar o jogo original de quem o criou.

Este repositório **não contém** ROMs, ISOs, BIOS, chaves de
criptografia, firmware, saves, patches de tradução de terceiros nem
capas baixadas — só scripts meus, documentação, templates de
configuração e prints da minha própria instalação. Você precisa
fornecer seus próprios jogos e arquivos de sistema obtidos legalmente.

## Contexto

Escrevi sobre a montagem, incluindo como um assistente de IA
conectado ao meu PC via SSH ajudou a diagnosticar e corrigir a
maioria dos problemas: [post no LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7542238187704848385/)

## Licença

MIT — veja [LICENSE](LICENSE). A licença cobre apenas o código e a
documentação deste repositório, não qualquer emulador, tema ou jogo
de terceiros citado aqui.
