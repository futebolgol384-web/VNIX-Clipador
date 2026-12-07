# VNIX Clipador

App Android de clipes, legendas e split-screen (Kotlin + Compose + Media3).

---

## APK pronto para testar

O build mais recente que funcionou está neste run:

**https://github.com/futebolgol384-web/CLIPADOR-/actions/runs/47903936311**

1. Abra o link
2. Role até **Artifacts**
3. Baixe **VNIX-Clipador-APK**
4. Extraia o `app-debug.apk` e instale no celular

> Atenção: este é um APK **debug**. Serve para testar. Para distribuir de verdade precisa de APK de **release assinado**.

---

## O que ainda falta para ficar 100% bom

### 1. Assinatura de Release (obrigatório)
- Hoje o APK é debug
- Precisa gerar um keystore e assinar o release
- Colocar as senhas como Secrets no GitHub

### 2. Tamanho e otimização
- Ligar `isMinifyEnabled = true` + R8
- Ligar `isShrinkResources = true`
- Ativar ABI splits (arm64-v8a + armeabi-v7a)
- Limitar idiomas com `resConfigs("pt", "en")`

### 3. Estabilidade
- Tratar erros de processamento de vídeo (vídeo muito grande / formato inválido)
- Cancelar jobs pesados (Media3 Transformer) quando o usuário sair da tela
- Evitar estouro de memória em celulares fracos

### 4. Segurança
- Nunca deixar chave da API (Gemini etc.) dentro do APK
- Usar Secrets do GitHub + BuildConfig / local.properties

### 5. UX
- Explicar bem as permissões (armazenamento, microfone)
- Feedback visual claro enquanto processa clipe/legenda
- Mensagens de erro amigáveis

### 6. Qualidade de produção
- Crash reporting (Firebase Crashlytics ou Sentry)
- Ícones e adaptive icon bem feitos
- Testar em aparelhos fracos

---

## Repositórios relacionados

| Repositório | Situação |
|-------------|----------|
| [CLIPADOR-](https://github.com/futebolgol384-web/CLIPADOR-) | Projeto completo + builds que geram APK |
| [VNIX-Clipador](https://github.com/futebolgol384-web/VNIX-Clipador) | Este repositório (documentação + otimizações) |
| [CLIPADOR-2.0](https://github.com/futebolgol384-web/CLIPADOR-2.0) | Versão alternativa |

---

## Próximos passos recomendados

1. Baixar e testar o APK do link acima
2. Criar keystore de release
3. Ativar minify + shrink + ABI splits no `build.gradle.kts`
4. Gerar APK de release assinado pelo GitHub Actions
