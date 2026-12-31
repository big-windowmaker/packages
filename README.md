<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/main/themes/logo/big-wm.svg" width="110" alt="Logo do Big WindowMaker">
</p>

<h1 align="center">Big WindowMaker — pacotes</h1>

<p align="center">
  <b>As receitas (PKGBUILDs) do Window Maker, do wlmaker, dos dockapps, da tela de login e dos temas do Big WindowMaker.</b>
</p>

<p align="center">
  <a href="https://github.com/big-windowmaker/packages/actions/workflows/build.yml"><img src="https://github.com/big-windowmaker/packages/actions/workflows/build.yml/badge.svg" alt="build"></a>
  <img src="https://img.shields.io/badge/receitas-16-2d85c6" alt="16 receitas">
  <img src="https://img.shields.io/badge/pacotes-56-2d85c6" alt="56 pacotes">
  <img src="https://img.shields.io/badge/windowmaker-0.96.0.r130--37-2d85c6" alt="windowmaker 0.96.0.r130-37">
  <img src="https://img.shields.io/badge/arch-x86__64-555" alt="x86_64">
  <img src="https://img.shields.io/badge/PKGBUILDs-0BSD-blue" alt="Licença 0BSD">
</p>

<p align="center">
  <a href="#capturas-de-tela">Capturas</a> ·
  <a href="#dados-técnicos">Dados técnicos</a> ·
  <a href="#instalar">Instalar</a> ·
  <a href="#solução-de-problemas">Problemas</a> ·
  <a href="#pacotes">Pacotes</a> ·
  <a href="#dependências-entre-as-receitas">Dependências</a> ·
  <a href="#como-o-ci-publica-os-pacotes">CI e artefatos</a> ·
  <a href="#compilar">Compilar</a> ·
  <a href="#atualizar-um-pacote">Atualizar</a> ·
  <a href="#observações-por-pacote">Observações</a> ·
  <a href="#política">Política</a> ·
  <a href="#contribuir">Contribuir</a> ·
  <a href="#créditos">Créditos</a> ·
  <a href="#in-english">English</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/7d7f879e62e191226ecda06997a68d4f6b91010c/docs/screenshots/rc1/x11-menu.png" width="100%" alt="Sessão X11 do Big WindowMaker: menu raiz aberto, terminal com o fastfetch, o Dock com os dockapps à direita, o Clip à esquerda e o Dock com Abas embaixo">
  <br><sub>O <code>windowmaker</code> deste repositório na sessão X11, com os dockapps do <code>big-dockapps</code>.</sub>
</p>

## O que é

Este repositório guarda as receitas que transformam o Window Maker num desktop
completo: o gerenciador de janelas do X11, o compositor do Wayland, a tela de
login, os dockapps, os temas e o gerenciador de arquivos do **Big
WindowMaker** (baseado em BigLinux/BigCommunity/Manjaro).

