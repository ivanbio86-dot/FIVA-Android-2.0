# FIVA — app Android

**Ferramenta Interativa de Vigilância Ambiental · Macuco/RJ**

Este é o projeto do app Android da FIVA. O app abre a FIVA (`app/src/main/assets/fiva.html`) em tela cheia, funciona sem internet e tem:
- GPS do aparelho;
- escolha de arquivos para importar;
- gravação dos arquivos salvos e exportados na pasta **Download/FIVA**;
- botão "voltar" do Android integrado: fecha janelas e painéis antes de sair do app.

## Como gerar o APK pelo GitHub (sem instalar nada)

1. Crie uma conta gratuita em https://github.com, se ainda não tiver.
2. Clique em **New repository**, dê o nome `FIVA-Android`, marque **Private** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**. Arraste **todo o conteúdo** desta pasta, incluindo a pasta `.github`, e clique em **Commit changes**.
   - Se a pasta `.github` não subir, clique em **Add file → Create new file**, digite o nome `.github/workflows/build.yml`, cole o conteúdo do arquivo de mesmo nome e salve.
4. Abra a aba **Actions**. A compilação "Compilar app FIVA (Android)" começa sozinha e leva de 5 a 10 minutos. Se ela não começar, clique nela e depois em **Run workflow**.
5. Quando ficar verde ✅, abra **Releases**, no lado direito da página inicial do repositório, e baixe o arquivo `FIVA-N.apk` **pelo celular**.
6. No celular, abra o arquivo baixado e permita **"Instalar apps desconhecidos"** para o navegador ou para o gerenciador de arquivos. O Play Protect pode exibir um aviso porque o app não vem da Play Store. Toque em **Instalar mesmo assim**.

## Atualizar o app

Troque o arquivo `app/src/main/assets/fiva.html` por uma versão nova da FIVA, para celular, e faça o commit. O GitHub gera um APK novo, com número de versão maior. Instale por cima do anterior: **os dados ficam**, porque todas as versões são assinadas com a mesma chave (`app/fiva-release.jks`).

> Guarde o repositório como **privado**: a chave de assinatura está nele. Se a chave mudar, o Android exige desinstalar o app antigo, e os dados guardados nele se perdem. Antes de qualquer reinstalação, use **Salvar** dentro do app.

## Dados

- Os marcadores e as edições ficam guardados **dentro do app**. Para levá-los a outro aparelho ou fazer backup, use **💾 Salvar**: o HTML gerado vai para Download/FIVA e abre no PC ou em outro celular.
- O satélite e o relevo baixados para uso offline também ficam no app. Baixe-os uma vez, com Wi-Fi.
