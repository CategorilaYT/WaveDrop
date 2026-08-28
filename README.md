See LICENSE for software licensing terms.
See NOTICE for third-party components.
See SECURITY.md for security vulnerability reports.
See TRADEMARK.md for branding and identity rules.

DOWNLOAD ➡️➡️➡️ https://wavedropmobile.lovable.app

# WaveDrop

**WaveDrop — Converta. Leve com você.**

> Aplicativo Android para análise e processamento local de mídias autorizadas, utilizando **yt-dlp** e **FFmpeg** diretamente no dispositivo.

**Versão:** Beta 01
**Versão Android:** 1.0
**Desenvolvedor:** By Thiago Batista
**Plataforma:** Android 8.0+
**Tecnologia:** Kotlin + Jetpack Compose

---

## 📱 Sobre o projeto

O **WaveDrop** é um aplicativo Android desenvolvido para facilitar a análise, conversão e processamento local de mídias a partir de URLs compatíveis.

O processamento é realizado diretamente no aparelho utilizando ferramentas open source, sem necessidade de um servidor próprio para executar as operações principais.

O projeto está atualmente em **fase Beta**, portanto algumas funcionalidades e comportamentos ainda podem receber melhorias.

---

É proibido:

- Redistribuir uma versão modificada do WaveDrop apresentando-a como oficial;
- Remover ou alterar os créditos do desenvolvedor;
- Alterar a identidade visual ou o nome do aplicativo e distribuí-lo como WaveDrop oficial;
- Inserir código malicioso, rastreamento, anúncios ou outras funcionalidades e atribuir a versão ao projeto original;
- Distribuir APKs modificados usando a identidade do WaveDrop sem autorização.

Versões modificadas para fins pessoais, estudo ou desenvolvimento devem ser claramente identificadas como **não oficiais** e não devem ser apresentadas como uma versão publicada pelo desenvolvedor original.

> **Importante:** o Beta 01 ainda não possui um sistema avançado de proteção contra APKs modificados. Portanto, estas regras representam a política de distribuição do projeto, e não uma garantia técnica de que o APK não possa ser modificado.

### Como identificar uma versão oficial

Sempre confira:

- Nome: **WaveDrop**
- Desenvolvedor/crédito: **By Thiago Batista**
- Repositório oficial do projeto;
- Versão informada pelo desenvolvedor;
- Origem do APK.

No futuro, versões release poderão utilizar assinatura própria e mecanismos adicionais de verificação de integridade para facilitar a identificação de versões oficiais.


⚠️ Aviso do Google Play Protect

Durante os testes, o Android/Google Play Protect pode exibir avisos ao instalar o `WaveDrop.apk`.

Isso pode acontecer porque o APK de desenvolvimento:

- é um APK de debug;
- é instalado fora da Google Play Store;
- utiliza uma assinatura de desenvolvimento;
- ainda não possui a distribuição e assinatura de uma versão oficial publicada.

Esse aviso **não significa automaticamente que o WaveDrop contenha vírus**, mas também não deve ser interpretado como uma garantia de segurança.



## ✨ Funcionalidades

### 🔎 Análise de mídia

* Análise de URLs do YouTube
* Identificação do título
* Duração da mídia
* Thumbnail
* Formatos disponíveis
* Informações de vídeo e áudio

### 🎵 Áudio

* Conversão/download em MP3
* Processamento local utilizando FFmpeg
* Salvamento automático na pasta:

```text
Music/WaveDrop
```

### 🎬 Vídeo

* Download em MP4
* Seleção de qualidade
* Suporte a qualidades de **144p até 2160p**, quando disponíveis
* Suporte a vídeo e áudio separados
* Merge utilizando FFmpeg
* Salvamento automático na pasta:

```text
Movies/WaveDrop
```

### 📥 Gerenciamento de downloads

* Fila de downloads
* Progresso em tempo real
* Cancelamento de downloads
* Notificações de progresso
* Notificações de conclusão
* Notificações de erro
* Histórico local de downloads

### ⚙️ Aplicativo

* Interface desenvolvida com Jetpack Compose
* Navegação entre:

  * Início
  * Downloads
  * Configurações
* Processamento local
* Atualização do yt-dlp em runtime

---

## 🛠️ Tecnologias

O WaveDrop foi desenvolvido utilizando:

* **Kotlin**
* **Jetpack Compose**
* **Android SDK**
* **yt-dlp**
* **youtubedl-android**
* **FFmpeg**
* **MediaStore**
* **Gradle**

---

## 📦 Dependências principais

```text
io.github.junkfood02:youtubedl-android:0.18.1
io.github.junkfood02:youtubedl-android:ffmpeg:0.18.1
```

O runtime do **yt-dlp** é atualizado pelo próprio aplicativo quando necessário.

---

## ▶️ yt-dlp

O WaveDrop utiliza o yt-dlp como mecanismo de análise e processamento de URLs compatíveis.

Versão utilizada durante o desenvolvimento/testes:

```text
yt-dlp 2026.08.19
```

O aplicativo utiliza o canal oficial **Stable** para atualização:

```kotlin
YoutubeDL.UpdateChannel.STABLE
```

### ⚠️ Limitações do YouTube

Alguns vídeos podem ser recusados temporariamente pelo YouTube com mensagens como:

```text
Sign in to confirm you're not a bot
```

