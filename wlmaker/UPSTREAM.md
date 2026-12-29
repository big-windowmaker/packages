# Patches do wlmaker e o upstream

O pacote `wlmaker` aplica 251 patches (247 do wlmaker e 4 do `libbase`) sobre o
commit `5576886` do [phkaeser/wlmaker](https://github.com/phkaeser/wlmaker).
Cada rebase custa uma rodada inteira, e uma mudança grande no upstream pode
nos prender a uma versão velha. A meta do
[plano da plataforma](https://github.com/big-windowmaker/.github/blob/main/docs/PLANO.md)
é tirar metade dos patches daqui em 3 meses, mandando ao upstream o que
serve para todo mundo.

Triagem de 2026-11-26, pelo assunto e pelos arquivos de cada patch. É uma
primeira leitura: antes de enviar, cada patch é rebaseado sobre o `main` do
upstream, compilado e testado sozinho.

## 1. Correções genéricas: enviar primeiro

Bugs e robustez que qualquer usuário do wlmaker tem.

| Patches | Assunto |
| --- | --- |
| 0003, 0004, 0024 | `lock_mgr`: novo bloqueio assume um abandonado; grabs e foco ao bloquear; vazamento no teste |
| 0025, 0026, 0034 | `wlclient`: ordem dos timers, espera pelo próximo timer, saída limpa no SIGTERM |
| 0033, 0045 | `dock`: sai quando o compositor some; não esgota os buffers de saída |
| 0037, 0158 | `toolkit`: foco do ponteiro só de uma posição conhecida; um clique mantém o ponteiro até soltar todos os botões |
| 0044, 0073, 0129 | `layer`: área útil recalculada; painéis de borda inteira primeiro; zonas exclusivas de todos os painéis |
| 0060 | `desktop`: destruir a última área de trabalho também quando ela é a atual |
| 0076 | `corner`: cantos inferiores trocados |
| 0085, 0147, 0253 | `popups`: dispensar popups com grab; menus do XWayland e `xdg_popup` no lugar certo; o menu de uma janela não passa por baixo do Dock |
| 0100, 0101, 0102 | renderização por pixman quando o GLES seria software; buffers dos menus |
| 0103 | `keyboard`: atalhos também pela tecla sem modificador de nível |
| 0150, 0151, 0154, 0155, 0156, 0166, 0238 | XWayland: diálogos do Steam, janela desenhada antes de ser associada (0238 vai junto com a 0150), saída primária, tela cheia pedida antes de mapear, surface destruída, ponteiro preso ao clique, restaurar |
| 0159 | `server`: ignora pedidos de ativação sem entrada do usuário (roubo de foco) |
| 0160, 0163, 0164, 0165 | `wlmaker`: limite de arquivos, sinais bloqueados em todas as threads, programas do Autostart sem zumbis, SIGTERM como Sair |
| 0161, 0162, 0168 | testes do refactor do layout, avisos do compilador, erros de protocolo no log |
| 0187 | `idle`: a contagem recomeça quando o último inibidor acaba (antes bloqueava na hora); o `ScreenLock.SettingsFile` (`LockAfter=`, relido por inotify) serve ao Big WindowMaker e pode ir junto ou ficar aqui |
| 0188 | `lock_mgr`: pula a atualização de um monitor que ainda não tem superfície de bloqueio (segfault ao voltar um monitor com a sessão bloqueada); vai ao upstream |
| 0189 | `xwl_surface`: um diálogo transitório antes de modal (GTK: GParted, "Nova partição") sai da janela-mãe antes de ganhar janela própria (BS_ASSERT em `container.c`, a sessão caía); vai ao upstream |
| 0190 | `workspace`: entrar/sair da tela cheia não desativa a janela (jogos SDL se minimizavam); tela cheia acima das outras só enquanto ativa (EWMH), na ordem entre si; vai ao upstream |
| 0204, 0205 | `tl_menu`: destrói os itens de área que o submenu troca (ficavam na memória), e só os troca quando as áreas mudam; vão ao upstream |
| 0211 | `toolkit`: um elemento escondido sob o ponteiro perde o foco dele (cliques perdidos ao sair de uma área de trabalho e voltar); vai ao upstream |
| 0225 | `desktop`: o bloqueio cancela o grab do ponteiro de um menu deixado aberto e o que um menu X11 toma durante o bloqueio (a tela de bloqueio recebia as teclas, mas não os cliques), sem cancelar o grab da própria tela de bloqueio; vai ao upstream |
| 0226 | `lock_mgr`: um novo bloqueio fecha os menus de clique direito abertos (depois de desbloquear, o menu raiz ficava aberto e o clique fora não o fechava); vai ao upstream |
| 0239 | `output`: o modo guardado usa os tempos do próprio monitor quando ele o anuncia (com o CVT calculado, um monitor HDMI religado ficava apagado); vai ao upstream |
| 0240 | `toplevel_tracker`: diz em que saída cada janela está (`output_enter` e `output_leave` do wlr-foreign-toplevel, da 0042), e a saída preferida de uma janela deixa de valer quando sai do layout (era usada depois de liberada); vai ao upstream com a 0042 |
| 0241 | `toolkit`: a janela livre fica na área útil (um painel que aparece ou cresce, a janela aberta, restaurada ou que cresce sozinha), e a organizada, no tamanho que recebeu; vai ao upstream |
| 0242 | `xdg_toplevel`: um tamanho pedido antes de o cliente responder ao anterior era descartado; só se espera por ele durante o redimensionamento interativo, e o último é enviado; vai ao upstream |
| 0256 | `input_observation`: diz a posição do ponteiro ao criar o observador (uma lupa aberta pelo teclado mostrava o canto da tela até ele se mover); vai ao upstream |
| libbase 0001, 0002 | `subprocess`: fecha os pipes de um processo terminado (close-on-exec); inicializa as saídas no teste |
| libbase 0003 | `plist`: string sem aspas só se for ASCII |

## 2. Protocolos e funcionalidades: conversar antes

Úteis fora do Big WindowMaker, mas são decisões de produto do upstream.

- **Protocolos:** 0001 (xdg-activation), 0002 (decoração KDE), 0006 (presentation-time), 0007 (single-pixel-buffer), 0008 (xdg-foreign), 0009 (ext-idle-notify), 0010 (gamma), 0011, 0012 (relative-pointer), 0013 (virtual pointer), 0014 (virtual keyboard), 0042, 0081 (foreign-toplevel), 0149 (pointer-constraints), 0197 (ext-workspace-v1: avisar as mudanças e aceitar a troca).
- **Paridade com o Window Maker:** 0019 (sombrear), 0020, 0021 (miniaturizar), 0062–0064 (submenus, rolagem de menus), 0075 (áreas de trabalho por número), 0077 (título justificado), 0078 (aceleração do ponteiro), 0079 (recarregar no SIGHUP), 0080, 0084, 0086, 0092, 0093 (efeitos e comportamento do Dock, gavetas), 0094 (arrastar e soltar), 0126, 0134, 0135, 0171, 0213, 0224 (menu raiz, submenu gerado a cada abertura, com o estilo atual do menu; as teclas de cada item, 0255), 0140 (Alt+Tab), 0246–0250 (diálogos modais, janelas secundárias do X11, jogos sem borda), 0174–0186, 0252 (Clip em grade; as janelas não ficam sob os ícones que não couberam na coluna).
- **Dockapps nativos:** 0028–0030, 0051, 0067–0071 (`wlmcalclock`, `wlmmixer`, preferências).

## 3. Específicos do Big WindowMaker: ficam aqui

- **Zonas e mosaico (wmake-zones):** 0104, 0106, 0107, 0109, 0113, 0117–0121, 0146, 0170, 0183; a faixa contínua, as áreas dinâmicas e a visão geral, 0191–0196 e 0198–0203, 0206–0208, 0210, 0214–0217, 0219–0223 (as partes do toolkit, 0191, 0192, 0193, 0195, 0200, 0209, 0214, 0219 e 0220, podem ir ao upstream com elas; a de 0214 que não ativa a área com a sessão bloqueada também vale sozinha).
- **Integração com a sessão do big-wm:** 0099, 0105, 0115, 0116, 0184 (`share/`), 0123, 0124, 0130, 0131, 0148 (dockapps do X11 pelo XWayland), 0132, 0212, 0218 (borda e forma dos dockapps), 0244 (o processo de um dockapp que não o informa), 0236, 0237 (dockapp já desenhado ou já mapeado quando é adotado; a leitura do tamanho em `surface.c` pode ir ao upstream sozinha), 0133 (Spectacle), 0145, 0173 (wlmdock), 0243 (a Central de DockApps acopla, move e retira dockapps), 0245 (os lugares guardados sem ordem), 0254 (o teclado virtual acoplado, reconhecido pelo nome `big-keyboard`, cobre os docks).
- **Tradução:** 0047, 0114, 0127.

Os demais (Dock, Clip, configuração, estado) dependem de patches dos grupos 2
e 3 e seguem com eles.

## Andamento

Os cinco primeiros foram rebaseados sobre o `main` do upstream (`5576886`), um commit por branch no fork (`upstream/*` em big-windowmaker/wlmaker), e compilados e testados juntos ali: `ctest` 26/26.


| Patch | Estado |
| --- | --- |
| 0025 | [phkaeser/wlmaker#575](https://github.com/phkaeser/wlmaker/pull/575) (2026-11-26): entrou no upstream (`01a41b8`); sai daqui no próximo `_commit` |
| 0003 | [phkaeser/wlmaker#576](https://github.com/phkaeser/wlmaker/pull/576) |
| 0037 | [phkaeser/wlmaker#577](https://github.com/phkaeser/wlmaker/pull/577) |
| 0044 | [phkaeser/wlmaker#578](https://github.com/phkaeser/wlmaker/pull/578): entrou no upstream (`97ce7a3`); sai daqui no próximo `_commit` |
| 0076 | [phkaeser/wlmaker#579](https://github.com/phkaeser/wlmaker/pull/579): entrou no upstream (`eb03a0e`); sai daqui no próximo `_commit` |
| 0158, 0085 | Prontos (2026-11-27): rebaseados sobre `5576886`, `ctest` 26/26, branches `upstream/pointer-grab-all-buttons` e `upstream/popup-grab-dismiss` no fork. O PR no upstream espera a primeira revisão dos cinco acima, para não acumular fila num projeto de um mantenedor só. |
| Demais do grupo 1 | Dependem de outros patches: rebasear um a um. |

Quando um patch entra no upstream, ele sai daqui no próximo
`_commit`.
