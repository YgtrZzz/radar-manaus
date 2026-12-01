<div align="center">

![Radar Manaus Oficial](./assets/banner-oficial.png)

# Radar Manaus Oficial

**Visor GPS automotivo gratuito, sem anúncios e independente de plataformas colaborativas — construído 100% sobre bases públicas oficiais de Manaus-AM e BR-174.**

[![Acessar App](https://img.shields.io/badge/ABRIR_VISOR_WEB_(iPhone_%26_Android)-11ca8c?style=for-the-badge&logoColor=000000)](https://app.radarmanaus.workers.dev/)
[![Baixar APK Android](https://img.shields.io/badge/BAIXAR_APK_ANDROID_(2º_Plano_%2B_Pop--up)-0ea5e9?style=for-the-badge&logo=android&logoColor=ffffff)](https://github.com/YgtrZzz/radar-manaus/releases/latest)

![Pontos Oficiais](https://img.shields.io/badge/Base_Oficial-77_Equipamentos-11ca8c?style=flat-square)
![INMETRO](https://img.shields.io/badge/INMETRO%2FAM-39%2F39_Reconciliados-e3af35?style=flat-square)
![Offline](https://img.shields.io/badge/Uso_na_Rua-Funciona_Sem_Internet-38bdf8?style=flat-square)
![Custo](https://img.shields.io/badge/Acesso-100%25_Gratuito-22c55e?style=flat-square)

</div>

---

## Por que o Radar Manaus Oficial existe?

Aplicativos colaborativos dependem de motoristas marcarem alertas manualmente — o que gera **alarmes falsos** (radares de mão contrária, vias paralelas ou equipamentos desativados) e **pontos cegos** quando novos lotes entram em operação.

O **Radar Manaus Oficial** cruza exclusivamente **dados públicos governamentais** com a geometria real das avenidas de Manaus e da BR-174:

| Órgão Oficial | Escopo Integrado | Cobertura |
|---|---|---|
| **Prefeitura de Manaus / IMMU** | Mapa Oficial de Fiscalização Eletrônica + Lote de Expansão | **71 pontos urbanos** (velocidade 60 km/h, lombadas 40 km/h e avanço de sinal vermelho) |
| **INMETRO / RBMLQ-I (AM)** | Dados Abertos Federais de Medidores Verificados no Amazonas | **39 / 39 medidores fixos válidos** (100% reconciliados com nº INMETRO, faixas e validade) |
| **DNIT — PNCV Federal** | Plano Nacional de Controle de Velocidade | **6 redutores eletrônicos bidirecionais** na **BR-174** (Manaus ↔ Presidente Figueiredo) |

---

## Interface Automotiva (Retrato e Painel Horizontal)

Projetado em preto puro **AMOLED (`#000000`)** para conforto visual noturno, economia de bateria e leitura em fração de segundo:

| Alerta em Tempo Real (Retrato) | Painel Automotivo Horizontal (`Car Mount`) | Procedência & Transparência |
|:---:|:---:|:---:|
| ![Visor Retrato](./assets/visor-alerta-retrato.png) | ![Cockpit Horizontal](./assets/visor-cockpit-horizontal.png) | ![Procedência Oficial](./assets/procedencia-oficial.png) |

### Principais Recursos
- **Detecção Direcional Inteligente:** calcula o azimute real da pista e ignora radares da mão contrária (ex.: Av. Torquato Tapajós sentido Norte vs. Sul) e de avenidas paralelas.
- **Voz Neural Humana em Português (`pt-BR`):** avisos falados claros e naturais no iPhone (mesmo com a chave silenciosa ativada) e no Android, sem depender de sintetizadores robóticos.
- **Funciona Sem Internet:** após o primeiro acesso, toda a base oficial e os alertas de voz ficam salvos localmente no aparelho.
- **Modo Espelho HUD:** inversão horizontal de 1 toque para projeção noturna no para-brisa.
- **Simulador Integrado com 6 Trajetos Reais:** teste o funcionamento imediatamente em rotas como Av. Torquato Tapajós, Av. do Turismo, Av. Cosme Ferreira, Adrianópolis e BR-174.

---

## Escolha Como Usar (100% Gratuito)

| Recurso | Web App / PWA (`app.radarmanaus.workers.dev`) | App Nativo Android (`.APK` — `270 kB`) |
|---|:---:|:---:|
| **Plataformas** | **iPhone (Safari)** e **Android (Chrome)** | **Android 7.0 até Android 16** |
| **Funciona sem internet** | ✅ Sim | ✅ Sim |
| **Voz neural humana (`pt-BR`)** | ✅ Sim | ✅ Sim (com *audio ducking* sobre Spotify/música) |
| **Modo horizontal e espelho HUD** | ✅ Sim | ✅ Sim |
| **GPS com tela apagada / 2º plano** | — *(exige tela acesa)* | ✅ **Sim** |
| **Pop-up flutuante sobre Uber / 99 / Maps** | — | ✅ **Sim (arrastável)** |

---

## Como Instalar em 30 Segundos

<div align="center">

<a href="https://app.radarmanaus.workers.dev/">
  <img src="./assets/qrcode-acesso.png" width="180" alt="QR Code Radar Manaus Oficial" />
</a>

*Aponte a câmera do celular para abrir https://app.radarmanaus.workers.dev/*

</div>

### No iPhone (iOS Safari)
1. Abra **https://app.radarmanaus.workers.dev/** no **Safari**.
2. Toque em **Compartilhar (`↑`)** → **Adicionar à Tela de Início**.
3. Abra pelo ícone criado na tela inicial, toque em **Iniciar GPS** e mantenha o volume de mídia ativo.

### No Android — Opção 1: Web App Rápido (sem baixar APK)
1. Abra **https://app.radarmanaus.workers.dev/** no **Chrome**.
2. Toque em **Instalar no celular** (ou menu `⋮` → **Adicionar à tela inicial**).

### No Android — Opção 2: Modo 2º Plano + Pop-up Flutuante (`.APK`)
1. Baixe o instalador oficial na aba [**Releases**](https://github.com/YgtrZzz/radar-manaus/releases/latest) (ou direto em `Ajustes → Baixar APK Gratuito` dentro do app).
2. Abra o arquivo `RadarManaus-Oficial.apk`, conceda as permissões de **Localização** e **Sobrepor a outros apps**, e toque em **Ativar 2º Plano + Pop-up**.

---

## Contribua com a Base (Canal da Comunidade)

Viu um equipamento novo sendo instalado em Manaus, mudança de placa de velocidade ou quer sugerir uma melhoria?
Abra um relato rápido na aba [**Issues**](https://github.com/YgtrZzz/radar-manaus/issues/new/choose):

- 📍 [**Reportar Novo Radar ou Ajuste de Coordenada**](https://github.com/YgtrZzz/radar-manaus/issues/new?template=novo-radar-ou-ajuste.md)
- 💡 [**Enviar Sugestão ou Relatar Problema**](https://github.com/YgtrZzz/radar-manaus/issues/new?template=sugestao-ou-problema.md)

---

## Sobre Este Repositório & Uso Seguro

- **Vitrine Oficial:** este repositório público atua exclusivamente como **vitrine do projeto, central oficial de releases e canal de atendimento à comunidade**. O código-fonte de engenharia, motor geodésico e pipeline de compilação são mantidos em repositório interno privado.
- **Uso Responsável:** ferramenta informativa auxiliar baseada em dados públicos oficiais. **Não substitui a atenção do condutor nem a sinalização viária vigente.** Consulte o [Aviso Legal completo](./AVISO_LEGAL.md).
