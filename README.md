# HUB Coloprocto

Assistente médico-administrativo para o Ambulatório de Coloproctologia do
Serviço de Proctologia (HCPA/UFRGS). Gera, a partir de dados brutos do
paciente, os documentos padronizados do dia a dia da equipe:

- Termos de consentimento livre e esclarecido (TCLE) — orificial,
  convencional e endoscópico, incluindo a variante Testemunhas de Jeová;
  texto verbatim dos modelos oficiais (MED-316/317/318FE e 617/618/619FE),
  só os campos específicos do paciente são editáveis
- Receituário (alta hospitalar padrão, preparo de cólon, tratamento
  conservador de hemorroida/fissura/constipação)
- Evolução pós-alta
- Encaminhamento / resumo clínico (evolução ambulatorial completa)
- Orientações ao paciente em linguagem leiga
- Rotina do serviço + manual de integração do doutorando (papel esperado,
  avaliação, agenda, equipe, checklists, contatos)

## Como abrir

`src/index.html` é um app estático (HTML/CSS/JS puro, sem build, sem
dependências externas). Basta abrir no navegador — inclusive offline.

## Estrutura

```
hub-coloprocto/
  src/
    index.html      # app completo (única página)
  docs/
    MANUAL_DA_COLOPROCTOLOGIA.pdf
    Ambulato_rio.pdf                         # checklist de agendamento
    med-3{16,17,18}fe_..._utf8.txt           # TCLEs oficiais (texto extraído)
    med-6{17,18,19}fe_..._utf8.txt           # TCLEs — variante Testemunhas de Jeová
  README.md
```

Os arquivos em `docs/` são a fonte de verdade usada para preencher os
textos gerados pelo app — qualquer atualização de protocolo deve ser
refletida tanto aqui quanto na lógica em `src/index.html`.

## Pendências conhecidas

Os seguintes pontos não constavam nos protocolos recebidos e ficam como
campos em aberto no app, para preenchimento e validação do preceptor:

- Esquema medicamentoso do tratamento conservador de doença
  hemorroidária, fissura anal e constipação
- Produto/posologia padrão do preparo de cólon para colonoscopia
- Manual do doutorando (painel "Rotina do serviço"): logística do
  primeiro dia e critérios da ficha de avaliação formal do estágio

## Roadmap sugerido

- [ ] Exportar cada documento gerado como .docx (hoje é texto para
      copiar/colar ou imprimir direto do navegador)
- [ ] Persistir rascunhos (ex.: localStorage ou backend simples)
- [ ] Adicionar os módulos que ainda faltam conforme o uso da equipe
