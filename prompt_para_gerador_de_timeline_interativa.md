# Prompt para Geração de Página Web Interativa: Timeline de Compra, Desmembramento e Construção

Copie e cole o prompt abaixo em uma IA geradora de código (como o próprio Gemini) para criar uma aplicação web completa em um único arquivo HTML + CSS + JavaScript, organizada em **Grandes Partes**, **Micro Partes** e um **Checklist de Documentos e Validações (com Item + Onde Resolver)** antes de avançar para a próxima etapa.

## Prompt

Atue como um arquiteto de software front-end e especialista em gestão de projetos de engenharia, arquitetura e regularização imobiliária no Brasil. Crie uma aplicação web completa, moderna, responsiva e interativa em **um único arquivo HTML** (contendo HTML5, CSS com Tailwind CSS via CDN e JavaScript puro) que apresente uma **Linha do Tempo (Timeline) hierárquica e interativa** para o processo de **compra de terreno (20x20m), estudo de divisão/desmembramento, aprovação de projetos, financiamento e construção**.

### 1. Estrutura Hierárquica dos Dados (Grandes Partes > Micro Partes > Checklist: Item + Onde Resolver)

Organize a aplicação estritamente em **6 Grandes Partes (Fases Macro)**. Cada Grande Parte contém suas **Micro Partes (Etapas executáveis)** e, dentro de cada Micro Parte, um **Checklist Obrigatório antes de avançar** contendo para cada item: **o que validar/obter** e **onde resolver (órgão, cartório, portal ou profissional)**.

#### GRANDE PARTE 1: Aquisição e Segurança Jurídica do Terreno (20x20m)

* **Micro Parte 1.1 – Due Diligence Imobiliária e Análise de Matrícula**
  * *Descrição:* Levantamento da situação jurídica do terreno e dos vendedores antes de assinar qualquer compromisso definitivo ou pagar valores altos.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Certidão de Matrícula atualizada (validade 30 dias) e Certidão de Ônus Reais / Ações Reipersecutórias** — *Onde resolver:* Cartório de Registro de Imóveis (CRI) da circunscrição do imóvel ou online pelo portal Registradores / ONR (`registradores.onr.org.br`).
    * `[ ]` **Certidão Negativa de Débitos Municipais (IPTU)** — *Onde resolver:* Site da Prefeitura Municipal (Secretaria da Fazenda/Finanças) usando a inscrição imobiliária do lote.
    * `[ ]` **Certidões Negativas dos Vendedores (Cível, Trabalhista e Receita Federal)** — *Onde resolver:* Sites do Tribunal de Justiça (TJ estadual), Tribunal Superior do Trabalho (`tst.jus.br` - CNDT) e Receita Federal (`gov.br`).

* **Micro Parte 1.2 – Contrato de Compra e Venda, Escritura e Registro**
  * *Descrição:* Formalização da compra, pagamento dos impostos de transmissão e transferência efetiva da propriedade do terreno integral (20x20m = 400 m²) para o seu nome.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Contrato de Compra e Venda assinado (com cláusulas de metragem, confrontações e desmembramento)** — *Onde resolver:* Advogado imobiliário ou corretor/imobiliária responsável (assinatura digital via Gov.br ou reconhecimento de firma em Cartório de Notas).
    * `[ ]` **Guia de ITBI (Imposto de Transmissão de Bens Imóveis) emitida e paga** — *Onde resolver:* Portal da Prefeitura Municipal (Secretaria da Fazenda) e rede bancária.
    * `[ ]` **Escritura Pública de Compra e Venda lavrada** — *Onde resolver:* Tabelionato de Notas (Cartório de Notas) de sua escolha.
    * `[ ]` **Registro da Escritura na Matrícula Mãe (20x20m)** — *Onde resolver:* Cartório de Registro de Imóveis (CRI) competente (apresentar escritura + guia do ITBI paga).

#### GRANDE PARTE 2: Estudo de Viabilidade e Definição da Divisão (Flexibilidade de Projeto)

