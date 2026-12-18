# ImagicTheLauncher

**[Português](#português) · [English](#english)**

---

## Português

Launcher para Windows que junta num lugar só os ports de GTA VI para PC: o ranking da comunidade, as novidades e a instalação direto das releases oficiais de cada autor.

> Este repositório tem só o instalador do launcher e os arquivos públicos que ele lê. O código-fonte não é público.

### O que ele faz

- Mostra os ports com a nota, o FPS e o status que a comunidade reporta no [PortWatch](https://portwatch-vi.xyz/). Os dados são lidos direto do site deles, no seu PC.
- Instala e atualiza cada port a partir da página oficial de releases do autor no GitHub, conferindo o tamanho e o hash do arquivo.
- Avisa quando um port foi retirado pelo autor ou saiu do ar na fonte.
- Traz as novidades da cena.

### O que ele não faz

- **Não hospeda nenhum port.** Não espelha, não reempacota, não faz backup e não distribui.
- **Não tem arquivos do jogo.** Ele não contém, não baixa e não distribui nenhum arquivo do jogo. Você precisa ter a sua própria cópia.
- **Não tem servidor de download.** Todo download vai do seu PC direto à fonte original.
- **Não guarda cópia do que foi removido.** Se a fonte sai do ar, o port aparece como indisponível no launcher, e é isso.

### O que tem neste repositório

| Arquivo | O que é |
|---|---|
| `data/manifest.json` | O índice: cada port e o endereço do repositório oficial do autor. Só links. |
| `data/news.json` | As novidades que aparecem no launcher. Só texto e links. |
| Releases | O instalador do launcher. |

### Pedido de remoção

Você é autor de um port e não quer aparecer na lista? Ou é detentor de direitos? Abra uma [issue](../../issues) ou escreva para **imagicthemonkey@proton.me**. Tiramos o item da lista em até 48 horas pela lista de bloqueio, que vale para todo mundo sem precisar atualizar o launcher.

### Aviso

Projeto independente, sem vínculo com a Rockstar Games, a Take-Two Interactive, o PortWatch ou os autores dos ports. Grand Theft Auto, GTA e Rockstar Games são marcas dos seus donos. Cada port pertence ao seu autor e segue a licença dele. Use por sua conta e risco.

---

## English

A Windows launcher that brings the GTA VI PC ports together in one place: the community ranking, news, and installs straight from each author's official releases.

> This repository holds only the launcher installer and the public files it reads. The source code is not public.

### What it does

- Lists the ports with the score, FPS and status the community reports on [PortWatch](https://portwatch-vi.xyz/). The data is read straight from their site, on your PC.
- Installs and updates each port from the author's official GitHub releases page, checking file size and hash.
- Tells you when a port was retired by its author or went offline at the source.
- Brings you the scene's news.

### What it does not do

- **It hosts no ports.** No mirrors, no repacks, no backups, no redistribution.
- **It has no game files.** It does not contain, download or distribute any game file. You need your own copy.
- **It has no download server.** Every download goes from your PC straight to the original source.
- **It keeps no copy of removed content.** If the source goes offline, the port shows as unavailable, and that's it.

### What is in this repository

| File | What it is |
|---|---|
| `data/manifest.json` | The index: each port and the address of its author's official repository. Links only. |
| `data/news.json` | The news shown in the launcher. Text and links only. |
| Releases | The launcher installer. |

### Removal requests

Are you a port author who does not want to be listed, or a rights holder? Open an [issue](../../issues) or write to **imagicthemonkey@proton.me**. We remove the entry within 48 hours through the blocklist, which applies to every user without a launcher update.

### Disclaimer

Independent project, not affiliated with Rockstar Games, Take-Two Interactive, PortWatch or the port authors. Grand Theft Auto, GTA and Rockstar Games are trademarks of their owners. Each port belongs to its author and follows its own license. Use at your own risk.