Esse comportamento pode depender de fatores externos, como:

* Sessão
* Rede
* Endereço IP
* Cookies
* Limitações temporárias
* Alterações nos mecanismos do YouTube

O WaveDrop **não coleta cookies automaticamente**, não realiza bypass de CAPTCHA e não falsifica autenticação de usuários.

---

## 🔐 Privacidade

O processamento principal do WaveDrop acontece localmente no dispositivo.

O aplicativo não precisa de um servidor próprio para realizar as operações principais de análise e processamento.

O projeto não foi desenvolvido para coletar automaticamente credenciais ou cookies de contas do usuário.

---

## 📁 Armazenamento

Os arquivos processados são armazenados utilizando o armazenamento do Android:

### Música

```text
Music/WaveDrop
```

### Vídeos

```text
Movies/WaveDrop
```

O aplicativo utiliza o **MediaStore** para integração com o armazenamento do Android.

---

## 📜 Histórico

O WaveDrop mantém um histórico local dos downloads realizados.

O histórico permite acompanhar informações relacionadas aos arquivos processados anteriormente sem depender de um servidor externo.

---

## ❓ FAQ

### O que significa Beta 01?

**Beta 01** é a primeira versão beta identificada do WaveDrop.

O aplicativo já possui suas principais funcionalidades implementadas, mas ainda pode receber correções, melhorias de desempenho e novos recursos antes de uma versão estável.

### O WaveDrop precisa de servidor?

Não.

O processamento principal é realizado diretamente no dispositivo Android.

Um backend pode ser utilizado futuramente para funcionalidades adicionais, mas não é necessário para o funcionamento básico do aplicativo.

### Posso instalar o WaveDrop em outro celular?

Sim.

Durante o desenvolvimento, o aplicativo foi instalado e testado em mais de um dispositivo Android.

Para testes utilizando o APK de debug:

1. Transfira o `app-debug.apk` para o celular.
2. Abra o arquivo.
3. Permita a instalação de aplicativos de fontes desconhecidas, caso solicitado.
4. Instale o aplicativo.
5. Abra o WaveDrop.

### O APK atual é de debug?

Sim.

O APK utilizado durante o desenvolvimento é um **APK de debug**, destinado principalmente a testes.

Para distribuição pública, recomenda-se gerar uma versão **Release** assinada.

---

## 🔨 Compilação

O projeto utiliza Gradle.

### Compilar o APK de debug

No diretório do projeto:

```powershell
.\gradlew.bat assembleDebug
```

O APK será gerado em:

```text
app\build\outputs\apk\debug\app-debug.apk
```

### Gerar o APK Release

```powershell
.\gradlew.bat assembleRelease
```

Saída esperada:

```text
app\build\outputs\apk\release\app-release.apk
```

> Para distribuição pública, o APK/AAB Release deve ser assinado com uma chave de assinatura apropriada.

---

## 🧪 Testes

Estado atual da validação:

```text
15 testes executados
15 aprovados
0 falhas
```

Também foram realizados testes físicos em dispositivos Android, incluindo:

* análise de URLs;
* identificação de mídia;
* downloads;
* processamento de áudio;
* processamento de vídeo;
* armazenamento;
* notificações;
* histórico;
* troca de URLs;
* gerenciamento de estado;
* execução em diferentes dispositivos.

---

## 📱 Ambiente de teste

Um dos dispositivos utilizados durante a validação:

```text
Samsung SM-A346M
```

APK de debug validado:

```text
~201 MB
```

---

## 📦 APK

Durante o desenvolvimento, o APK de debug pode ser encontrado em:

```text
app/build/outputs/apk/debug/app-debug.apk
```

O APK de debug **não deve ser considerado uma versão final de distribuição**.

---

## ⚖️ Aviso de uso

O WaveDrop é uma ferramenta de processamento local.

**Utilize o aplicativo somente com mídias que você tenha autorização para baixar, processar ou converter, respeitando os direitos autorais, os termos de serviço das plataformas utilizadas e a legislação aplicável.**

O desenvolvedor não incentiva a violação de direitos autorais ou a utilização indevida da ferramenta.

---

## 📄 Licenciamento

Este projeto utiliza componentes de terceiros, incluindo:

* yt-dlp
* youtubedl-android
* FFmpeg

Cada componente possui seus próprios termos e licenças.

Antes de distribuir o WaveDrop publicamente, verifique e cumpra as respectivas licenças e obrigações de distribuição.

---

## Desenvolvedor

**By Thiago Batista**

WaveDrop — **Beta 01**

> Converta. Leve com você. 🌊

---

## Roadmap

Algumas ideias para futuras versões:

* [ ] Melhorias na interface
* [ ] Mais opções de qualidade
* [ ] Melhor gerenciamento de fila
* [ ] Melhor tratamento de erros
* [ ] Configurações adicionais
* [ ] Página oficial do projeto
* [ ] Sistema de atualização
* [ ] Versão Release pública
* [ ] Publicação em loja de aplicativos
* [ ] Melhorias de desempenho
* [ ] Mais formatos de processamento

---

## Status do projeto

**🟢 Beta — Em desenvolvimento ativo**

O WaveDrop funciona atualmente e já passou por testes em dispositivos Android reais, mas continua recebendo melhorias antes de ser considerado uma versão estável.
