# HUB Coloprocto

Assistente médico-administrativo do Ambulatório de Coloproctologia (Serviço
de Proctologia, HCPA/UFRGS). Gera documentos padronizados do dia a dia a
partir de dados do paciente digitados em um formulário.

## Stack e como rodar

App estático de página única: **HTML/CSS/JS puro, sem build, sem
dependências, sem framework**. Tudo vive em [src/index.html](src/index.html)
(~1200 linhas). Basta abrir o arquivo no navegador — inclusive offline.
Não há `package.json`, servidor, ou processo de build a rodar.

## Estrutura do `index.html`

Um único arquivo com:
- `#sidebar` — navegação entre módulos (`goPanel(id)` troca qual `.panel` fica `active`)
- `#main` — cada módulo é uma `<div class="panel" id="panel-XXX">`, com um
  form de entrada e um `<div class="preview" id="preview-XXX">` ao lado,
  que mostra o texto final gerado (pronto para copiar/imprimir)
- Cada módulo tem sua função `renderXXX()` (ex.: `renderExame`,
  `renderTcle`, `renderReceituario`, `renderAlta`, `renderResumo`,
  `renderOrientacoes`) chamada via `oninput`/`onchange` nos campos —
  monta o texto do preview a partir dos valores do form
- Helpers: `fmtDate`, `fallback(v, placeholder)`, `makeChips`/`chipsSelected`
  (grupos de opções tipo chip/tag), `copyPreview`, `toast`

Módulos (panels) hoje: TCLE, receituário, evolução pós-alta, resumo
clínico/encaminhamento, orientações ao paciente, rotina do serviço
(inclui o manual de integração do doutorando). O módulo de pedido de
exames foi removido a pedido do preceptor.

## Fonte de verdade: `docs/`

- `MANUAL_DA_COLOPROCTOLOGIA.pdf` — protocolos clínicos
- `Ambulato_rio.pdf` — checklist de agendamento
- `med-3{16,17,18}fe_*_utf8.txt` — TCLEs oficiais (texto extraído)
- `med-6{17,18,19}fe_*_utf8.txt` — TCLEs, variante Testemunhas de Jeová

**Qualquer mudança de protocolo/texto legal deve ser refletida tanto em
`docs/` quanto na lógica/textos de `src/index.html`** (ex.: dentro de
`renderTcle()`). Ao editar textos de TCLE, checar contra o `.txt` oficial
correspondente para não divergir do documento assinado pelo paciente —
o texto atual de `tcleBase`/`renderTcle()` é verbatim dos 6 arquivos
`docs/med-3{16,17,18}fe_*` e `docs/med-6{17,18,19}fe_*`, inclusive
ortografia antiga ("conseqüência", "diarréia") e a grafia "Hospital de
Clinicas" sem acento — não "corrigir" isso sem antes checar se o
documento oficial mudou.

No "Encaminhamento / resumo clínico", Colonoscopia/RSCF/TC-RNM têm
campo de data próprio (`rs-colono-data` etc., combinado no texto via
`examLine()`) e as 4 etapas do exame físico (estado geral, IA, TR,
anuscopia) têm checkbox "realizado" (`rs-eg-on` etc. + `toggleResumoExam()`)
— desmarcar oculta o campo e remove a etapa do texto gerado. Padrão de
"modelo copiável" (texto de exemplo fora do campo, com botão Copiar via
`copyModelText()`) foi usado em "Evolução pós-alta" e pode ser reaproveitado
em outros módulos com `.model-box`/`.model-box-text`.

No painel TCLE, médico/procedimento/diagnóstico são `<select>` com
listas curadas em `procedimentosPorTipo`/`diagnosticosPorTipo` + opção
"Outro..." que revela um input de texto livre (`getTcMedico()`,
`getTcProcedimento()`, `getTcIndicacao()` resolvem o valor final). Só o
texto do documento em si (o que vai para `preview-tcle`) precisa bater
com os PDFs — as listas dos dropdowns são só conveniência de
preenchimento e podem ser editadas livremente. O painel também tem um
widget lateral de conferência (`renderTcleSide()`, conta campos
preenchidos), uma miniatura clicável do documento (`#tc-mini`,
`data-field` mapeado em `tcMiniFieldTarget`) e exportação para Word
(`exportTcleWord()`, gera um `.doc` via Blob/HTML — sem dependência
externa).

## Pendências conhecidas (campos em aberto no app)

- Esquema medicamentoso do tratamento conservador (hemorroida, fissura,
  constipação) — hoje é campo livre em `renderReceituario()`
  (`rx-med1`/`rx-med2`), sem posologia padrão pré-preenchida
- Produto/posologia padrão de preparo de cólon para colonoscopia —
  idem, campo livre em `rx-preparo-produto`
- Manual do doutorando (painel "Rotina do serviço"): logística do
  primeiro dia (crachá/acesso AGHU, jaleco, a quem se apresentar) e os
  critérios da ficha de avaliação formal do estágio ainda não foram
  confirmados com o preceptor — marcados como `<div class="alert">` no
  próprio painel

Antes de "resolver" essas pendências com um valor fixo, confirmar com o
preceptor — não são lacunas de bug, são decisões clínicas em aberto.

## Convenções ao editar

- Manter zero dependências externas e zero build — é o requisito central
  (uso offline em ambulatório)
- Textos gerados são para uso clínico real: qualquer alteração de
  redação em TCLE, receituário ou termos de consentimento precisa
  bater com `docs/` e não pode introduzir imprecisão médica/legal
- Seguir o padrão existente de um novo `panel-XXX` + `renderXXX()` ao
  adicionar um módulo novo, em vez de introduzir uma abstração diferente