* **Micro Parte 2.1 – Levantamento Topográfico Planialtimétrico e Georreferenciado**
  * *Descrição:* Medição técnica precisa no local para conferir se as medidas reais (20x20m) batem com a matrícula e mapear desníveis e norte solar.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Planta Topográfica Planialtimétrica em CAD/PDF + Arquivo DWG** — *Onde resolver:* Engenheiro Agrimensor, Topógrafo ou Engenheiro Civil habilitado (visita técnica ao terreno).
    * `[ ]` **ART ou TRT do levantamento topográfico quitada e assinada** — *Onde resolver:* Portal do CREA (para engenheiros) ou CFT (para técnicos industriais), emitida pelo próprio profissional contratado.

* **Micro Parte 2.2 – Consulta de Viabilidade Urbanística (Prefeitura / Plano Diretor)**
  * *Descrição:* Verificação das regras legais da zona do terreno: lote mínimo, frente (testada) mínima, recuos obrigatórios, Taxa de Ocupação (TO) e Permeabilidade.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Certidão de Uso e Ocupação do Solo / Consulta Prévia de Viabilidade** — *Onde resolver:* Secretaria de Urbanismo / Planejamento da Prefeitura Municipal (presencial ou protocolo digital da Prefeitura).
    * `[ ]` **Plano Diretor e Código de Obras do Município (tabela de parâmetros da zona)** — *Onde resolver:* Portal da Legislação Municipal / Site da Prefeitura ou consulta com Arquiteto/Engenheiro local.

* **Micro Parte 2.3 – Estudo de Massa e Simulação de Divisão do Lote**
  * *Descrição:* Testes de implantação comparando cenários (ex.: 10x20m + 10x20m simétrico vs. divisões assimétricas como 12x20m + 8x20m) para definir o melhor aproveitamento da casa.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Estudo de Massa / Implantação testado com os recuos obrigatórios** — *Onde resolver:* Escritório de Arquitetura ou Engenheiro Civil contratado para o projeto.
    * `[ ]` **Definição formal das medidas exatas dos dois novos lotes (ex.: 10x20m + 10x20m)** — *Onde resolver:* Alinhamento entre você (proprietário) e o Arquiteto/Engenheiro antes de protocolar qualquer projeto legal.

#### GRANDE PARTE 3: Anteprojeto Arquitetônico e Desmembramento Oficial (Fluxo Paralelo)

* **Micro Parte 3.1 – Estudo Preliminar e Anteprojeto Arquitetônico**
  * *Descrição:* Desenvolvimento das plantas baixas, cortes, fachadas, distribuição dos ambientes e insolação já encaixados no perímetro da fração escolhida.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Plantas Baixas, Cortes e Fachadas aprovados por você** — *Onde resolver:* Arquiteto ou Engenheiro Civil autor do projeto arquitetônico.
    * `[ ]` **Quadro de Áreas conferido (Taxa de Ocupação, Coeficiente e Área Permeável)** — *Onde resolver:* Arquiteto ou Engenheiro Civil (conferência cruzada com a Consulta de Viabilidade da Prefeitura).

* **Micro Parte 3.2 – Projeto de Desmembramento (Prefeitura e Cartório)**
  * *Descrição:* Tramitação oficial para dividir a matrícula mãe de 400 m² em duas matrículas independentes (ex.: 200 m² cada).
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Planta de Desmembramento (Situação Atual e Proposta) + Memorial Descritivo + ART/RRT** — *Onde resolver:* Engenheiro Civil, Arquiteto ou Topógrafo habilitado (com registro no CREA ou CAU).
    * `[ ]` **Certidão / Decreto de Aprovação do Desmembramento** — *Onde resolver:* Secretaria de Urbanismo / Aprovação de Projetos da Prefeitura Municipal (protocolar planta, memorial, ART/RRT, matrícula e certidão negativa de IPTU).
    * `[ ]` **Abertura das duas novas Matrículas Individualizadas e novas inscrições de IPTU** — *Onde resolver:* Cartório de Registro de Imóveis (CRI) para averbar o desmembramento e abrir as matrículas filhas; depois, Cadastro Imobiliário da Prefeitura para desmembrar o IPTU.

#### GRANDE PARTE 4: Projetos Legais, Complementares e Orçamento Executivo

