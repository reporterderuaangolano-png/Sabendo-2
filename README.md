# Sabes ou Não Sabes? — Pacote de correcções

Este pacote contém os ficheiros web actualizados extraídos do APK fornecido e corrigidos para integração no projecto original Capacitor.

## Correcções incluídas
1. **Dificuldade por fase:** o gerador de perguntas passou a usar grupos diferentes por nível (iniciante, aprendiz, conhecedor, especialista e mestre). O gerador antigo misturava perguntas de vários graus.
2. **Áudio:** efeitos sonoros sintetizados localmente com Web Audio API para selecção, ajudas, resposta certa, resposta errada, avanço e vitória. Não exige internet nem ficheiros de áudio externos.
3. **Controlo de som:** botão para ligar/desligar som, com preferência guardada no dispositivo.
4. **Legibilidade:** contraste reforçado em perguntas, opções, respostas certas/erradas, prémios e mensagens.
5. **Enquadramento:** layout responsivo para ecrãs pequenos, médios e grandes; grelha e tabela de prémios adaptam-se ao telemóvel.
6. **Cache:** versão do service worker actualizada para evitar que o dispositivo continue a carregar os ficheiros antigos.

## Estrutura
- `www/` — ficheiros web actualizados.
- `INTEGRACAO.md` — passos para integrar no projecto original.
- `RELATORIO-TESTES.txt` — verificações feitas e limitações.

## Importante
Este ZIP **não é um APK compilado**. É o pacote de ficheiros corrigidos para substituir os ficheiros equivalentes no projecto original Capacitor e depois gerar/assinar um novo APK. O APK original não foi alterado porque editar directamente um APK assinado invalida a assinatura. O novo APK deve ser compilado no projecto Android original.
