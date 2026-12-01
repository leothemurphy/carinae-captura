# Carinae Captura

Fotografias do ecrã (ecrã inteiro, uma região, a janela ativa ou com temporizador), com um editor para riscar, escrever, apontar e tapar detalhes, e gravação de vídeo do ecrã com som.

Faz parte do **CarinaeOS** (https://carinae-os.pt), mas funciona em qualquer distribuição Linux com o Python 3 e o PySide6 (Qt 6).

## Instalar

```bash
git clone https://github.com/leothemurphy/carinae-captura
cd carinae-captura
bash instalar.sh
```

O `instalar.sh` usa o gestor de pacotes da sua distribuição (apt, dnf, pacman ou zypper) para o que faltar e, se a distribuição não tiver o PySide6, instala-o pelo pip.

Para tirar: `bash desinstalar.sh` (as suas definições ficam).

## Usar

- **Captura de ecrã** aparece no menu de aplicativos (com "Tirar daqui a 1 s" e "Gravar o ecrã").
- No terminal: `carinae-captura` (ecrã inteiro), `carinae-captura regiao`, `carinae-captura janela`, `carinae-captura tempo 5`, `carinae-captura gravar` / `carinae-captura parar`.
- Ligue a tecla **Print** a `carinae-captura regiao` nos atalhos de teclado do seu ambiente.
- As imagens vão para *Imagens › Capturas de tela* e os vídeos para *Vídeos › Gravações de tela*.

**Onde funciona:** X11 (qualquer ambiente) — tudo. Wayland: GNOME e KDE — fotografias (pelo portal do sistema; a 1.ª vez o sistema pede autorização); Sway, Hyprland e outros com wlroots — fotografias (grim) e gravação (wf-recorder); CarinaeOS — tudo.

## Testado

A cada mudança, o GitHub instala-o em Debian 13, Ubuntu 24.04, Fedora, Arch e openSUSE Tumbleweed (separador *Actions*).
