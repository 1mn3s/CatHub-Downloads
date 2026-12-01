# CatHub — Downloads

Baixe o CatHub para Windows, Linux ou Android. Os arquivos estão disponíveis ao público e não exigem conta no GitHub.

## Baixar a versão 1.2.0

| Sistema | Download |
| --- | --- |
| Windows 64 bits | [Baixar instalador .exe](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/CatHub-1.2.0-windows-x64-setup.exe) |
| Windows portátil | [Baixar versão portátil .exe](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/CatHub-1.2.0-windows-x64-portable.exe) |
| Android | [Baixar APK](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/CatHub-1.2.0-android.apk) |
| Linux AppImage | [Baixar AppImage](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/CatHub-1.2.0-linux-amd64.AppImage) |
| Debian / Ubuntu | [Baixar pacote .deb](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/CatHub-1.2.0-linux-amd64.deb) |
| Arch Linux | [Baixar pacote pacman](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/CatHub-1.2.0-archlinux-x86_64.pkg.tar.zst) |

[Versão mais recente e notas de lançamento](https://github.com/1mn3s/CatHub-Downloads/releases/latest) · [Conferir SHA-256](https://github.com/1mn3s/CatHub-Downloads/releases/download/v1.2.0/SHA256SUMS.txt)

## Instalar

- **Windows:** execute o instalador e escolha a pasta de instalação. A versão portátil pode ser executada diretamente.
- **Android:** abra o APK no aparelho e autorize a instalação pelo navegador ou gerenciador de arquivos quando solicitado.
- **Linux:** use o pacote correspondente à sua distribuição. No AppImage, conceda permissão de execução antes de abrir.

O instalador Linux também pode ser baixado e executado no terminal, sem login:

```bash
curl -fL https://github.com/1mn3s/CatHub-Downloads/releases/latest/download/install-linux.sh -o install-linux.sh
bash install-linux.sh
```

O script escolhe o pacote da distribuição e verifica seu SHA-256 antes da instalação. Aceita também `--arch`, `--deb` e `--appimage`.

## Sobre a versão 1.2.0

O chat inclui integração opcional com Google Gemini, além dos modelos locais. Para usar Gemini, configure uma chave própria no backend; cotas e cobrança pertencem ao projeto Google escolhido.

Este repositório reúne instaladores, checksums e notas de versão. Antes de atualizar, faça backup dos seus dados.
