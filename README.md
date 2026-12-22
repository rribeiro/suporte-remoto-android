# Suporte remoto para Android

O [RustDesk](https://github.com/rustdesk/rustdesk) oficial para Android, com o servidor de suporte já gravado: a pessoa instala e não configura nada.

**Baixar:** [Suporte-Remoto.apk](../../releases/latest/download/Suporte-Remoto.apk), para celulares e tablets de 64 bits.

## O que muda em relação ao oficial

Duas linhas de `libs/hbb_common/src/config.rs`: o endereço do servidor e a chave **pública** dele. A troca está no passo "Gravar o servidor e a chave" de [android.yml](.github/workflows/android.yml).

Este projeto não é do RustDesk nem é apoiado por ele.

## Atualizar a versão

1. Em `android.yml`, troque `VERSAO`.
2. Compare as versões das ferramentas (Flutter, Rust, NDK, vcpkg) com `bridge.yml` e `flutter-build.yml` da mesma versão do RustDesk.
3. Envie a mudança. O GitHub compila, assina e publica sozinho.

## Assinatura

O Android só aceita uma atualização assinada com a mesma chave da versão instalada. Ela fica em dois segredos do repositório: `ANDROID_CHAVE` (arquivo `.p12` em base64) e `ANDROID_SENHA`. Sem a chave, quem já instalou precisa desinstalar antes de receber uma versão nova.

## Licença

[AGPL-3.0](https://github.com/rustdesk/rustdesk/blob/master/LICENCE), a mesma do RustDesk. O código-fonte completo de cada versão acompanha a publicação, em `codigo-fonte.tar.gz`.