* **Micro Parte 4.1 – Projeto Legal e Emissão do Alvará de Construção**
  * *Descrição:* Aprovação do projeto da casa na Prefeitura já vinculado à nova matrícula do lote desmembrado.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Projeto Legal carimbado/aprovado + RRT/ART de Projeto Arquitetônico** — *Onde resolver:* Secretaria de Obras/Urbanismo da Prefeitura Municipal (via sistema de aprovação digital ou protocolo presencial, usando a nova matrícula do lote).
    * `[ ]` **Alvará de Construção emitido e taxas de licença pagas** — *Onde resolver:* Prefeitura Municipal (guia de DAM/taxas paga na rede bancária).

* **Micro Parte 4.2 – Sondagem de Solo (SPT) e Projetos Complementares Executivos**
  * *Descrição:* Investigação do solo e desenvolvimento dos projetos técnicos detalhados para execução sem improvisos na obra.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Relatório de Sondagem à Percussão (SPT) com ART** — *Onde resolver:* Empresa especializada em Geotecnia/Sondagem de Solos (furos executados no lote).
    * `[ ]` **Projetos Executivos Estrutural, Elétrico e Hidrossanitário compatibilizados + ARTs/RRTs** — *Onde resolver:* Engenheiros Calculista/Estrutural e de Instalações (ou escritório multidisciplinar de engenharia).

* **Micro Parte 4.3 – Orçamento Executivo e Cronograma Físico-Financeiro**
  * *Descrição:* Levantamento quantitativo de materiais, cotação de mão de obra e planejamento financeiro mês a mês da obra.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Planilha Orçamentária Analítica e Quantitativo de Materiais** — *Onde resolver:* Engenheiro Orçamentista, Arquiteto ou Construtora responsável.
    * `[ ]` **Cronograma Físico-Financeiro (ou PCI padrão do banco, se financiado)** — *Onde resolver:* Responsável técnico pela obra (usando o modelo oficial da instituição financeira, caso haja financiamento).

#### GRANDE PARTE 5: Financiamento e Mobilização de Obra

* **Micro Parte 5.1 – Aprovação de Crédito / Financiamento (Construção)**
  * *Descrição:* Análise jurídica e de engenharia pelo banco sobre o lote desmembrado e o projeto aprovado, seguida de registro do contrato.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Laudo de Avaliação de Engenharia e Jurídica aprovado pelo Banco** — *Onde resolver:* Agência bancária / Correspondente bancário (entregar matrícula nova do lote, projeto aprovado, alvará, ART/RRT e PCI).
    * `[ ]` **Contrato de Financiamento assinado e registrado (alienação fiduciária na matrícula)** — *Onde resolver:* Banco financiador (emissão do contrato com força de escritura pública) + Cartório de Registro de Imóveis (CRI) para registro.

* **Micro Parte 5.2 – Contratação de Equipe, Seguros e Canteiro de Obras**
  * *Descrição:* Formalização da equipe construtora, regularização trabalhista/previdenciária inicial e instalação do canteiro.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Contrato de Empreitada ou Prestação de Serviços de Mão de Obra** — *Onde resolver:* Construtora ou Empreiteiro contratado (revisado por advogado ou engenheiro gestor).
    * `[ ]` **ART ou RRT de Execução de Obra + Placa de Obra instalada** — *Onde resolver:* Portal do CREA ou CAU (emitida pelo engenheiro/arquiteto responsável técnico pela execução).
    * `[ ]` **Abertura do CNO (Cadastro Nacional de Obras)** — *Onde resolver:* Portal e-CAC da Receita Federal (`cav.receita.fazenda.gov.br`), vinculado ao Alvará de Construção.
    * `[ ]` **Ligação Provisória de Água e Energia de Obra** — *Onde resolver:* Concessionária local de Água/Saneamento e Concessionária de Energia Elétrica (apresentando Alvará de Construção e documento pessoal).

#### GRANDE PARTE 6: Execução da Obra e Regularização Final

