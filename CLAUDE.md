# Quem Sou Eu? — contexto do projeto

Jogo de festa "Quem Sou Eu?": o celular fica **deitado na testa**, os amigos dão dicas e a pessoa
inclina a tela **pro chão (acertou)** ou **pro teto (pulou)**. Mesmo autor e mesma estrutura do
`impostor` (github.com/galmeida58365-creator/impostor).

O código foi recuperado do APK original (v1.0, `br.quemsoueu.app`): o `index.html` é o mesmo do APK;
a `MainActivity`, o manifest e os recursos foram refeitos a partir dele.

## Estrutura
```
.github/workflows/build.yml   # push na main -> gradle assembleRelease -> Release v1.<run_number> com QuemSouEu.apk
app/build.gradle              # AGP 8.5.2, compileSdk/targetSdk 34, minSdk 24, Java 17
app/quemsoueu.keystore        # keystore fixo (senha quemsoueu123, alias quemsoueu)
app/src/main/
  AndroidManifest.xml         # sensorLandscape (sempre deitado), VIBRATE, tema "Jogo" em tela cheia
  java/br/quemsoueu/app/MainActivity.java
  assets/index.html           # O JOGO INTEIRO ESTÁ AQUI
  res/                        # ícone adaptativo (ic_launcher + ic_launcher_frente) e estilos.xml
```
Não tem `gradlew`: o workflow usa o Gradle 8.7 da action.

## App Android (casca)
- `WebView` com JS e DOM storage, carrega `file:///android_asset/index.html`.
- Tela sempre deitada (`sensorLandscape`) e em tela cheia imersiva (`telaCheia()`).
- Ponte JS `AndroidApp.telaLigada(bool)`: mantém a tela acesa durante a rodada.
- Botão voltar chama `window.onAndroidBack()`; se não devolver `true`, o app fecha.

## O jogo (`index.html`)
- HTML + CSS + JS puro, sem build. Fontes Lilita One + Nunito embutidas em base64 entre
  `/* FONTES:INICIO */` e `/* FONTES:FIM */` — não mexer nesses blocos.
- Ícones são `<symbol>` SVG no fim do body, usados com `<use href="#i-nome">`. Sem emoji.
- Telas (`<section class="tela">`): `#inicio` (tempo, opções, grade de categorias) → `#preparar`
  (coloque na testa + 3, 2, 1, VAI!) → `#jogo` (palavra gigante, barra de tempo) → `#fim`
  (acertos, recorde, lista de palavras). Janelas: `#modalSair` (pausa) e `#modalComo`.
- `estado`: inicio | contagem | jogando | pausado | acabou | fim.

### Sensor
- Inclinação = `asin(cos(beta)·cos(gamma))` do `deviceorientation` (+90 tela pro teto, −90 pro chão);
  reserva por `devicemotion` (gravidade) se não vier orientação.
- No "VAI!" mede a posição reta (`CALIBRAR_MS`); gesto conta a partir de `GRAUS_GESTO` (35°) e
  precisa voltar abaixo de `GRAUS_NEUTRO` (15°) antes do próximo. Ajustes no topo do script.
- Sem sensor por `SEM_SENSOR_MS` → liga o modo toque sozinho e avisa.
- Modo toque: metade direita = acertou, esquerda = pulou. No computador: setas → / ←.

### Palavras (`const CATEGORIAS`)
- `{ id, nome, icone, cor, palavras: [...] }`. 9 categorias, 445 palavras:
  Animais 50 · Objetos 49 · Comidas 50 · Profissões 49 · Personagens famosos 54 ·
  Famosos do Brasil 48 · Filmes e séries 48 · Lugares 49 · Ações pra mímica 48.
- "Geral" é montada sozinha juntando todas (sem repetir).
- Baralho por categoria: não repete palavra até a lista acabar (só em memória).

### Salvo no localStorage (sempre com try/catch)
- `qse-config`: tempo, som, vibrar, toque. `qse-recordes`: recorde por categoria.

## Visual
Fundo `#14161d`, superfície `#1e212b`, amarelo `#ffd23f`, verde `#2ed573` (acertou),
laranja `#ff7f3f` (pulou), vermelho `#ff4757` (tempo). Botões com sombra de botão físico.
Layout pensado pra paisagem; tem fallback em retrato pro navegador.

## Como testar
- Abrir o `index.html` no navegador em paisagem (~844×390). `window.__qse` expõe estado, `R`,
  `Sensor`, `CATEGORIAS` e `config` pros testes.
- Playwright: clicar numa `.cartao`, esperar `__qse.estado === 'jogando'`, responder com setas
  ou com `#zonaAcertar`/`#zonaPular` (modo toque), ou disparar `deviceorientation` falso.
  Esperar o tempo acabar e conferir a tela `#fim`. Nenhum erro no console.

## Regras pra continuar
- Tudo num único `index.html`, offline, sem dependências externas.
- Português do Brasil, informal, frases curtas.
- Testar o fluxo completo antes de dar push.
- A cada release, aumentar `versionCode` e `versionName` em `app/build.gradle`
  (`versionName` = número do próximo Release do Actions) e mandar o link direto do APK:
  `https://github.com/galmeida58365-creator/quem-sou-eu/releases/download/v1.N/QuemSouEu.apk`
- Commits em português.
