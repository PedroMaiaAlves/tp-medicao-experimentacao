<div align="center">

# Profundidade de Uso de Assistentes de IA

### Dashboard e evidências de um survey com profissionais de desenvolvimento de software no Brasil

<p>
  <img alt="Status" src="https://img.shields.io/badge/status-em%20desenvolvimento-4f46e5?style=for-the-badge">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827">
  <img alt="D3.js" src="https://img.shields.io/badge/D3.js-F9A03C?style=for-the-badge&logo=d3&logoColor=white">
</p>

<p>
  Um painel autocontido que transforma respostas de formulário em indicadores,<br>
  testes estatísticos e visualizações sobre diferentes níveis de uso de IA.
</p>

</div>

---

## Sobre o projeto

Este repositório reúne a segunda parte de um trabalho de **Medição e Experimentação em Engenharia de Software**. O estudo investiga como profissionais de desenvolvimento utilizam assistentes de inteligência artificial, desde conversas pontuais até fluxos com agentes e orquestração.

O dashboard processa os dados diretamente no navegador. A partir do arquivo `respostas.csv`, ele executa a triagem das respostas, calcula os indicadores do estudo e gera tabelas e gráficos interativos.

### Níveis analisados

| Nível | Forma de uso |
|:---:|---|
| **N0** | Sem uso regular |
| **N1** | Uso conversacional em chat |
| **N2** | Assistência integrada ao editor |
| **N3** | Delegação de tarefas a agentes |
| **N4** | Autonomia supervisionada |
| **N5** | Orquestração de agentes e integrações |

## Questões de pesquisa

| ID | Questão |
|:---:|---|
| **RQ1** | Como os desenvolvedores se distribuem entre os níveis de profundidade de uso? |
| **RQ2** | A profundidade de uso varia com a senioridade e o tempo de experiência? |
| **RQ3** | A produtividade percebida e a confiança no código gerado variam entre os níveis? |
| **RQ4** | O contexto organizacional está associado à profundidade de uso? |

## Como os dados percorrem o projeto

```mermaid
flowchart LR
    A[respostas.xlsx] -->|exportação| B[respostas.csv]
    B -->|fetch| C[index.html]
    C --> D[Triagem e filtros]
    D --> E[Indicadores e testes]
    E --> F[Gráficos e tabelas]

    style A fill:#eef2ff,stroke:#4f46e5,color:#111827
    style B fill:#ecfeff,stroke:#0891b2,color:#111827
    style C fill:#fff7ed,stroke:#ea580c,color:#111827
    style F fill:#ecfdf5,stroke:#059669,color:#111827
```

Quando o projeto é servido por HTTP, o painel busca `respostas.csv` diretamente. Ao abrir o HTML por duplo clique, ele utiliza uma cópia incorporada dos dados como fallback.

## O que o dashboard apresenta

- composição, validade e margem de erro da amostra;
- motivos de descarte e registros considerados na análise;
- perfil dos participantes por experiência, senioridade, porte e tipo de empresa;
- distribuição dos níveis N0–N5 e das faixas Básico, Delegação e Autônomo;
- escalas Likert de produtividade percebida e confiança no código;
- testes não paramétricos com correção de Holm;
- comparações post-hoc de Dunn;
- alfa de Cronbach, correlações entre itens e concordância ponderada;
- contexto organizacional, políticas, ferramentas fornecidas e barreiras;
- linha do tempo e evidências da coleta.

## Executando localmente

### Opção recomendada

Na raiz do repositório, inicie um servidor HTTP simples:

```bash
python -m http.server 8000
```

Depois, abra no navegador:

```text
http://localhost:8000
```

O `index.html` carregará automaticamente o arquivo `respostas.csv`.

### Abertura direta

Também é possível abrir `index.html` por duplo clique. Nesse modo, o navegador normalmente bloqueia a leitura de arquivos locais por `fetch`, então o dashboard usa a cópia incorporada do CSV.

## Atualizando os dados

1. Exporte ou converta a planilha para CSV em **UTF-8**, usando vírgula como separador.
2. Salve o arquivo com o nome `respostas.csv` na raiz do projeto.
3. Inicie o servidor local e atualize a página.

Os cabeçalhos devem permanecer compatíveis com as perguntas do formulário. O parser aceita campos entre aspas e respostas que contenham vírgulas.

> [!IMPORTANT]
> Se o CSV for alterado, a versão servida por HTTP será atualizada automaticamente ao recarregar a página. A cópia incorporada no HTML só muda quando o `index.html` é regenerado.

## Metodologia estatística

O painel aplica testes não paramétricos com nível de significância de **α = 0,05**. Os seis testes associados às RQ2–RQ4 recebem correção de Holm. Quando necessário, as comparações utilizam as faixas definidas no protocolo:

- **Básico:** N0–N2;
- **Delegação:** N3;
- **Autônomo:** N4–N5.

Também são calculadas medidas de confiabilidade e validação, incluindo alfa de Cronbach, correlações entre itens e kappa ponderado.

## Estrutura do repositório

```text
.
├── index.html                                      # Dashboard interativo
├── respostas.csv                                   # Fonte carregada pelo painel
├── respostas.xlsx                                  # Planilha original
├── Profundidade de Uso de Assistentes de IA v2 (1).pdf
├── Profundidade de Uso de IA — Parte 2.pdf
└── README.md
```

## Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| **HTML5 e CSS3** | Estrutura, responsividade e temas claro/escuro |
| **JavaScript** | Pipeline de dados, filtros e cálculos estatísticos |
| **D3.js** | Escalas, eixos e visualizações interativas |
| **CSV** | Fonte de dados portátil e legível pelo navegador |
| **Mermaid** | Documentação visual do fluxo de dados |

## Limitações

- a amostra é de conveniência e bola de neve;
- os resultados descrevem a amostra observada e não todos os desenvolvedores do Brasil;
- filtros com poucos participantes produzem maior incerteza;
- mudanças no instrumento e na coleta devem ser consideradas na interpretação.

## Dados e privacidade

Antes de publicar este repositório, revise os arquivos de dados e remova informações pessoais, respostas abertas sensíveis e identificadores de empresas. O dashboard normaliza alguns campos para apresentação, mas isso não substitui a anonimização dos arquivos-fonte.

---

<div align="center">
  <sub>Projeto acadêmico de Medição e Experimentação em Engenharia de Software.</sub>
</div>