* **Micro Parte 6.1 – Execução Física da Obra (Etapas Construtivas)**
  * *Descrição:* Execução das fundações, estrutura, alvenaria, cobertura, instalações, revestimentos e acabamentos em conformidade rigorosa com o projeto aprovado.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Diário de Obra e Relatórios de Vistoria / Medição (inclusive medições do banco)** — *Onde resolver:* Engenheiro/Arquiteto responsável técnico pela obra e engenheiro credenciado do banco (vistorias in loco).
    * `[ ]` **Laudos/Testes de Estanqueidade Hidráulica e Conformidade Elétrica** — *Onde resolver:* Equipe de instalações / Engenheiro responsável pela execução antes de fechar paredes e forros.

* **Micro Parte 6.2 – Habite-se, CND de Obra (Sero) e Averbação na Matrícula**
  * *Descrição:* Legalização final da casa construída perante Prefeitura, Receita Federal e Cartório de Registro de Imóveis.
  * *Checklist antes de avançar (Item + Onde resolver):*
    * `[ ]` **Certidão de Habite-se (Auto de Conclusão de Obra)** — *Onde resolver:* Secretaria de Obras/Urbanismo da Prefeitura Municipal (solicitar vistoria final após conclusão total da obra conforme projeto).
    * `[ ]` **Aferição de Obra no Sero e emissão da CND de Obra (INSS)** — *Onde resolver:* Portal e-CAC / Sistema Sero da Receita Federal (`gov.br`), informando o CNO e o Habite-se (pode ser feito com apoio de contador).
    * `[ ]` **Averbação da Construção na Matrícula do Lote** — *Onde resolver:* Cartório de Registro de Imóveis (CRI) competente (apresentar requerimento, Habite-se e CND da Receita Federal).

### 2. Requisitos de Interface e Funcionalidades (UI/UX)

1. **Visualização Hierárquica Clara:**
   * A página deve exibir as **6 Grandes Partes** como blocos macro expansíveis/recolhíveis (accordions), contendo internamente os cards das **Micro Partes** numeradas (`1.1`, `1.2`, `2.1`, etc.).
   * Cada card de Micro Parte deve exibir: código e título, badge de status (`Pendente`, `Em Andamento`, `Concluída`) e um **indicador visual do Checklist** (ex.: `Checklist: 0/3 resolvidos`).

2. **Checklist Interativo com "Onde Resolver" (Item + Local/Órgão):**
   * Ao abrir uma Micro Parte (em um painel lateral/drawer ou modal), além da descrição da etapa, exiba o **Checklist Obrigatório antes de avançar**.
   * Cada item do checklist deve mostrar claramente:
     * Checkbox interativo;
     * **Documento / Validação** (em destaque);
     * **Tag ou bloco "Onde resolver:"** com ícone de localização/órgão (ex.: `CRI`, `Prefeitura`, `CREA/CAU`, `e-CAC / Receita Federal`, `Arquiteto/Engenheiro`), facilitando saber exatamente onde buscar cada certidão ou documento.
   * **Regra de negócio inteligente:** Se o usuário tentar marcar a Micro Parte como `Concluída` enquanto houver itens do checklist desmarcados, exiba um alerta visual amigável listando quais documentos/validações ainda faltam resolver antes de avançar para a próxima etapa.

3. **Painel Superior de Controle e Métricas:**
   * Progresso geral das Micro Partes (% e contador).
   * Progresso geral dos Itens do Checklist (% de documentos/validações resolvidos).
   * Filtros por **Grande Parte**, **Status** (`Todas`, `Pendentes`, `Em Andamento`, `Concluídas`, `Com Pendências no Checklist`) e campo de busca (que pesquise tanto pelo nome da etapa quanto pelo órgão/local, como "Prefeitura", "Cartório", "Receita").

4. **Persistência e Exportação:**
   * Salvar automaticamente o estado das Micro Partes, cada item do checklist e anotações pessoais no `localStorage`.
   * Botões para **Expandir/Recolher Todas as Grandes Partes**, **Exportar Relatório em Markdown/Texto** (incluindo os itens marcados e pendentes com o "Onde resolver") e **Resetar Dados**.

### 3. Restrições Técnicas

* Gere **apenas um único arquivo HTML** completo, auto-contido (Tailwind CSS via CDN e JavaScript puro), sem dependências externas quebradas e sem omitir nenhuma das 6 Grandes Partes, Micro Partes ou itens do Checklist acima.