# Correcções aplicadas — Sabes ou Não Sabes V5

## Base utilizada
Foi utilizado o projecto completo `Sabes-ou-Nao-Sabes-V5-GitHub-Pronto` enviado pelo utilizador. A estrutura original foi preservada: `src`, `www`, `server.mjs`, `electron`, `scripts`, `tests`, `docs`, `deploy`, `assets`, `codemagic.yaml`, `Dockerfile`, `docker-compose.yml` e configurações.

## Alterações
- `src/app.js`: selecção de geradores de perguntas por faixa de fase, efeitos sonoros locais via Web Audio API e controlo persistente de som.
- `src/index.html`: botão de som no cabeçalho.
- `src/styles.css`: contraste de texto e opções, estados seleccionados/certos/errados, legibilidade de mensagens, dimensões adaptáveis e enquadramento mobile-first.
- `www/`: regenerada pelo script oficial `scripts/build.mjs`, mantendo a cópia de produção alinhada com `src` e renovando a versão da cache offline.

## Progressão aplicada
- Perguntas 1–4: faixa inicial.
- Perguntas 5–8: faixa fácil.
- Perguntas 9–12: faixa intermédia.
- Perguntas 13–16: faixa avançada.
- Perguntas 17–20: faixa mais exigente; a pergunta final continua a respeitar o tema escolhido.

A separação é feita por grupos de geradores existentes no motor. Não é uma certificação editorial individual de cada pergunta; a revisão pedagógica integral das 6.000 perguntas deve ser uma etapa própria.

## Validação executada
- `node --check src/app.js`: passou.
- `node scripts/build.mjs`: passou; `www` regenerada.
- `npm test`: todos os testes existentes passaram, incluindo smoke test de 6.000 perguntas válidas, configuração, recursos e simulação de configuração nativa Android/iOS.

## Limitações
- Não foi gerado APK/IPA nesta execução.
- Não foi testado num dispositivo físico.
- O áudio usa Web Audio API; em dispositivos móveis o áudio só inicia depois de uma interacção do utilizador, conforme as regras dos navegadores.
- Multiplayer e ranking continuam a depender do servidor configurado em `server.mjs`; não foram removidos nem substituídos.
