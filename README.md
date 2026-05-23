# Arch Update Center

Atualizador de sistema para Arch Linux e distribuições base Arch, com interface gráfica inspirada no Windows Update, KDE Plasma e Mission Center.

> Versão atual: v0.1.0-alpha  
> Estado: teste público inicial

## Objetivo

O Arch Update Center foi criado para oferecer uma interface simples e amigável para:

- verificar atualizações do sistema
- separar atualizações oficiais, AUR e Flatpak
- atualizar o sistema com confirmação
- mostrar logs da atualização
- indicar quando reinicialização é necessária
- exibir status básico do sistema

## Sistemas recomendados

Testado inicialmente em:

- CachyOS
- KDE Plasma
- Wayland
- base Arch Linux

Também deve funcionar em outras distribuições base Arch, como:

- Arch Linux
- EndeavourOS
- Garuda Linux

## Dependências recomendadas

No sistema do usuário:

```bash
sudo pacman -S pacman-contrib polkit flatpak
