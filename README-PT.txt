MININT PREPARA CCK — PROJECTO ANDROID NATIVO

Este projecto é um invólucro Android nativo com WebView e ficheiros do MININT PREPARA incorporados em app/src/main/assets/www.
Não usa AppGeyser, anúncios ou SDK de conversão de terceiros.

FUNCIONAMENTO
- O banco de perguntas e a interface são carregados de ficheiros locais, portanto o estudo básico funciona sem internet.
- O progresso é guardado no armazenamento local da aplicação.
- Ligações externas (WhatsApp e fontes institucionais) abrem no navegador/aplicação apropriada e precisam de internet.
- Exportar/importar progresso usa o selector de ficheiros Android.
- A aplicação pede internet para abrir ligações externas, mas não depende de um servidor para mostrar as perguntas.

IDENTIDADE
Nome: MININT PREPARA CCK
Application ID: com.coragemchissola.minintprepara
Versão: 1.0 (code 1)
SDK mínimo: Android 6.0 (API 23)

COMO GERAR O APK
1. Num computador com Android Studio e Android SDK, abra esta pasta como projecto existente.
2. Aguarde a sincronização do Gradle e aceite a instalação dos componentes Android SDK solicitados.
3. Use Build > Build Bundle(s) / APK(s) > Build APK(s).
4. O APK de teste será criado em app/build/outputs/apk/debug/app-debug.apk.

IMPORTANTE
Este ZIP é o projecto-fonte Android pronto para compilar, não é ainda um APK assinado. O ambiente de criação desta conversa não tem Android SDK/Gradle instalado, por isso não foi possível compilar e testar o APK aqui. Para distribuir a outras pessoas, gere também um APK release assinado com a sua própria chave.

ALTERNATIVA SEM ANDROID STUDIO (GITHUB ACTIONS)
O ZIP inclui um workflow em .github/workflows/build-apk.yml. Coloque a pasta MININT_PREPARA_ANDROID e a pasta .github na raiz do repositório GitHub e envie as alterações. No GitHub, abra Actions, seleccione “Build MININT PREPARA APK” e execute “Run workflow” se não iniciar automaticamente. Quando terminar, abra a execução e descarregue o artefacto “MININT-PREPARA-CCK-APK”. O ficheiro dentro do artefacto é app-debug.apk. É um APK de teste, não uma versão release assinada para publicação na Play Store.
