# Integração no projecto Capacitor original

1. Faça uma cópia de segurança do projecto actual.
2. No projecto original, substitua a pasta `www` pelo conteúdo da pasta `www` deste pacote. Se o projecto usar `webDir: "www"` no `capacitor.config`, mantenha esse caminho.
3. Execute `npx cap sync android`.
4. Abra a pasta Android no Android Studio e gere um novo APK (Build > Build Bundle(s) / APK(s) > Build APK(s)).
5. Instale o APK num telemóvel e teste todas as fases, as ajudas, o som e o layout em ecrãs pequenos.
6. Teste multiplayer com o servidor real configurado; este pacote não cria nem hospeda o backend multiplayer.

Se o projecto original tiver alterações posteriores às incluídas no APK analisado, faça a integração por comparação em vez de substituir indiscriminadamente os ficheiros.
