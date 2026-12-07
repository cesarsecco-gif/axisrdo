# Graph Report - axisrdo  (2026-12-06)

## Corpus Check
- 114 files · ~119,964 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 11 file(s) not represented in the graph (top: (none) 5, .ttf 2, .conf 2)

## Summary
- 1297 nodes · 2753 edges · 72 communities (60 shown, 12 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 243 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `7f6a12f2`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- test-equipe.mjs
- test-rdo.mjs
- App.tsx
- react
- server.ts
- photoMeta.ts
- setupObras
- app
- package.json
- 3. Interface
- dependencies
- equipePlanilha.ts
- equipe.ts
- PhotoList.tsx
- setupReliability
- CatalogosPage.tsx
- funcaoNoMes
- registrarValores
- test-catalogos.mjs
- Equipe técnica: abas separadas e marca de ativo — design
- StampEditor.tsx
- CadastroEquipe.tsx
- chaveItem
- Plano de implementação — Relatório Fotográfico DER/PR
- PreviaImportacaoEquipe.tsx
- compilerOptions
- 4. Especificação das melhorias
- 3. Detalhamento das Fases
- PhotoUploader.tsx
- EquipePanel
- createXlsx
- ref_node_assert
- test-organizacao.mjs
- Catálogos de campos repetitivos — design
- types.ts
- test-foto-meta.mjs
- AXIS RDO
- ref_node_fs
- CadastroEquipe
- ReportViewer.tsx
- catalogos.ts
- xlsxLeitor.ts
- vite
- test-sem-obra.mjs
- PluviometriaPanel
- test-estampas.mjs
- test-rdo-lote.mjs
- ref_node_path
- scripts
- 2. Modelo de dados
- test-obras.mjs
- test-pastas-backups.mjs
- 13. Revisão técnica de falhas e correções — versão 1.9.2
- modelos para implementação_bf07a2e7.md
- 14. Gerenciar obras — versão 1.9.3 (IMP-07)
- DefinicaoCatalogo
- Ideias de Integração com Google Forms e Google Drive
- 21. Situação para retomada — 06/10/2026
- 22. Equipe técnica em duas abas e marca de ativo — versão 1.13.0
- 23. O efetivo deixa de ser palpite no RDO — versão 1.14.0
- Andamento — situação em 06/10/2026 (aplicativo 1.14.0)
- readExcel.js
- Registro de decisões das entregas
- test_f52299de.md
- CLAUDE.md
- motion@^12.23.24
- deploy-vps.sh
- 2026-10-05-obras-decisoes.md
- 2026-10-06-catalogos-decisoes.md
- 2026-10-06-equipe-planilha-decisoes.md
- FOLHA-DE-ROSTO-RDO_4f96c678.md
- MODELO FOLHA DO RELATÓRIO FOTOGRÁFICO_215585f6.md

## God Nodes (most connected - your core abstractions)
1. `react` - 42 edges
2. `App()` - 37 edges
3. `setupObras()` - 36 edges
4. `PhotoList()` - 27 edges
5. `PhotoUploader()` - 27 edges
6. `Plano de implementação — Relatório Fotográfico DER/PR` - 26 edges
7. `lucide-react` - 24 edges
8. `ReportConfig` - 23 edges
9. `RdoPanel()` - 22 edges
10. `chaveItem()` - 21 edges

## Surprising Connections (you probably didn't know these)
- `3.5 Servidor` --references--> `valid()`  [INFERRED]
  docs/superpowers/specs/2026-10-06-catalogos-design.md → codigo-fonte/server.ts
- `2.2 Normalização e identidade` --references--> `chaveItem()`  [INFERRED]
  docs/superpowers/specs/2026-10-06-catalogos-design.md → codigo-fonte/src/services/catalogos.ts
- `3.1 Registrar item novo` --references--> `chaveItem()`  [INFERRED]
  docs/superpowers/specs/2026-10-06-catalogos-design.md → codigo-fonte/src/services/catalogos.ts
- `Task 9: Trazer catálogo de outra obra` --references--> `registrarValor()`  [INFERRED]
  docs/superpowers/plans/2026-10-06-catalogos.md → codigo-fonte/src/services/catalogos.ts
- `3.4 Trazer catálogo de outra obra` --references--> `semearCatalogos()`  [INFERRED]
  docs/superpowers/specs/2026-10-06-catalogos-design.md → codigo-fonte/src/services/catalogos.ts

## Import Cycles
- None detected.

## Communities (72 total, 12 thin omitted)

### Community 0 - "test-equipe.mjs"
Cohesion: 0.03
Nodes (72): ansi, antigas, antigo, aplicadoCom, aplicadoSem, c1, c2, cad (+64 more)

### Community 1 - "test-rdo.mjs"
Cohesion: 0.06
Nodes (63): generateRdoCollectionPdf(), generateRdoPagePdf(), generateRdoPdf(), Line, renderRdoIntoDoc(), choice(), field(), font() (+55 more)

### Community 2 - "App.tsx"
Cohesion: 0.05
Nodes (41): api(), App(), aplicarEfetivo(), resumoEfetivo(), update(), exportConsolidatedXlsx(), AdminBackofficeModal(), handleChangeTenantPlan() (+33 more)

### Community 3 - "react"
Cohesion: 0.09
Nodes (40): BoasVindas(), ObraCard(), quando(), ObrasPage(), carregar(), concluido(), PainelAberto, AbrirOutraPasta() (+32 more)

### Community 4 - "server.ts"
Cohesion: 0.06
Nodes (56): express@^4.21.2, album(), EXT, folderFor(), image(), mirror(), relativePhotoPath(), safe() (+48 more)

### Community 5 - "photoMeta.ts"
Cohesion: 0.06
Nodes (49): PhotoUploader(), aplicarDataGrupo(), atualizarStaged(), autoSubtitle(), handleCreateFolder(), handleDrop(), handleFiles(), handleProcessAndSave() (+41 more)

### Community 6 - "setupObras"
Cohesion: 0.08
Nodes (40): apagarConteudoGerenciado(), baseDe(), cleanNome(), cleanPath(), Ctx, dirState(), emptyFicha(), fail() (+32 more)

### Community 7 - "app"
Cohesion: 0.05
Nodes (38): build, container_name, environment, healthcheck, image, networks, restart, volumes (+30 more)

### Community 8 - "package.json"
Cohesion: 0.08
Nodes (32): description, devDependencies, autoprefixer@^10.4.21, esbuild@^0.25.0, @napi-rs/canvas@^0.1.80, prisma@^6.19.3, tailwindcss@^4.1.14, tsx@^4.21.0 (+24 more)

### Community 9 - "3. Interface"
Cohesion: 0.07
Nodes (28): flush(), 1. Objetivo, 2.1 Estado "nenhuma obra aberta", 2.2 Pasta-raiz das obras, 2.3 Rotas de obra, 2.4 Remover obra, 2. Servidor, 3.1 Navegação (+20 more)

### Community 10 - "dependencies"
Cohesion: 0.07
Nodes (27): dependencies, bcryptjs@^3.0.3, cookie-parser@^1.4.7, dotenv@^17.2.3, firebase@^12.18.0, @google/genai@^2.4.0, html2canvas@^1.4.1, html2canvas-pro@^2.4.2 (+19 more)

### Community 11 - "equipePlanilha.ts"
Cohesion: 0.17
Nodes (26): remover(), chaveMatricula(), contarPresencas(), contarPresencasNoMes(), equipeMaisRecente(), removerMembros(), aplicarPrevia(), chaveCabecalho() (+18 more)

### Community 12 - "equipe.ts"
Cohesion: 0.17
Nodes (25): DiaRdo, estaAtivo(), LinhaHistograma, MarcacaoDoDia, marcarAtivosNoDia(), membrosAtivosDoMes(), membrosDoMes(), mesDe() (+17 more)

### Community 13 - "PhotoList.tsx"
Cohesion: 0.16
Nodes (14): COMMON_SERVICES, PhotoList(), PhotoListProps, TagsEditor(), add(), chronological(), foldText(), orderPhotos() (+6 more)

### Community 14 - "setupReliability"
Cohesion: 0.15
Nodes (24): setupReliability(), backup(), beforeWrite(), configFile(), current(), digest(), directory(), error() (+16 more)

### Community 15 - "CatalogosPage.tsx"
Cohesion: 0.20
Nodes (21): CatalogosPage(), adicionar(), comBackup(), pedirExclusao(), salvarEdicao(), unificar(), semAcento(), TrazerDeOutraObra() (+13 more)

### Community 16 - "funcaoNoMes"
Cohesion: 0.11
Nodes (22): funcaoNoMes(), histogramaPorEquipe(), gerarPlanilhaEquipe(), mesesDaPlanilha(), 1. Objetivo, 2.1 Tipos (`src/types.ts`), 2.2 Regras (`src/services/equipe.ts`), 2.3 Normalização (+14 more)

### Community 17 - "registrarValores"
Cohesion: 0.12
Nodes (15): AcoesCorretivasPanel(), addItem(), exportXlsx(), EquipamentosPanel(), addItem(), saveEdit(), startEdit(), handleSaveEdit() (+7 more)

### Community 18 - "test-catalogos.mjs"
Cohesion: 0.09
Nodes (20): acento, base, catGrande, cfg, comSementes, dados, igual, lados (+12 more)

### Community 19 - "Equipe técnica: abas separadas e marca de ativo — design"
Cohesion: 0.09
Nodes (21): 1. Objetivo, 2.1 Campo, 2.2 Regra e conversão, 2.3 Lista de ativos do mês, 2. Modelo de dados, 4.1 Estrutura, 4.2 Aba "Efetivo do mês", 4.3 Aba "Cadastro" (+13 more)

### Community 20 - "StampEditor.tsx"
Cohesion: 0.15
Nodes (14): tesseract.js@^6.0.1, StampEditor(), generate(), chooseDescription(), cleanLine(), getWorker(), isMetadataLine(), loadImage() (+6 more)

### Community 21 - "CadastroEquipe.tsx"
Cohesion: 0.26
Nodes (16): exportarPlanilha(), baixar(), button, chaveCorrecao(), curto(), diaSemana(), listaDatas(), mesCorrente() (+8 more)

### Community 22 - "chaveItem"
Cohesion: 0.16
Nodes (15): catalogoDeFoto(), categorias, chaveItem(), conta(), ver(), Catálogos de campos repetitivos — plano de implementação, Global Constraints, Review Focus (+7 more)

### Community 23 - "Plano de implementação — Relatório Fotográfico DER/PR"
Cohesion: 0.11
Nodes (18): 10. Tags reutilizáveis e pastas diárias — versão 1.3.0, 11. Módulo RDO — versão 1.4.0, 12. RDO em lote por pasta — versão 1.4.1, 16. Versões 1.9.5 a 1.9.7 — registro ausente, 17. Importação de fotos rápida — versão 1.9.8, 18. Gerenciamento de obras redesenhado — versão 1.10.0, 19. Equipe técnica pela planilha — versão 1.11.0, 1. Objetivo e recomendação principal (+10 more)

### Community 24 - "PreviaImportacaoEquipe.tsx"
Cohesion: 0.15
Nodes (12): descrever(), PreviaImportacaoEquipe(), de(), perguntasSyncRdo(), Alteracao, EscolhasImportacao, Previa, rotuloMes() (+4 more)

### Community 25 - "compilerOptions"
Cohesion: 0.12
Nodes (15): compilerOptions, allowImportingTsExtensions, allowJs, experimentalDecorators, isolatedModules, jsx, lib, module (+7 more)

### Community 26 - "4. Especificação das melhorias"
Cohesion: 0.12
Nodes (16): 4. Especificação das melhorias, IMP-01 — Exportação PDF confiável, IMP-02 — Rascunhos, salvamento e encerramento, IMP-03 — Backup automático e restauração assistida, IMP-04 — Diagnóstico e suporte, IMP-05 — Armazenamento eficiente e migração, IMP-06 — Experiência de aplicativo Windows, IMP-07 — Obras e projetos recentes (+8 more)

### Community 27 - "3. Detalhamento das Fases"
Cohesion: 0.13
Nodes (14): Obra, 1. Visão do Produto e Modelo de Negócio, 2. Mapa Geral de Evolução, 3. Detalhamento das Fases, 4. Cronograma de Execução Estimado, 5. Próxima Ação Imediata, Fase 1: Identidade Visual e Repositório (Concluída ✅), Fase 2: Arquitetura Multi-Tenant e Banco de Dados Relacional (+6 more)

### Community 28 - "PhotoUploader.tsx"
Cohesion: 0.38
Nodes (8): CampoCatalogo(), FaixaCorrecao(), COMMON_SERVICES, PhotoUploaderProps, SettingsModalProps, CatalogoId, ReportConfig, lucide-react

### Community 29 - "EquipePanel"
Cohesion: 0.13
Nodes (12): EquipePanel(), onNumeroRdo(), salvarCom(), definirProfissionais(), Equipe técnica por planilha — plano de implementação, Global Constraints, Review Focus, Task 1: Motivo "antes-de-importar-equipe" no backup (+4 more)

### Community 30 - "createXlsx"
Cohesion: 0.20
Nodes (7): exportXlsx(), col(), createXlsx(), esc(), Sheet, sheetName(), takenSheetNames

### Community 31 - "ref_node_assert"
Cohesion: 0.18
Nodes (7): dir, proc, put(), w, home, request(), rev()

### Community 32 - "test-organizacao.mjs"
Cohesion: 0.14
Nodes (9): bytes, cron, dir, gap, legacy, man, mix, project (+1 more)

### Community 33 - "Catálogos de campos repetitivos — design"
Cohesion: 0.14
Nodes (13): 1. Objetivo, 3.1 Registrar item novo, 3.3 Excluir, 3.4 Trazer catálogo de outra obra, 3.5 Servidor, 3. Operações, 5. Erros, 7. Entrega em etapas (+5 more)

### Community 34 - "types.ts"
Cohesion: 0.17
Nodes (11): DEFAULT_CONFIG, DEFAULT_FOLDERS, AcaoCorretiva, AIAnalysisResult, DriveFileInfo, DriveFolderOption, Equipamento, EquipamentosConfig (+3 more)

### Community 35 - "test-foto-meta.mjs"
Cohesion: 0.18
Nodes (10): bytesPixel, dataRuim, exif, exifRuim, jpeg, semExif, tiffExif(), u16() (+2 more)

### Community 36 - "AXIS RDO"
Cohesion: 0.15
Nodes (12): 1. Conecte-se via SSH na sua VPS Hostinger:, 1. Pré-requisitos, 2. Clone o repositório oficial do GitHub:, 2. Passo a Passo, 3. Execute o script de implantação automatizada:, 4. Configurar Domínio Próprio e Certificado SSL Gratuito (HTTPS), AXIS RDO, 💻 Como Rodar Localmente (+4 more)

### Community 37 - "ref_node_fs"
Cohesion: 0.21
Nodes (3): dir, original, VERSION

### Community 38 - "CadastroEquipe"
Cohesion: 0.26
Nodes (11): CadastroEquipe(), adicionar(), aplicar(), importar(), matriculaEmUso(), salvarEdicao(), trocarEquipe(), EquipeDoMes() (+3 more)

### Community 39 - "ReportViewer.tsx"
Cohesion: 0.25
Nodes (7): ConsortiumLogos(), ReportViewer(), handleSavePeriodConfig(), handleSelectReport(), ReportViewerProps, AUTO_SUBTITLE, reportSubtitle()

### Community 40 - "catalogos.ts"
Cohesion: 0.18
Nodes (8): CampoFoto, CAMPOS_FOTO, comItens(), Dados, LIMITE_ITENS, LIMITE_TEXTO, PadraoRelatorio, Uso

### Community 41 - "xlsxLeitor.ts"
Cohesion: 0.31
Nodes (8): fflate@^0.8.2, atributos(), Celula, decodificar(), indiceColuna(), lerPrimeiraAba(), texto(), fflate

### Community 42 - "vite"
Cohesion: 0.22
Nodes (7): @tailwindcss/vite@^4.1.14, vite@^6.2.3, @vitejs/plugin-react@^5.0.4, vite@^6.2.3, @tailwindcss/vite, vite, @vitejs/plugin-react

### Community 43 - "test-sem-obra.mjs"
Cohesion: 0.22
Nodes (5): antiga, nova, pastaSumida, sumida, vazio

### Community 44 - "PluviometriaPanel"
Cohesion: 0.32
Nodes (6): PluviometriaPanel(), exportXlsx(), getDia(), handleCsvUpload(), printReport(), rainFor()

### Community 45 - "test-estampas.mjs"
Cohesion: 0.25
Nodes (6): canvas, ctx, f, fixture, region, temp

### Community 46 - "test-rdo-lote.mjs"
Cohesion: 0.25
Nodes (6): again, defaults, dir, first, full, photos

### Community 47 - "ref_node_path"
Cohesion: 0.25
Nodes (3): http, path, { spawn }

### Community 48 - "scripts"
Cohesion: 0.29
Nodes (7): scripts, build, build:desktop, clean, dev, lint, start

### Community 49 - "2. Modelo de dados"
Cohesion: 0.29
Nodes (6): 2.1 Armazenamento, 2.2 Normalização e identidade, 2.3 Registro dos catálogos, 2.4 Sementes de fábrica, 2.5 Preenchimento inicial, 2. Modelo de dados

### Community 50 - "test-obras.mjs"
Cohesion: 0.38
Nodes (4): headers(), home, request(), workspace()

### Community 51 - "test-pastas-backups.mjs"
Cohesion: 0.33
Nodes (4): dir, headers(), request(), walk()

### Community 52 - "13. Revisão técnica de falhas e correções — versão 1.9.2"
Cohesion: 0.33
Nodes (6): fetchApi(), 13.1 Achados principais, 13.2 Correções no aplicativo, 13.3 Verificação, 13.4 Melhorias pendentes (não aplicadas nesta revisão), 13. Revisão técnica de falhas e correções — versão 1.9.2

### Community 53 - "modelos para implementação_bf07a2e7.md"
Cohesion: 0.33
Nodes (5): Sheet: Ação Corretiva, Sheet: Controle Pluv., Sheet: efetivo, Sheet: Equipamentos, Sheet: Equipe Técnica Exec.

### Community 54 - "14. Gerenciar obras — versão 1.9.3 (IMP-07)"
Cohesion: 0.33
Nodes (6): 14.1 Modelo, 14.2 API, 14.3 Interface, 14.4 Verificação, 14.5 Pendências do IMP-07, 14. Gerenciar obras — versão 1.9.3 (IMP-07)

### Community 56 - "Ideias de Integração com Google Forms e Google Drive"
Cohesion: 0.40
Nodes (4): 1. Sincronização via Google Drive Desktop (Mais Simples / Sem alterar código), 2. Integração Direta via Código (Google Drive API), 3. Automação com Google Apps Script / Webhooks (Apenas para nuvem), Ideias de Integração com Google Forms e Google Drive

### Community 57 - "21. Situação para retomada — 06/10/2026"
Cohesion: 0.40
Nodes (5): 21.1 Conferência pendente no Windows, 21.3 Pendências de processo, 21.4 Como o trabalho foi conduzido nesta etapa, 21.5 Decisões em aberto, 21. Situação para retomada — 06/10/2026

### Community 58 - "22. Equipe técnica em duas abas e marca de ativo — versão 1.13.0"
Cohesion: 0.40
Nodes (5): 22.1 Problema, 22.2 O que foi decidido, 22.4 Verificação, 22.5 Limitação assumida, 22. Equipe técnica em duas abas e marca de ativo — versão 1.13.0

### Community 59 - "23. O efetivo deixa de ser palpite no RDO — versão 1.14.0"
Cohesion: 0.40
Nodes (5): 23.1 Problema, 23.3 A regra e por que ela é assim, 23.4 O que ficou pendente, 23.5 Observação de processo, 23. O efetivo deixa de ser palpite no RDO — versão 1.14.0

### Community 60 - "Andamento — situação em 06/10/2026 (aplicativo 1.14.0)"
Cohesion: 0.40
Nodes (5): Andamento — situação em 06/10/2026 (aplicativo 1.14.0), Ressalvas do checklist da seção 8, Situação das melhorias da seção 3, Verificação corrente, Versões entregues e onde estão as alterações

## Knowledge Gaps
- **12 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `react` to `test-rdo.mjs`, `App.tsx`, `ReportViewer.tsx`, `package.json`, `dependencies`, `PhotoList.tsx`, `CatalogosPage.tsx`, `StampEditor.tsx`, `CadastroEquipe.tsx`, `PreviaImportacaoEquipe.tsx`, `PhotoUploader.tsx`, `createXlsx`?**
  _High betweenness centrality (0.070) - this node is a cross-community bridge._
- **Are the 12 inferred relationships involving `setupObras()` (e.g. with `.activate()` and `.catalogosDe()`) actually correct?**
  _`setupObras()` has 12 INFERRED edges - model-reasoned connections that need verification._
- **Should `test-equipe.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.02564102564102564 - nodes in this community are weakly interconnected._
- **Why does `App()` connect `App.tsx` to `test-rdo.mjs`, `react`, `photoMeta.ts`, `ReportViewer.tsx`, `3. Interface`, `PluviometriaPanel`, `PhotoList.tsx`, `equipe.ts`, `CatalogosPage.tsx`, `registrarValores`, `CadastroEquipe.tsx`, `EquipePanel`?**
  _High betweenness centrality (0.060) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `PhotoList()` (e.g. with `Task 7: Campos com catálogo nas fotos e nas configurações` and `Task 8: "Corrigir agora"`) actually correct?**
  _`PhotoList()` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Should `test-rdo.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.06164383561643835 - nodes in this community are weakly interconnected._
- **Why does `migrarEquipe()` connect `equipe.ts` to `test-equipe.mjs`, `App.tsx`, `CadastroEquipe`, `equipePlanilha.ts`, `funcaoNoMes`, `Equipe técnica: abas separadas e marca de ativo — design`, `CadastroEquipe.tsx`, `EquipePanel`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._