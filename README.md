# Galinha Assada: Açaí & Peixe

Jogo de labirinto no estilo arcade, com a pegada do Pac-Man: a galinha corre
pelos corredores atrás de açaí e peixe enquanto os gatos tentam te pegar.

O mesmo `index.html` roda no navegador, no celular e dentro do app Android (que
é só um WebView com um pontinho de ponte para gamepad Bluetooth). Tem modo de
**dois jogadores no mesmo aparelho**: P1 no WASD e P2 nas setas (ou duas
bolinhas na tela), com vidas, pontos e itens compartilhados.

## Estrutura

| Caminho | O que é |
| --- | --- |
| `index.html` | o jogo inteiro (HTML + CSS + JS num arquivo só) |
| `manifest.webmanifest` | manifesto do PWA |
| `sw.js` | service worker (cache offline do PWA) |
| `icons/` | ícones do PWA e do launcher |
| `android/` | empacotamento Android (sem Gradle) |
| `fdroid/` | metadata do app para o repositório F-Droid |
| `.github/workflows/` | CI (testes + build do APK) |

## Rodar no navegador

Abra `index.html` num navegador. Para testar com gamepad Bluetooth no
computador, o Chrome funciona; no celular use o app Android.

## Testes

O jogo roda em Node com um DOM mínimo, sem navegador e sem rede:

```bash
node test/harness.js   # 70 verificações (curva, capítulos, receitas, 2 jogadores, ciclo do jogo, robustez)
node test/bugs.js      # stress: 50 fases, invariantes e o atualizador
```

O `harness.js` cobre o modo Zen (dificuldade nova, ciclo do menu, HUD, morte
sem perder vida, chefe e clone continuam valendo), o coop de dois jogadores no
mesmo aparelho, a regressão das outras dificuldades e a robustez (skin do gato
por presença, escape de HTML no ranking, servidor online só http(s), datas da
sequência, validação do conteúdo antes de gravar no app). O `bugs.js` roda 50 fases no normal e no Zen, checa
posições/NaN/velocidade, se a vida nunca fica negativa e o fluxo de atualização
(consulta barata, URL válida e download do jogo novo).

## Ranking online

O placar online usa um servidor HTTP próprio, exposto publicamente por
Tailscale Funnel em `https://iptv-srv.tail045fd4.ts.net/galinha` (padrão em
`ONLINE_SERVER_DEFAULT`, em `index.html`). O endereço pode ser trocado no
CONFIG do jogo ("Servidor online").

O app Android precisa da permissão `INTERNET` (e `ACCESS_NETWORK_STATE`) para o
WebView falar com o servidor — sem elas nenhuma requisição sai do app e o
ranking fica em "Offline (sem ranking online)". As chamadas ao servidor têm
timeout de 7 s, para a tela não ficar presa em "Carregando ranking online...".

Para ver o que o jogo fala com o servidor, conecte o aparelho por adb e rode:

```bash
adb logcat -s GalinhaJS:D
```

## Gerar o APK Android

O APK é montado sem Gradle (aapt2 + javac + d8 + apksigner), o que deixa o
build rápido e sem download de dependências:

```bash
./android/build.sh
```

Sai em `apk/galinha-assada.apk`.

A versão vem de [`android/version.properties`](./android/version.properties)
(`versionCode` / `versionName`) e é a mesma usada pelo CI — assim, publicar duas
vezes o mesmo código não cria versão nova. **Ao mudar o jogo, suba o
`versionCode`** (sempre maior que o anterior). Sem o arquivo, o script volta ao
modo antigo (minutos desde 1970).

Requisitos: JDK 17+, Android SDK com `platforms/android-34` e `build-tools`, e
`zip`/`unzip`. O script usa `ANDROID_HOME` (ou `~/android-sdk`).

O keystore de assinatura (`android/galinha.keystore`) **não** fica no
repositório. O script cria um novo se ele não existir, mas a assinatura precisa
ser sempre a mesma — senão o Android não aceita a atualização por cima do app
já instalado. No CI a chave vem do secret
`FDROID_GALINHA_KEYSTORE_BASE64` e a senha do secret
`FDROID_GALINHA_KEYSTORE_PASS` (variável de ambiente `KS_PASS`).

## CI

O workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) roda em push/PR:

- **testes**: `node test/harness.js` e `node test/bugs.js` (sem navegador/rede);
- **apk**: compila `apk/galinha-assada.apk` com `android/build.sh` e salva como
  artefato (só validação — a assinatura oficial sai no passo de publicação).

## Publicar no repositório F-Droid

Este projeto saiu do repositório do SeguroTurbo e agora é um repositório
independente (histórico preservado, com `git subtree split`).

O metadata do app passou a viver aqui:
[`fdroid/br.com.galinhaassada.yml`](fdroid/br.com.galinhaassada.yml) (aponta
para este repo e fica em sincronia com `android/version.properties` — o mesmo
`versionCode`/`versionName` dos dois, senão a publicação para).

O repositório F-Droid publicado (`cleberleonheart-maker/seguraturbo-fdroid`, no
GitHub Pages) é **compartilhado** com o SeguroTurbo e os apps parceiros (Pulsa
e Bússola): o índice é assinado e gerado com os quatro apps juntos, então a
publicação continua coordenada pelo workflow **Publicar repo F-Droid** do
SeguroTurbo — ele clona o `main` deste repo, compila o APK aqui (com a chave
oficial) e republica tudo. Este repo é a fonte da versão
(`android/version.properties`) e do metadata (`fdroid/`). Guia:
[`docs/F-DROID.md`](https://github.com/cleberleonheart-maker/Seguroturbo/blob/main/docs/F-DROID.md).

Para publicar: suba o `versionCode` em `android/version.properties` **e** o
`CurrentVersion`/`CurrentVersionCode` em `fdroid/br.com.galinhaassada.yml`
(precisam bater), dê push no `main` e dispare o workflow no SeguroTurbo.

Os segredos da publicação ficam no repo do SeguroTurbo (quem publica):
`FDROID_GALINHA_KEYSTORE_BASE64`/`FDROID_GALINHA_KEYSTORE_PASS` (chave do APK),
`FDROID_REPO_KEYSTORE_BASE64`/`FDROID_REPO_KEYSTORE_PASS` (chave do índice) e
`FDROID_PAGES_TOKEN` (push no Pages).

## Licença

GPL-3.0-only, igual ao resto deste repositório.
