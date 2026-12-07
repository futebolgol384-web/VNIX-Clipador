# VNIX Clipador

App Android de clipes, legendas e split-screen (Kotlin + Compose + Media3).

---

## APK pronto para baixar

**Build que funcionou (recomendado):**

https://github.com/futebolgol384-web/CLIPADOR-/actions/runs/47903936311

1. Abra o link
2. Em **Artifacts** baixe **VNIX-Clipador-APK**
3. Extraia o `app-debug.apk` (~24 MB)
4. Instale no celular (permita fontes desconhecidas)

> Este APK é **debug** (para testar). Serve bem para uso pessoal.  
> Para distribuir / publicar na Play Store precisa de **release assinado**.

Repositório com o código completo e builds:  
**https://github.com/futebolgol384-web/CLIPADOR-**

---

## Otimizações já aplicadas no CLIPADOR-

No `app/build.gradle.kts` do repositório principal já está:

- `isMinifyEnabled = true` (R8)
- `isShrinkResources = true`
- `resConfigs("pt", "en")` → APK menor
- **ABI splits** (`armeabi-v7a` + `arm64-v8a` + universal)
- `versionCode = 2` / `versionName = "1.1.0"`

Ou seja: o código já está preparado para gerar APKs menores e mais otimizados.

---

## O que ainda falta para ficar 100%

### 1. APK de Release assinado (principal)
- Gerar um keystore de upload
- Colocar no GitHub Secrets:
  - `KEYSTORE_PATH` ou arquivo do keystore
  - `STORE_PASSWORD`
  - `KEY_PASSWORD`
- Rodar `assembleRelease` no Actions

### 2. Estabilidade
- Tratar vídeo muito grande / formato inválido
- Cancelar jobs do Media3 Transformer ao sair da tela
- Evitar estouro de memória em celulares fracos

### 3. Segurança
- Nunca deixar chave da API (Gemini etc.) dentro do APK
- Usar Secrets + BuildConfig

### 4. UX e qualidade
- Explicar permissões (armazenamento, microfone)
- Feedback claro enquanto processa
- Crash reporting (Crashlytics / Sentry)
- Testar em aparelhos fracos

---

## Repositórios

| Repositório | Situação |
|-------------|----------|
| [CLIPADOR-](https://github.com/futebolgol384-web/CLIPADOR-) | Projeto completo + APKs gerados pelo Actions |
| [VNIX-Clipador](https://github.com/futebolgol384-web/VNIX-Clipador) | Documentação e status das otimizações |

---

## Próximo passo recomendado

1. Testar o APK do link acima no celular  
2. Se estiver bom, criar keystore de release  
3. Configurar Secrets e gerar APK de **release** assinado  