Cada diretório da raiz é um `pkgbase`, com o `PKGBUILD`, a `.SRCINFO` gerada
por `makepkg --printsrcinfo` e, quando houver, os patches. Todo push em `main`
compila os pacotes alterados num contêiner Manjaro limpo, roda o `check()`,
instala os pacotes e passa o `namcap`. O resultado vai para o repositório
assinado [`[big-wm]`](https://github.com/big-windowmaker/repo), para a
[ISO](https://github.com/big-windowmaker/build-iso) e para os testes de
integração do [big-wm](https://github.com/big-windowmaker/big-wm).

### Novidades desta revisão

| Pacote | Versão | O que mudou |
|---|---|---|
| `windowmaker` | `1:0.96.0.r130.g558e67f-38` | A Central de DockApps acopla, move e retira dockapps com a sessão aberta, nenhuma janela fica atrás do dock com abas, do Dock, do Clip nem de outro painel, e um diálogo que bloqueia o programa abre centralizado nele e vem para a frente quando ele é clicado. O menu raiz mostra os atalhos de cada item, como no teclado, a lupa amplia a tela inteira também no Wayland, e um atalho do menu usado depois que ele é refeito não derruba mais a sessão. Depende da versão exata das bibliotecas de imagem (`libjxl.so`, `libtiff.so`, `libwebp.so`...). Se uma delas mudar, o pacman recusa a atualização em vez de deixar o computador sem tela de login. |
| `wlmaker` | `1:0.8.r96.g5576886-45` | A Central de DockApps acopla, move e retira dockapps com a sessão aberta, o monitor religado volta com o modo que ele anuncia, cada dock mostra as janelas do seu monitor, nenhuma janela fica atrás de um painel, e um diálogo que bloqueia o programa abre centralizado nele e vem para a frente quando ele é clicado. O menu raiz mostra os atalhos de cada item, como no teclado. |
| `big-dockapps` | `20260412-19` | Mais sete dockapps do Window Maker (cnslock, gaugeCPU, jogo da velha, Matrix...), e o `wmcube` desenha desde o início, em vez de ficar branco por 3 s. |
| `libthunarx` | `4.21.9+r21+gfe0938a20-1` | Novo, no lugar do `thunar-git`: a biblioteca e as extensões do Thunar, sem o programa. O gerenciador de arquivos agora é o [Big WM FileViewer](https://github.com/big-windowmaker/big-wm-fileviewer). |
| `labwc`, `libxfce4ui` | `0.20.3-2.2`, `4.21.9-2` | Mantenedores identificados na receita, como nas outras. |

## Capturas de tela

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/7d7f879e62e191226ecda06997a68d4f6b91010c/docs/screenshots/rc1/wayland-area-de-trabalho.png" alt="Sessão Wayland com o wlmaker: menu raiz, terminal com o fastfetch, Dock e Clip com os mesmos dockapps do X11"><br><sub><b>Wayland</b>: <code>wlmaker</code></sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/7d7f879e62e191226ecda06997a68d4f6b91010c/docs/screenshots/rc1/x11-tema-escuro.png" alt="Modo escuro na sessão X11: terminal e gerenciador de arquivos com o tema OneStepBack-Dark"><br><sub><b>Modo escuro</b>: <code>onestepback-gtk-theme</code></sub></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/7d7f879e62e191226ecda06997a68d4f6b91010c/docs/screenshots/rc1/x11-mosaico.png" alt="Mosaico automático: um terminal ao lado de duas janelas do gerenciador de arquivos"><br><sub><b>Mosaico automático</b>: <code>wmake-zones</code></sub></td>
    <td><img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/7d7f879e62e191226ecda06997a68d4f6b91010c/docs/screenshots/rc1/instalado-login.png" alt="Tela de login com o usuário, a sessão Big WindowMaker (X11) e os botões Ajuda, Recomeçar e Entrar"><br><sub><b>Tela de login</b>: <code>wdm</code></sub></td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/7d7f879e62e191226ecda06997a68d4f6b91010c/docs/screenshots/toolkits.png" width="100%" alt="GTK 2, GTK 3, GTK 4, libadwaita, Qt 5 e Qt 6 com a mesma aparência OpenStep"><br>
  <sub><b>Um visual só</b> em GTK 2/3/4, libadwaita e Qt 5/6: <code>onestepback-gtk-theme</code> e <code>qtstep-kvantum</code></sub>
</p>

<p align="center">
  <img src="docs/screenshots/dockapps.png" alt="Dezesseis dockapps do big-dockapps lado a lado: wmclock, wmcpuload, wmmemload, wmnet, wmcube, wmglobe, wmmoonclock, wmtime, wmeyes, wmmon, wmtz, pclock, wmclockmon, wmcalc, wmpager e wmsun"><br>
  <sub>Dockapps do <code>big-dockapps</code> no Window Maker: wmclock, wmcpuload,
  wmmemload, wmnet, wmcube, wmglobe, wmmoonclock, wmtime, wmeyes, wmmon, wmtz,
  pclock, wmclockmon, wmcalc, wmpager e wmsun (Xvfb, 14/11/2026).</sub>
</p>

## Dados técnicos

| | |
|---|---|
| **Arquitetura** | `x86_64` (temas, chaveiro e `biglinux-livecd` são `any`) |
| **Sistemas** | BigLinux e BigCommunity, sobre o Manjaro; o CI compila e instala num contêiner Manjaro limpo |
| **Conteúdo** | 16 receitas, 56 pacotes |
| **X11** | Window Maker `0.96.0.r130` (`558e67f`) + 50 patches |
| **Wayland** | wlmaker `0.8.r96` (`5576886`) + 249 patches e 4 do `libbase`, sobre o `wlroots0.20` |
| **Tela de login** | wdm `1.28` (`wdm.service`), com sessões X11 e Wayland |
| **Dockapps** | 40 no `big-dockapps`, mais o `wmpulsemixer` e os do `wmake-zones` |
| **Opções do Window Maker** | Pango, XRandR, Xinerama, XRes, `modelock`, `wmreplace`, `usermenu`; imagens GIF, JPEG, PNG, TIFF, WebP e JPEG XL |
| **Bibliotecas do Window Maker** | `libwraster.so.6`, `libWINGs.so.3`, `libWUtil.so.5`, `libWMaker.so.1` |
| **Assinatura** | OpenPGP `2F36 D64F 633B BA80 052F  4893 4AF5 FC29 61C2 E4AF` |
| **Licença** | receitas em 0BSD; cada programa mantém a do seu projeto |

## Instalar

### Jeito 1: pela ISO

Para um computador sem sistema ou para testar sem instalar. A
[ISO](https://github.com/big-windowmaker/build-iso/releases) já traz tudo
instalado e o repositório ativado. Siga o
[guia de instalação](https://github.com/big-windowmaker#-baixar-a-iso).

### Jeito 2: pelo repositório assinado, num BigLinux ou BigCommunity

**1. Confie na chave.** A impressão digital mostrada pelo `gpg` precisa ser
`2F36 D64F 633B BA80 052F  4893 4AF5 FC29 61C2 E4AF`; se for outra, pare aqui.

```sh
curl -fsSLO https://raw.githubusercontent.com/big-windowmaker/repo/main/keys/big-wm.asc
gpg --show-keys big-wm.asc
sudo pacman-key --add big-wm.asc
sudo pacman-key --lsign-key 2F36D64F633BBA80052F48934AF5FC2961C2E4AF
```

**2. Ative o repositório.** Abra o arquivo com `sudo nano /etc/pacman.conf` e
cole este bloco **antes** do primeiro repositório (`[biglinux-priority]` no
BigLinux, ou `[core]`). A ordem importa: quando dois repositórios têm o mesmo
pacote, o pacman usa o primeiro.

```ini
[big-wm]
SigLevel = Required
Server = https://github.com/big-windowmaker/repo/releases/download/$arch
```

Se houver uma linha `IgnorePkg = windowmaker`, apague-a.

**3. Atualize e instale o desktop.**

```sh
sudo pacman -Syu big-wm-keyring big-wm-session big-wm-wayland big-wm-welcome big-recovery
```

O `big-wm-session` traz a sessão X11 e o `big-wm-wayland`, a Wayland
(experimental). O `big-recovery` é opcional: acrescenta à tela de login a
sessão "Recuperação do sistema".

**4. (Opcional) Use a tela de login do Big WindowMaker.** Sem este passo, a sua
tela de login atual continua valendo.

```sh
sudo pacman -S wdm
sudo systemctl enable --force wdm.service   # passa a valer no próximo início
```

Para voltar à anterior, por exemplo o LightDM:
`sudo systemctl enable --force lightdm.service`.

**5. Reinicie e entre.** Na tela de login, escolha **Big WindowMaker** (X11) ou
**Big WindowMaker (Wayland)**. No `wdm`, a tecla <kbd>F2</kbd> troca a sessão.

**6. Confira.** O primeiro comando mostra a versão instalada; o segundo não
deve mostrar nada:

```sh
pacman -Q windowmaker
ldd /usr/bin/wmaker | grep 'not found'
```

### Jeito 3: compilando

Como usuário comum, nunca como root:

```sh
sudo pacman -S --needed base-devel git
git clone https://github.com/big-windowmaker/packages
cd packages/windowmaker        # ou wmake-zones, wlmaker, big-dockapps...
makepkg -si                    # baixa as dependências, compila, testa e instala
```

Para compilar vários, siga a ordem de
[Dependências entre as receitas](#dependências-entre-as-receitas). As sessões,
os temas e as ferramentas vêm do
[big-wm](https://github.com/big-windowmaker/big-wm).

Também dá para baixar o que o CI compilou no `main` nos últimos 30 dias
(*Actions* → *build* → *Artifacts*) e instalar com
`sudo pacman -U arquivo.pkg.tar.zst`.

### Primeiros passos

- **Menu principal**: clique direito na área de trabalho, ou <kbd>F12</kbd>.
- **Buscar aplicativos**: <kbd>Alt</kbd>+<kbd>Espaço</kbd>.
- **Terminal**: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd>.
- **Área de transferência**: <kbd>Super</kbd>+<kbd>V</kbd>.
- **Dockapps**: Configurações > Central de DockApps, no menu principal.

A lista completa está nos
[atalhos do big-wm](https://github.com/big-windowmaker/big-wm#-atalhos-de-teclado).

### Atualizar e voltar atrás

```sh
sudo pacman -Syu               # atualiza tudo, inclusive o Big WindowMaker
ls /var/cache/pacman/pkg/windowmaker-*   # versões anteriores ainda guardadas
sudo pacman -U /var/cache/pacman/pkg/ARQUIVO.pkg.tar.zst
```

### Solução de problemas

<details>
<summary><b>Tela preta, ou a tela de login não aparece</b></summary>
<br>

1. Aperte <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F2</kbd> e entre com o seu
   usuário e senha.
2. Veja se falta alguma biblioteca:

   ```sh
   ldd /usr/bin/wdmLogin /usr/bin/wmaker | grep 'not found'
   ```

3. Se aparecer algo (por exemplo `libjxl.so.0.12 => not found`), o Window
   Maker instalado foi compilado para uma biblioteca que já foi trocada.
   Atualize e reinstale:

   ```sh
   sudo pacman -Syu windowmaker wdm
   ```

4. Ligue a tela de login de novo:

   ```sh
   sudo systemctl reset-failed wdm
   sudo systemctl restart wdm
   ```

5. Se não resolver, abra uma
   [issue](https://github.com/big-windowmaker/packages/issues) com a saída de
   `journalctl -b -u wdm --no-pager`.

Do `windowmaker` `-30` em diante, o pacman não deixa mais essa troca acontecer
com as bibliotecas de imagem.

</details>

<details>
<summary><b>O pacman recusa a atualização por causa do <code>windowmaker</code></b></summary>
<br>

Uma mensagem dizendo que instalar a `libjxl` (ou outra biblioteca de imagem)
quebra uma dependência do `windowmaker` é a proteção funcionando: a
distribuição trocou a biblioteca e o Window Maker ainda não foi recompilado.
Nada foi alterado no seu sistema. Espere o pacote novo e tente de novo; se
passar de um dia, avise nas
[issues](https://github.com/big-windowmaker/packages/issues). Não force com
`-Rdd` ou `-Sdd`: é isso que leva à tela preta.

</details>

<details>
<summary><b>Erro de assinatura ou chave desconhecida</b></summary>
<br>

Repita o passo 1 do [Jeito 2](#jeito-2-pelo-repositório-assinado-num-biglinux-ou-bigcommunity)
e reinstale o chaveiro com `sudo pacman -Sy big-wm-keyring`. Não desligue a
conferência com `SigLevel = Never`.

</details>

## Pacotes

Versões lidas das `.SRCINFO` desta revisão (`pkgver-pkgrel`).

| Diretório | Pacotes gerados | Versão | O que traz | Origem e patches |
|---|---|---|---|---|
| [`windowmaker/`](windowmaker/PKGBUILD) | `windowmaker` | `1:0.96.0.r130.g558e67f-38` | O Window Maker da sessão X11, com Pango, XRes, JPEG XL e catálogos pt_BR completos. Substitui o `extra/windowmaker` 0.96.0. Usa `epoch=1` porque, sem ela, o `vercmp` põe `0.96.0.r130` antes de `0.96.0`. | `master` do [window-maker/wmaker](https://github.com/window-maker/wmaker) no commit `558e67f`; **50 patches** ([lista](#patches-do-windowmaker)). |
| [`wlmaker/`](wlmaker/PKGBUILD) | `wlmaker` | `1:0.8.r96.g5576886-45` | O compositor Wayland da sessão Wayland, com `wlmdock`, Clip, dockapps nativos (`wlmclock`, `wlmmixer`, `wlmeyes`...) e XWayland. | `main` (0.9 em desenvolvimento) do [phkaeser/wlmaker](https://github.com/phkaeser/wlmaker) no commit `5576886` (16/11/2026, com ext-workspace-v1 e a refatoração do layout do toolkit), contra `wlroots0.20`; **249 patches** ([lista](#patches-do-wlmaker)). |
| [`big-dockapps/`](big-dockapps/PKGBUILD) | `libdockapp` e 40 dockapps: `wmclock`, `wmcpuload`, `wmmemload`, `wmnet`, `wmsystemtray`, `wmbattery`, `wmusic`, `wmshutdown`, `wmmoonclock`, `wmcube`, `wmudmount`, `pclock`, `wmwifi`, `minidock`, `minicontrol`, `wmapmload`, `mountapp`, `wmcalclock`, `wmtime`, `wmclockmon`, `wmtz`, `wmtop`, `wmfsm`, `wmmon`, `wmcliphist`, `wmgtemp`, `wmsun`, `wmcalc`, `wmpager`, `wmcpufreq`, `wmglobe`, `wmweather`, `wmeyes`, `cnslock`, `wmcore`, `wmifinfo`, `wmmatrix`, `wmmisc`, `wmtictactoe`, `wmwork` | `20260412-19` | Os dockapps clássicos do Dock e da Central de DockApps. | [window-maker/dockapps](https://github.com/window-maker/dockapps) no commit `251e851` e tarballs de SourceForge, Zenwalk, Debian e FreeBSD; **31 patches**: `wmcliphist` no histórico do `big-wm-clipboard` (Super+V), com a última cópia certa quando o dono some, o Modo privado no menu e imagem, arquivos e HTML guardados junto do texto, `wmfsm` sem cair com montagens overlay e listando só discos, `wmusic` seguindo o player MPRIS que toca (pelos sinais do D-Bus, sem consultar a cada segundo), `minidock`/`minicontrol` em GTK 3, `wmapmload` pelo `/sys`, `wmcpufreq` pela `libcpupower`... |
| [`wmpulsemixer/`](wmpulsemixer/PKGBUILD) | `wmpulsemixer` | `0.2.2-1` | O volume padrão do Dock: saída e microfone pelo PulseAudio/PipeWire. | Tag `0.2.2` do [polletfa/wmpulsemixer](https://github.com/polletfa/wmpulsemixer); 1 patch: espera o servidor de áudio, roda do mouse pelo volume real, menu de dispositivos sem efeito nos controles. |
| [`wmake-zones/`](wmake-zones/PKGBUILD) | `wmake-zones` | `0.6.2-1` | Zonas, mosaico e Rolagem (scrollable tiling) de janelas nas duas sessões; no Wayland a Rolagem é uma faixa contínua, com visão geral, gestos e abas. Memória por modo, Ctrl+Alt para mover e o ladrilho do Dock com Z, M e R no estilo dos outros dockapps: serviço X11, dockapps, preferências e editor (GTK 3) e o núcleo que o `wlmaker` liga. | Tag `v0.6.2` do [big-windowmaker/wmake-zones](https://github.com/big-windowmaker/wmake-zones), sem patches. |
| [`big-wm-sun-type6/`](big-wm-sun-type6/PKGBUILD) | `big-wm-sun-type6` | `1.0.1-1` | O teclado Sun Type 6 USB (`0430:0005`): a tecla da lua bloqueia a tela em vez de desligar o computador (hwdb do udev) e, no X11, Compose e AltGr+4 (€) valem só nele; o `.install` relê o teclado já conectado. Opcional: o `big-wm-session` o sugere só a quem tem o teclado conectado; serve também fora do Big WindowMaker. | Tag `v1.0.1` do [big-windowmaker/keyboard-sun-microsystem-model-type-6](https://github.com/big-windowmaker/keyboard-sun-microsystem-model-type-6), sem patches; o mesmo PKGBUILD de lá. |
| [`wdm/`](wdm/PKGBUILD) | `wdm` | `1.28-20` | A tela de login da live e do sistema instalado: WINGs Display Manager, visual NeXT, sessões X11 e Wayland, lista de usuários. | Tarball 1.28 e os 11 patches do Debian 1.28-27 (snapshot.debian.org); **10 patches** próprios: GCC 15, sessões X11/Wayland com logind, seletor de sessão e pt_BR, mensagens do PAM e do faillock, lista de usuários, autologin da live, papel de parede do login preenchendo cada monitor, botão Entrar que pede a senha em vez de enviá-la vazia, sessão lembrada sem depender do relógio e sem guardar a "Recuperação do sistema", login automático do sistema instalado sem senha gravada. |
| [`big-wm-keyring/`](big-wm-keyring/PKGBUILD) | `big-wm-keyring` | `20261126-1` | A chave OpenPGP do repositório [`[big-wm]`](https://github.com/big-windowmaker/repo); ao instalar, roda `pacman-key --populate big-wm`. | Chave primária `2F36 D64F 633B BA80 052F  4893 4AF5 FC29 61C2 E4AF` (offline); assinatura pela subchave `2C5B E454 0995 63AB 4C78  3205 173E 2C09 FC18 33B0`. |
| [`gtk-nocsd/`](gtk-nocsd/PKGBUILD) | `gtk-nocsd` | `4.8-2` | Tira a decoração do cliente (CSD) das janelas GTK 3/4 e libadwaita; carregado pela sessão X11. | Release 4.8 do [MorsMortium/gtk-nocsd](https://codeberg.org/MorsMortium/gtk-nocsd); 1 patch: desligado dentro do Steam. |
| [`onestepback-gtk-theme/`](onestepback-gtk-theme/PKGBUILD) | `onestepback-gtk-theme` | `0.997-7` | Tema GTK 2/3/4 NeXTSTEP da sessão e a variação `OneStepBack-Dark`, com as classes do libadwaita. | Zip da 0.997 do [site do autor](http://www.vide.memoire.free.fr/pages/onestepback/onestepback.php); ajustes por `sed` e CSS no build. |
| [`qtstep-kvantum/`](qtstep-kvantum/PKGBUILD) | `qtstep-kvantum` | `0.r23.36dc0d3-2` | Temas NeXTSTEP do Kvantum para os aplicativos Qt, mais o `QTStepOpenStepDark`. | [andbgr/QTStep](https://github.com/andbgr/QTStep) no commit `36dc0d3`. |
| [`retrothemes-firefox/`](retrothemes-firefox/PKGBUILD) | `retrothemes-firefox` | `0.r82.eec9095-1` | Temas retrô do Firefox (`userChrome.css`): Netscape 4, Internet Explorer 5-8, Firefox 3 Strata, YouTube Music. | [matthewmx86/RetroThemesFirefox](https://github.com/matthewmx86/RetroThemesFirefox) no commit `eec9095`; 1 patch para o Firefox 158. |
| [`libthunarx/`](libthunarx/PKGBUILD) | `libthunarx` | `4.21.9+r21+gfe0938a20-1` | A biblioteca que o [Big WM FileViewer](https://github.com/big-windowmaker/big-wm-fileviewer) e os plugins `thunar-*-plugin` carregam, sem o programa Thunar; `provides`/`conflicts` `thunar`, então os plugins continuam valendo. | `master` do [Thunar](https://gitlab.xfce.org/xfce/thunar) no commit `fe0938a`, a partir do PKGBUILD do AUR (twa022). |
| [`libxfce4ui/`](libxfce4ui/PKGBUILD) | `libxfce4ui` | `4.21.9-2` | A série 4.21 que o `libthunarx` e o Big WM FileViewer pedem (`>= 4.21.8`); mesmo soname da 4.20 do Manjaro, que substitui. | Tag `libxfce4ui-4.21.9` do [Xfce](https://gitlab.xfce.org/xfce/libxfce4ui), fixada no commit. |
| [`labwc/`](labwc/PKGBUILD) | `labwc` | `0.20.3-2.2` | O compositor da sessão "Recuperação do sistema" (`big-recovery`) na tela de login. Os programas do X11, como as preferências do Window Maker, abriam ali sem janela em parte das vezes: o XWayland desenhava antes de avisar qual era a superfície, e ela nunca aparecia. Substitui o `extra/labwc` 0.20.3; sai daqui quando o Manjaro tiver o `wlroots0.20` 0.20.3 e o `big-recovery` deixar de exigir esta versão. | Tag `0.20.3` do [labwc/labwc](https://github.com/labwc/labwc), a partir do PKGBUILD do Arch; **1 patch**, a mesma correção que o `wlroots` 0.20.3 traz para os seus usuários. |
| [`biglinux-livecd/`](biglinux-livecd/PKGBUILD) | `biglinux-livecd` | `26.10.26-27` | **Temporário**, só para as ISOs de teste: sessão live, assistente e Calamares com o perfil `bigwindowmaker` (NeuroDefender, visual do Window Maker, wdm, login automático; o sistema instalado habilita só as unidades desta edição, sem o dnsmasq). Sai daqui quando a mudança estiver no `biglinux-stable`. | `main` do [big-windowmaker/biglinux-livecd](https://github.com/big-windowmaker/biglinux-livecd) fixado no commit `f1f1141`. |

#### Patches do windowmaker

<details>
<summary>Ver o que os patches fazem</summary>
<br>

50 patches (31 da branch `big-wm/missao-2026-11` do [fork](https://github.com/big-windowmaker/wmaker), o 0032, para o `check()` com o automake novo, o 0033, do balão dos ícones de aplicativo, o 0034, do `wmcliphist` depois de reiniciar, o 0035, do balão dos programas GTK 4 em Python, o 0036, do papel de parede depois de reiniciar, o 0037, do balão sobre o menu de um dockapp, o 0038, do papel de parede no primeiro login, o 0039, das teclas que executam comandos, o 0040, dos avisos do compilador, o 0041, das janelas atrás dos painéis, o 0042, da Central de DockApps, o 0043, dos diálogos modais, e o 0044, da coluna do Dock e do Clip): Dock no monitor escolhido e sempre visível, dockapps acoplados que iniciam com a sessão e se arrastam, `_NET_WORKAREA` pelos struts, dicas do Motif depois do mapeamento, Info Panel do Big WindowMaker, fundo redesenhado quando um monitor entra ou sai (0030), moldura de janela sem decoração (0031), balão dos ícones de aplicativo com o texto inteiro (0033), dockapp que é o próprio ícone de volta ao Dock depois de reiniciar (0034), líder de grupo com `WM_CLASS` vazio com a classe do programa (0035), papel de parede mantido ao reiniciar o Window Maker (0036), balão que some quando um dockapp abre o próprio menu (0037), papel de parede gravado antes de o `wmsetbg` sair (0038), `CommandKeys`: teclas multimídia e do Sun Type 6 que executam comandos, com repetição opcional (0039), compilação sem nenhum aviso, com a gravidade desconhecida de uma janela e o `FindImage()` corrigidos (0040), nenhuma janela atrás do dock com abas ou de outro painel (0041), dockapps acoplados, movidos e retirados por um programa (0042), diálogo modal na frente da janela que ele bloqueia (0043), coluna do Dock e do Clip fora da área útil (0044), atalhos do menu raiz escritos como no teclado e também nos itens cuja tecla está em outro lugar (0045), a lupa com a tela inteira na sessão Wayland (0046), os avisos do compilador no seletor de cores (0047), o clique num submenu do menu aberto pelo F12 (0048), o atalho de um item depois que o menu raiz é refeito (0049), os eventos das extensões do X sem leitura fora da tabela (0050).

</details>

#### Patches do wlmaker

<details>
<summary>Ver o que os patches fazem</summary>
<br>

249 patches das branches `big-wm/*` do [fork](https://github.com/big-windowmaker/wlmaker) e 4 do `libbase`: protocolos (xdg-activation, decoração KDE, presentation-time, idle-notify, gamma, virtual keyboard/pointer, pointer constraints na 0149...), zonas do `wmake-zones` (0104-0121), dockapps do X11 no Dock e no Clip (0122-0131), Alt+Tab, menus e popups no lugar (0147), tela cheia pedida antes de mapear e o XWayland com saída primária (0150, 0151, 0154), XWayland sem travar quando a superfície some e com o ponteiro preso ao clique até soltar (0155, 0156), painéis que mudam de monitor quando um monitor é desligado (0157), grab implícito do ponteiro também no Wayland, para arrastes e notificações não interromperem o clique (0158), prevenção de roubo de foco por pedidos de ativação sem entrada do usuário (0159), o limite de arquivos abertos elevado, para o XWayland voltar depois de cair numa sessão carregada (0160), SIGCHLD e SIGHUP bloqueados em todas as threads (0163) e programas do Autostart entregues ao monitor de subprocessos, sem zumbis nem saída travada (0164), SIGTERM encerrando como o Sair (0165), jogo em tela cheia do XWayland que não volta preto ao ser restaurado (0166), Dock e lançadores do Clip sem laço de configure e no monitor do Clip (0167) e erros de protocolo no log, com um log para o Dock e outro para o Clip (0168, 0169), e a faixa de layouts e as zonas desenhadas onde o ponteiro acerta, também no monitor do Clip (0170), e o F12 e o clique direito sempre abrindo o menu raiz, mesmo deixado aberto em outra área de trabalho ou atrás das janelas (0171), o menu de aplicativos do `wlmtool` sem esvaziar por causa de um `.desktop` quebrado (0172), Dock e Clip de volta ao monitor principal quando ele volta (0173), o Clip em grade como o do Window Maker: dockapps e lançadores lado a lado, acima, abaixo e na diagonal, cada um na sua célula, que persiste (0174-0179), o fim de um arraste devolvendo o ponteiro preso ao painel (0180), soltar na coluna do Clip abaixo dos ícones põe o ícone no fim da coluna (0181), a Rolagem, a memória por modo e o Ctrl+Alt do wmake-zones 0.5 (0182-0184), soltar numa célula ocupada do Clip insere ali e empurra os ícones de baixo, ou recusa e devolve o ícone quando não há espaço (0185, 0186), o tempo do bloqueio pelo `idle.conf` da aba Inatividade e a contagem recomeçada ao fim de um vídeo ou jogo, em vez de bloquear na hora (0187), a sessão que não cai quando um monitor volta com a tela bloqueada (0188), nem ao abrir um diálogo do GParted que vira modal depois de transitório (0189), o jogo aberto pelo Big Picture da Steam na frente dele, com a janela em tela cheia acima das outras só enquanto ativa (0190), a Rolagem contínua, com áreas de trabalho dinâmicas, visão geral, gestos, abas de coluna e os monitores numa faixa só (0191-0210), nenhum clique perdido ao voltar de outra área ou restaurar uma janela (0211), a forma dos dockapps do X11 com o tile em volta, em todos os retângulos dela (0212, 0218), o submenu gerado de novo a cada abertura, para o menu Recentes (0213), o foco que não muda de monitor quando uma janela fecha no outro nem ativa janela por trás da tela de bloqueio, e o Mosaico que reorganiza ao mover uma janela de área (0214), a visão geral, a Rolagem e as áreas dinâmicas sem ponteiros soltos (0215), o `status --json` do zones válido com títulos que não são UTF-8 (0216), o cabeçalho do `overview.h` (0217), o foco que fica no monitor em uso quando uma janela abre no outro (0219), a janela mandada para uma área de outro monitor indo junto, também pela regra com monitor (0220, 0221), as regras de janela em todas as áreas da Rolagem, cada uma com o mosaico e o layout da sua área (0222, 0223), o menu raiz que não derruba a sessão quando o tema muda (0224), a tela de bloqueio que recebe os cliques mesmo com um menu aberto (0225), o menu de clique direito fechado ao bloquear a tela (0226), o "Restaurar lançadores padrão" que mantém os do usuário (0227, 0232), o Clip e o Dock arrastados com tudo o que têm para qualquer lugar e monitor (0228, 0229, 0233), o "Auto raise & lower" que abaixa de novo e não cancela arrastes (0230), a posição deles publicada para a bandeja (0231), Subir e Abaixar a janela pelo teclado (0234), as teclas de função por aplicativo (`AppKey`), a repetição de atalhos, o layout por teclado, a cedilha nos programas do Chromium e só volume, brilho e bloqueio com a tela bloqueada (0235), o dockapp do X11 centrado no tile mesmo quando já chega desenhado (0236) e sem derrubar a sessão quando mostra o ícone antes da janela principal (0237), a janela do X11 que se desenha uma vez só sempre visível (0238), o monitor que volta com o modo que ele mesmo anuncia, em vez de ficar apagado por um modo que o HDMI não comporta (0239), o monitor de cada janela dito aos docks e barras de tarefas (0240), nenhuma janela atrás do dock com abas ou de outro painel (0241, 0242), dockapps acoplados, movidos e retirados por um programa (0243), o processo de um dockapp do X11 lido do servidor X quando ele não o informa (0244), os lugares guardados sem ordem lidos também (0245), o diálogo modal que abre centralizado na janela que o chamou, a deixa com a aparência de desativada e vem para a frente quando ela é clicada (0246, 0247, 0249), janelas secundárias dos programas X11 com moldura própria (0248), um jogo que já abre do tamanho da tela inteiro (0250), cópias de um dockapp cada uma no seu lugar (0251), janelas ao lado dos ícones que não couberam na coluna do Clip (0252), o menu de uma janela junto do Dock sem texto cortado (0253), o teclado virtual acoplado sobre os docks (0254), as teclas de cada ação à direita do item nos menus (0255), a posição do ponteiro dita também quando ele está parado (0256), a cópia de um dockapp de volta à célula dela no próximo login (0257), as janelas fora dos ícones que não cabem na coluna do Clip mesmo depois de mover um deles (0258), a janela clicada com o menu de outra aberto recebendo o teclado (0259), plists com acento escritos com aspas no pt_BR (`libbase` 0003) e um programa que não existe sem contar como queda do wlmaker (`libbase` 0004).

</details>

## Dependências entre as receitas

Algumas receitas precisam de um pacote deste repositório, e não do Manjaro,
para compilar. O CI compila e instala esses antes, pelo arquivo
`.ci-localdeps` do diretório; ao compilar à mão, siga a mesma ordem.

| Receita | Compila antes (`.ci-localdeps`) | Por quê |
|---|---|---|
| `wmake-zones` | `windowmaker` | o serviço X11 e os testes rodam contra o nosso Window Maker |
| `wlmaker` | `wmake-zones` | liga no núcleo estático das zonas (`wmake-zones>=0.6.1`: a Rolagem contínua, os monitores juntos, a vista dentro da faixa e a recusa de um link quebrado) |
| `big-dockapps` | `windowmaker` | `wmglobe` e `mountapp` ligam na `libwraster`/`libWINGs`, cujas versões de símbolo diferem das do Manjaro |
| `wdm` | `windowmaker` | o `wdmLogin` liga na `libWINGs` do nosso Window Maker |
| `libthunarx` | `libxfce4ui` | pede `libxfce4ui >= 4.21.8` |
| `biglinux-livecd` | — (`.ci-nodeps`) | as dependências de execução só existem nos repositórios BigLinux: o CI compila sem resolvê-las e pula o teste de instalação |

Ordem completa: `windowmaker` → `wmake-zones` → `wlmaker`; `windowmaker` →
`big-dockapps` e `wdm`; `libxfce4ui` → `libthunarx`. O `big-dockapps` também
precisa das macros do `xorg-font-util` (`makedepends`); fora do contêiner,
se o `aclocal` não as achar, aponte `ACLOCAL_PATH` para o
`/usr/share/aclocal` onde ele está.

## Como o CI publica os pacotes

```mermaid
flowchart LR
  U[upstream fixado por commit<br/>window-maker/wmaker, phkaeser/wlmaker, dockapps...] --> P
  PT[patches do Big WindowMaker<br/>um por mudança, com descrição] --> P
  P[PKGBUILD + .SRCINFO] --> CI[CI: contêiner Manjaro limpo<br/>makepkg, check, namcap, instalação]
  CI --> A[("artefatos packages-&lt;diretório&gt;<br/>30 dias")]
  A --> ISO[build-iso: ISO de teste]
  A --> R["repo: repositório pacman #91;big-wm#93;<br/>assinado, no release x86_64"]
  A --> IT[big-wm: testes de integração]
```

O workflow [`build.yml`](.github/workflows/build.yml) roda em PR, em push no
`main` e por `workflow_dispatch`:

1. **Detectar** compara com o commit anterior (`before` do push ou base do
   PR) e escolhe só os diretórios alterados; mudanças em `ci/` ou no
   workflow recompilam todos.
2. **Build** (um job por diretório, contêiner `manjarolinux/base` fixado
   por digest) roda [`ci/build-package.sh`](ci/build-package.sh): `namcap`
   no `PKGBUILD`, confere a `.SRCINFO`, compila as `.ci-localdeps`, baixa e
   confere as fontes, `makepkg --syncdeps --cleanbuild` com `check()`,
   instala os pacotes e roda o `namcap` em cada um.
3. Publica `out/` (pacotes, logs, relatórios do namcap) como o artefato
   **`packages-<diretório>`**, por 30 dias.

O build-iso usa só artefatos de runs de **push em `main`** concluídos com
sucesso: o de cada diretório vem do último run que o compilou, então um PR
só chega à ISO depois do merge e do run do `main`. Em PR, um push novo
cancela o run anterior (`concurrency`); no `main`, os runs de merges
seguidos não se cancelam.

## Compilar

### No contêiner do CI (podman)

Não é preciso instalar nada no sistema. Basta o `podman` sem root:

```sh
git clone https://github.com/big-windowmaker/packages
cd packages
mkdir -p out/windowmaker

podman run --rm \
  -v "$PWD":/repo:ro \
  -v "$PWD/out/windowmaker":/out \
  docker.io/manjarolinux/base@sha256:bbf1f1d746f28e138eea610e140d2f28cbb5b7c5da2fbff034b883527aa604e9 \
  bash /repo/ci/build-package.sh windowmaker /out
```

Troque `windowmaker` pelo diretório desejado. O script
[`ci/build-package.sh`](ci/build-package.sh) é o mesmo usado no CI. Ele:

1. atualiza o contêiner e instala `base-devel`, `git` e `namcap`;
2. cria o usuário `builder`, sem privilégios;
3. copia o diretório do pacote para dentro do contêiner (o repositório é
   montado só para leitura);
4. roda o `namcap` no `PKGBUILD` e confere se a `.SRCINFO` está em dia;
5. roda `makepkg --syncdeps --cleanbuild` (com `check()`);
6. instala os pacotes gerados e roda o `namcap` em cada um;
7. copia os pacotes, os logs e os relatórios do namcap para `/out`.

O build acontece dentro do sistema de arquivos do contêiner. Isso evita
problemas com `/tmp` montado como `noexec` no host.

### Direto no sistema (makepkg)

Num Manjaro/BigLinux, como usuário comum, com os diretórios de trabalho fora
do checkout:

```sh
cd packages/wdm
w=~/.cache/bwm-build
BUILDDIR=$w/build PKGDEST=$w/pkg SRCDEST=$w/src makepkg -s
namcap PKGBUILD "$w"/pkg/*.pkg.tar*
```

Com `.ci-localdeps`, compile e instale antes o pacote listado. Para o
`big-dockapps`, se o `aclocal` reclamar das macros `XORG_FONT_*`, instale o
`xorg-font-util` (ou extraia o pacote e use `ACLOCAL_PATH=<dir>/usr/share/aclocal`).

## Atualizar um pacote

1. Edite o `PKGBUILD`: commit ou tag e `pkgver`. Volte o `pkgrel` para 1
   só quando o `pkgver` mudar; se ele continua igual (mudança só na receita,
   ou um commit novo do `biglinux-livecd`, cujo `pkgver` é fixo), suba o
   `pkgrel`, senão o pacote novo fica mais velho que o instalado.
2. Regenere os checksums e a `.SRCINFO` dentro do contêiner, com
   [`ci/update-sums.sh`](ci/update-sums.sh). O `--userns=keep-id` mantém os
   arquivos com o seu usuário:
   ```sh
   podman run --rm --userns=keep-id --user root -v "$PWD":/repo \
     docker.io/manjarolinux/base@sha256:bbf1f1d746f28e138eea610e140d2f28cbb5b7c5da2fbff034b883527aa604e9 \
     bash /repo/ci/update-sums.sh <pkgbase>
   ```
   Confira no `git diff` se só mudou o que era esperado.
3. **Uma biblioteca mudou de soname** (a `libjxl` foi da 0.12 para a 0.13, por
   exemplo): suba o `pkgrel` das receitas ligadas a ela. Recompilar sem subir
   o número não basta: o repositório mantém o pacote já publicado quando a
   versão é igual, e o pacman de quem já o tem não vê nada para atualizar.
   Pelo mesmo motivo, um pacote de teste feito na sua máquina deve ter um
   `pkgrel` menor que o oficial (`29.1` antes do `30`).
4. Compile como descrito acima e abra um PR. O CI compila só os diretórios
   alterados, ou todos quando `ci/` ou o workflow mudam.

## Observações por pacote

- **windowmaker**: mesmas flags de configure do Arch, mais `--enable-pango` e
  `--enable-res`, e as dependências `libxres`, `libxkbfile`, `libjxl.so` e
  `libarchive.so` (ver `analysis/02-x11-wmaker-dockapps.md`, seção 2.3). O
  `check()` roda o `make check` do upstream. As sonames (`libwraster.so.6`,
  `libWINGs.so.3`, `libWUtil.so.5`, `libWMaker.so.1`) são as mesmas da 0.96.0.
  Os 50 patches (`git format-patch` da branch `big-wm/missao-2026-11` do
  fork, um commit por mudança, mais o 0032, do `check()`, o 0033, do balão
  dos ícones de aplicativo, o 0034, do `wmcliphist` depois de reiniciar,
  o 0035, do balão dos programas GTK 4 em Python, o 0036, do papel de
  parede depois de reiniciar, o 0037, do balão sobre o menu de um dockapp,
  o 0038, do papel de parede no primeiro login, o 0039, das teclas que
  executam comandos, o 0040, dos avisos do compilador, o 0041, das
  janelas atrás dos painéis, o 0042, da Central de DockApps, o 0043, dos
  diálogos modais, o 0044, da coluna do Dock e do Clip na área útil, o 0045,
  dos atalhos no menu raiz, o 0046, da lupa no Wayland, o 0047, dos avisos
  no seletor de cores, o 0048, do clique no menu do F12, o 0049, do atalho
  de um item depois que o menu raiz é refeito, que derrubava a sessão, e o
  0050, dos eventos das extensões do X)
  vão do `setstyle` que mantém os caminhos absolutos das texturas (0001) ao
  Dock por monitor, aos dockapps acoplados, ao `IgnoreDecorationChanges`
  (0020-0021), aos catálogos de todos os domínios em pt_BR (0024-0027) e ao
  RandR (0030); o que servir a todos segue para o upstream.
- **wlmaker**: snapshot do `main` (0.9 em desenvolvimento: `wlmdock` como
  binário separado, `ext-foreign-toplevel-list-v1`, `ext-image-copy-capture-v1`,
  `cursor-shape-v1`, correções de vazamentos e travamentos). O `pkgver` segue o
  `git describe` (conferido em `prepare()`) e leva `epoch=1`, porque
  `0.8.r96` < `0.8.1` para o `vercmp`. Os submódulos `libbase` e `inih` entram
  como fontes separadas, fixadas nos commits registrados no `5576886`, e são
  ligados em `prepare()` com `git config submodule.<nome>.url` (padrão do
  Arch). Nova dependência de build: `librsvg` (exigida pelo CMake, usada só
  pelos exemplos). O `check()` roda os 30 testes do CTest.
  Os patches (`git format-patch` da branch `big-wm/protocols`, um commit por
  mudança, a enviar ao upstream) adicionam os protocolos `xdg-activation-v1`,
  `org_kde_kwin_server_decoration` (decoração do wlmaker nas janelas GTK3),
  `presentation-time`, `single-pixel-buffer-v1`, `xdg-foreign` v1/v2,
  `ext-idle-notify-v1`, `wlr-gamma-control`, `wlr-output-power-management`,
  `relative-pointer`, `wlr-virtual-pointer` e `virtual-keyboard`; corrigem o
  bloqueio de tela (sem foco de teclado quando um menu de bandeja estava
  aberto; bloqueio abandonado sem recuperação), o menu de clique direito que
  disparava o item sob o ponteiro num clique rápido e os dockapps que fechavam
  sem ponteiro no seat; e acrescentam a opção `--lazy_xwayland`.
  Também aproximam as janelas do Window Maker: duplo clique na barra de
  título enrola a janela (shade), "Miniaturize" funciona (botão, menu da
  janela e pedido do cliente; a janela volta pelo Alt+Tab ou ativação) e as
  janelas XWayland ganham o mesmo menu da janela.
  No Clip, `Clip.Dockapps` define a ordem dos dockapps (pelo nome do
  executável), que podem ser arrastados com Alt; a ordem fica salva em
  `~/.config/wlmaker/Dockapps.plist`. `Clip.Launchers` (mesmo formato dos
  lançadores do Dock) prende lançadores logo abaixo do Clip, mostrados por
  um segundo `wlmdock --clip`. O `AppID` dos lançadores é opcional (os
  `State.plist` da 0.8 não o tinham, e o `wlmdock` saía sem abrir).
  Janelas novas abrem centralizadas na área útil da saída sob o ponteiro
  (sem cobrir Clip, Dock e painéis; `WindowPlacement = Center`, como no
  Window Maker), e maximizar respeita a mesma área. O `wlmdock` e os
  dockapps saem limpos no logout (SIGTERM ou fim do compositor), sem core
  dump.
  Clique direito no Clip, num lançador do Dock ou do Clip e num dockapp (com
  Alt, ou na borda do quadrado) abre menus como os do Window Maker. Dock e
  Clip se arrastam para outro canto da tela (nunca os dois no mesmo canto),
  e a posição fica gravada em `~/.config/wlmaker/State.plist`. O `wlmdock`
  desenha com pixman por padrão (sem `WLR_RENDERER`), o que o faz aparecer
  também em VM e GPU onde o renderizador automático falhava.
  Como no Window Maker, o Dock tem um quadrado principal (logo do Big
  WindowMaker) que não pode ser removido: o menu dele muda o Dock de lado e
  restaura os lançadores padrão (os do `State.plist` do big-wm); o Clip
  também restaura os seus. Os menus aparecem em português.
  No dockapp de volume (`wlmmixer`), as barras coloridas acendem na
  proporção do volume, e clicar ou arrastar sobre elas ajusta o volume
  naquele ponto (no meio, 50%).
  Na 0.9 não há mais dock embutido e o `Config.plist` padrão não inicia o
  `wlmdock`: a configuração da sessão precisa colocá-lo (e o
  `wlmdock --clip`, se houver `Clip.Launchers`) no `Autostart`.
  Os `.desktop` dos dockapps e do `wlmdock` ganham `OnlyShowIn=wlmaker;`: na
  sessão X11 eles não abrem e apareciam no menu e no rofi.
- **big-dockapps**: num pacote split o `makepkg` não permite `pkgver` diferente
  por pacote. Por isso todos usam a data do commit fixado, que é maior que as
  versões do AUR. As versões upstream incluídas estão listadas no topo do
  `PKGBUILD`. A `libdockapp` (que não existe nos repositórios) entra no split
  porque `wmusic` e `wmcube` dependem dela. `wmclock`, `wmmemload` e `wmsystemtray` também
  entram: o servidor atual da BigLinux (`packages.biglinux.com.br`) não os
  tem mais, só o espelho antigo. Só o `wmix` continua vindo do BigLinux. O
  `wmnet` substitui o `wmnd`, ligado a uma `libsnmp` que não existe mais.
  `minidock`, `minicontrol`, `wmapmload` e `mountapp` não têm mais
  manutenção upstream e levam patches: `minidock` (GTK 2) e `minicontrol`
  (GTK 1.2) foram portados para GTK 3; `wmapmload` lê a bateria do
  `/sys/class/power_supply` em vez do `/proc/apm`; `mountapp` compila sem o
  configurador `mount.conf` (GTK 1.2) e só mostra os pontos de montagem
  `user` do `/etc/fstab` (para mídia removível, use o `wmudmount`). Os
  comandos padrão de `minidock` e `minicontrol` (`big-wm-open`, `WPrefs`,
  `systemctl poweroff`) ficam em `minidock.cf` e `minicontrol.cf`, fora dos
  patches.
  A segunda leva (`wmcalclock`, `wmtime`, `wmclockmon`, `wmtz`, `wmtop`,
  `wmfsm`, `wmmon`, `wmcliphist`, `wmgtemp`, `wmsun`, `wmcalc`, `wmpager`,
  `wmcpufreq`, `wmglobe` e `wmweather`) traz os dockapps mais conhecidos que
  faltavam: relógios e calendário, relógio mundial, processos, discos,
  temperatura, área de transferência, calculadora, paginador, frequência da
  CPU, globo e clima. Só três levam patch: `wmcpufreq` passa da
  `libcpufreq` (que não existe mais) para a `libcpupower` do `cpupower`,
  `wmglobe` compila com `-Werror=format-security` e `wmweather` passa `long`
  ao `curl_easy_setopt()`. O `wmglobe` liga na
  `libwraster`, cujas versões de símbolo diferem entre o nosso `windowmaker`
  e o do Manjaro: por isso o diretório tem `.ci-localdeps` com `windowmaker`.
  O `/etc/wmtzrc` do `wmtz` (arquivo `wmtzrc`) mostra UTC, Brasília, Lisboa,
  Nova York e Tóquio no lugar das datas julianas do upstream. Precisam de
  configuração ou de hardware: `wmweather` (código ICAO do aeroporto, ex.
  `wmweather -s SBGR -m`, e rede), `wmsun` (`-lat`/`-lon`, longitude
  positiva a oeste) e `wmcpufreq` (driver cpufreq: não abre em VM sem ele).
  A terceira leva (`cnslock`, `wmcore`, `wmifinfo`, `wmmatrix`, `wmmisc`,
  `wmtictactoe` e `wmwork`) é o que restava do repositório de dockapps que
  ainda funciona e não repete outro: luzes do teclado, uso por núcleo,
  endereços de rede, Matrix, usuários e carga, jogo da velha e cronômetro de
  trabalho. Cada um leva um patch: parados, acordavam o processador de 4 a
  150 vezes por segundo e agora esperam um evento ou o segundo seguinte (a
  chuva do `wmmatrix` é animação e continua); o `wmcore` e o `wmifinfo`
  escreviam fora da memória com mais de 20 núcleos ou 10 interfaces de rede; e
  o `wmwork` podia perder as horas anotadas com o disco cheio.
  O `wmusic` leva um patch próprio: segue o player MPRIS que está tocando (o
  primeiro da lista, muitas vezes o Firefox parado, escondia o player de
  verdade) e não congela mais quando o comando do player (`-c`, `xmms` por
  padrão) não abre um player MPRIS.
- **biglinux-livecd**: as dependências de execução só existem nos
  repositórios BigLinux, então o diretório tem `.ci-nodeps`: o CI compila sem
  resolver dependências e pula o teste de instalação.
- **onestepback-gtk-theme**: o `prepare()` ajusta só o `gtk-4.0/gtk.css`.
  Apaga a cor `text_view_bg`, para os terminais VTE (AshyTerm) ficarem
  translúcidos, e acrescenta o [`libadwaita.css`](onestepback-gtk-theme/libadwaita.css):
  com `GTK_THEME` definido o libadwaita não carrega a folha de estilo dele,
  e os aplicativos que usam `@window_bg_color`, `@popover_bg_color` ou
  `var(--window-bg-color)` no próprio CSS (Big Audio Player, Big Video
  Player, Big Recorder) abriam com o fundo transparente. O arquivo define
  essas cores e variáveis com os cinzas do tema, sem mudar nenhuma regra
  dele. Também tira o `;;` da linha 155 (`background-color: @darker_color;;`),
  que fazia o GTK 4 avisar "Empty declaration" em todo aplicativo. O
  [`libadwaita-widgets.css`](onestepback-gtk-theme/libadwaita-widgets.css)
  desenha, com o relevo do tema, as classes que só o libadwaita desenhava
  (`.card`, `.boxed-list`, `.pill`, `.suggested-action`, página de status,
  grupos de preferências, avisos, títulos...): sem ele os cartões do
  instalador do BigLinux sumiam.
  O `build()` gera o `OneStepBack-Dark` a partir do tema já ajustado: o
  [`dark.sed`](onestepback-gtk-theme/dark.sed) troca os três cinzas por
  cinza-escuros e dá ao texto (que o tema escreve com `@black_color`) uma
  cor clara própria, sem tocar no preto das sombras do relevo; o
  [`dark-gtk2.sed`](onestepback-gtk-theme/dark-gtk2.sed) faz o mesmo no
  GTK 2; o [`dark.css`](onestepback-gtk-theme/dark.css) acerta a barra de
  título fora de foco; e o ImageMagick reescurece as imagens dos controles
  (setas e caixas invertem, barras de rolagem escurecem). O `check()`
  confere cada troca.
- **wmcliphist** (big-dockapps): cinco patches o integram ao
  `big-wm-clipboard` do big-wm: histórico no banco dele (Super+V), CLIPBOARD
  que cola e UTF-8 (`clipboard-utf8`), a aplicação que copiou continua dona
  da seleção (`keep-the-owner`), só a última cópia volta quando o dono
  some, nunca um favorito (`last-copy`), e na sessão Wayland roda no
  XWayland sem publicar nada (`wayland-clipboard`). O `wmeyes` (1.2, MIT)
  vem do cache de distfiles do FreeBSD, com um patch para o C23.
- **wdm**: o upstream está parado desde 2012; a base é a 1.28 do Debian
  (sessão PAM aberta no processo pai, por causa do logind, entre outros).
  Os arquivos de configuração (`wdm-config`, `wdmLogin-config`, `Xsession`,
  `Wsession`, `wdm.pam`, `wdm.service`...) ficam no diretório, fora dos
  patches; o `check()` compila e roda `test-sessions.c` contra a lista de
  sessões. A ISO usa o `wdm-config` do pacote no sistema instalado e um
  próprio na live (iso-profiles).
- **libthunarx** e **libxfce4ui**: o `libthunarx` compila o Thunar inteiro
  num commit fixo da `master` (build reproduzível) e empacota só o que as
  extensões usam: a biblioteca, os cabeçalhos, o typelib do
  `thunarx-python`, as extensões de propriedades e de renomear e o "Enviar
  por email". Ele faz o papel do pacote `thunar` nas dependências dos plugins,
  por isso os dois não ficam instalados juntos. A `master` pede a
  `libxfce4ui` 4.21, que vem daqui com o mesmo soname da 4.20 do Manjaro.
- **gtk-nocsd**: vai no `LD_PRELOAD` da sessão do big-wm. Junto com o
  overlay da Steam, travava o `_v2-entry-point` do Steam Linux Runtime e os
  jogos não abriam; o patch faz a biblioteca se descarregar no lançador da
  Steam e nos processos sob ela, tirando do `LD_PRELOAD` só a si mesma.
- **qtstep-kvantum**: além das 25 variações do QTStep, o
  [`colors.OpenStepDark`](qtstep-kvantum/colors.OpenStepDark) gera pelo
  mesmo modelo o `QTStepOpenStepDark`, o OpenStep em cinza-escuro do modo
  escuro do Big WindowMaker (o `QTStepDark` do projeto tem fundo `#101010`,
  quase preto).

## Política

1. **Fontes fixadas.** Todo `source` aponta para um commit (`#commit=`) ou para
   uma tag cujo commit é conferido em `prepare()`, ou para um tarball de
   release. Todos têm `sha256sums` reais: o `makepkg` também calcula checksum
   de fontes git. `SKIP` não é aceito.
2. **Sem segredos no build.** O CI de build roda com `permissions: contents:
   read`, sem nenhum segredo, e só gera artefatos. Assinatura e publicação no
   repositório ficam num pipeline separado, com environment protegido.
3. **Actions e imagens fixadas.** Toda `uses:` é fixada por SHA completo, com a
   versão em comentário, e o Dependabot abre PRs de atualização. A imagem
   `manjarolinux/base` é fixada por digest e atualizada manualmente.
4. **makepkg sem root.** O build roda como usuário sem privilégios dentro do
   contêiner. Esse usuário só pode chamar o `pacman` via sudo, para instalar
   as dependências.
5. **namcap obrigatório.** O `namcap` roda no `PKGBUILD` e em cada pacote
   gerado. Os pacotes também são instalados no contêiner descartável, como
   teste de instalação.
6. **Patches pequenos e rastreáveis.** Patches ficam em `<pkgbase>/` e cada um
   deve apontar para o PR correspondente no upstream. Tema e configuração não
   entram como patch: ficam nos pacotes de configuração.

## Contribuir

- Correção num pacote: um commit por mudança, com `pkgrel` novo, `.SRCINFO`
  regenerada (`makepkg --printsrcinfo > .SRCINFO`) e checksums atualizados;
  o CI compila o diretório alterado e roda o `namcap`.
- Patch no Window Maker ou no wlmaker: o código vem dos ramos `big-wm/*` dos
  forks ([wmaker](https://github.com/big-windowmaker/wmaker),
  [wlmaker](https://github.com/big-windowmaker/wlmaker)), exportado com
  `git format-patch`; o que servir a todos também segue para o upstream.
- Problemas: [issues](https://github.com/big-windowmaker/packages/issues);
  guia: [CONTRIBUTING](https://github.com/big-windowmaker/.github/blob/main/CONTRIBUTING.md).

## Créditos

### Mantenedores do Big WindowMaker

- **Rafael Ruscher** — <rruscher@gmail.com> ([@ruscher](https://github.com/ruscher)):
  criação e manutenção do Big WindowMaker, empacotamento e patches de integração
- **Barnabé Di Kartola** — <barnabedikartola@gmail.com>

Nos pacotes de projetos de terceiros, os autores e mantenedores originais
continuam nas linhas `# Contributor:` e no campo `url`; o Big WindowMaker
mantém o empacotamento e os patches de integração.

### Agradecimentos especiais

- **Alfredo Kojima** — pelo [Window Maker](https://www.windowmaker.org/) e
  pelo legado que inspirou este projeto.
- **Philipp Kaeser** — pelo [wlmaker](https://github.com/phkaeser/wlmaker),
  que leva a inspiração do Window Maker ao Wayland.
- **Bruno Gonçalves** — pelo [BigLinux](https://www.biglinux.com.br/) e por
  suas contribuições ao ecossistema Linux.
- **Tales A. Mendonça** — pelas contribuições à
  [BigCommunity](https://communitybig.org).

## Licença

Os arquivos deste repositório (PKGBUILDs, scripts e configuração) seguem a
convenção do Arch Linux e estão sob a licença [0BSD](LICENSE). O software
empacotado mantém a licença do seu upstream, registrada no campo `license` de
cada pacote.

## In English

PKGBUILDs of the Big WindowMaker packages: Window Maker and wlmaker from
pinned upstream commits plus the Big WindowMaker patches, 40 curated
dockapps, wmpulsemixer, wmake-zones, the Sun Type 6 USB keyboard support,
the wdm login screen, the labwc of the recovery session, the Thunar extension
library (with libxfce4ui 4.21), gtk-nocsd, retro themes and the
live-session/installer package. Every push
builds the changed packages in a clean Manjaro container (makepkg with
`check()`, install test, namcap) and keeps them as CI artifacts used by the
ISO and the integration tests. Build any of them with `makepkg -si` as a
regular user. Maintainers: Rafael Ruscher and Barnabé Di Kartola; upstream
authors stay credited in each PKGBUILD. PKGBUILDs: 0BSD.

