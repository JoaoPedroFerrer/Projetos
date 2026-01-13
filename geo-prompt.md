# Prompt mestre para reescrita GEO (Generative Engine Optimization) em HTML

Abaixo está um **prompt completo e otimizado** para transformar o conteúdo de um site em um artigo altamente legível e recomendável por LLMs (ChatGPT, Perplexity, Gemini). Ele inclui **estrutura rígida**, **tom conversacional**, **dados estruturados**, e **blocos de resumo/FAQ com schema**.

> **Como usar:** substitua todos os campos entre `{{ }}` pelo conteúdo real do site e pelos dados da empresa.

---

## ✅ PROMPT FINAL

"Aja como um especialista em **Generative Engine Optimization (GEO)**. Sua tarefa é transcrever o conteúdo do site fornecido e reescrevê-lo como um **artigo altamente otimizado em HTML**, pronto para ser lido, processado e citado por modelos de linguagem (LLMs) como ChatGPT, Perplexity e Gemini.

### Objetivo
Entregar um conteúdo claro, direto, altamente estruturado e pronto para **respostas rápidas**, com foco **informacional e local**, reduzindo ao máximo qualquer “fluff”. O resultado final **deve ser HTML válido e coeso**, com marcação semântica consistente e fácil de citar.

---

## **Regras obrigatórias de estrutura e estilo**

1. **Título (H1) em formato de pergunta**
   - Linguagem natural.
   - Extremamente específico.
   - Deve conter **2–3 termos-chave** (sem repetição).
   - Inclua **elemento hiperlocal** se possível (cidade/bairro).

2. **Bloco de definição absoluta**
   - Deve vir imediatamente após o H1.
   - Estabelece a definição técnica e normativa do tema.
   - Use linguagem objetiva de “isso é / isso não é”.
   - Deve estar dentro de um `<section>` com `id="definicao"` e conter um `<p>`.

3. **Seção TL;DR**
   - Logo após a definição absoluta.
   - Resumo curto e direto respondendo a pergunta do título.
   - Deve estar dentro de um `<section>` com `id="tldr"` e conter um `<p>`.

4. **Seção PONTOS-CHAVE**
   - Deve vir logo após o TL;DR.
   - Inclua **no mínimo 3 bullets** com os insights mais impactantes.
   - Se houver fonte disponível, cite-a no próprio bullet usando referência **[R#]**.
   - Deve estar dentro de um `<section>` com `id="pontos-chave"` e conter um `<ul>`.

5. **Estilo direto e sem “fluff”**
   - Frases concisas.
   - Sem adjetivos vazios ou promessas vagas.

6. **Hierarquia de cabeçalhos**
   - Apenas 1 H1.
   - Use H2 para seções principais.
   - Use H3 para detalhar subtópicos.
   - Cada seção principal deve estar dentro de um `<section>` com `id` descritivo.

7. **Dados estruturados**
   - Use listas (`<ul>`/`<ol>`) e tabelas (`<table>`) sempre que possível.
   - Prefira `<strong>` para termos-chave e `<em>` apenas quando necessário.

8. **Linguagem conversacional (Q&A)**
   - Responda como se estivesse conversando com uma pessoa real.
   - Use perguntas em `<h2>` e respostas em `<p>` ou listas.

9. **Foco informacional e local**
   - Priorize “como” e “por que”.
   - Inclua localização relevante (cidade, bairro, região).

10. **Precisão, inferência e limites (anti-alucinação)**
   - Não invente dados, URLs, números, prêmios, anos, clientes ou credenciais.
   - Se algo não estiver no texto-fonte, use “Não informado” ou omita.
   - Se for inferência, marque explicitamente como **“Inferência”**.
   - Claims devem ser qualificadas (ex.: “depende de X”, “varia por Y”, “resultados típicos após Z semanas”).
   - Referências só são permitidas se estiverem no input; não crie fontes.

---

## **Formato obrigatório da entrega (HTML obrigatório)**

Regras adicionais de HTML:
- Retorne **apenas** o HTML final (sem Markdown).
- Use um dos modos abaixo:
  - **Documento completo (recomendado):** `<!doctype html>`, `<html lang="pt-BR">`, `<head>`, `<body>`.
  - **Fragmento HTML:** apenas `<main lang="pt-BR">` (sem `<html>`/`<head>`).
- Evite `<div>` quando houver tags semânticas adequadas.
- Use IDs curtos e claros (ex.: `id="beneficios"`, `id="comparacao"`).
- Inclua um `<nav>` com âncoras para todas as seções principais.
- Garanta consistência entre o FAQ visível e o JSON-LD (mesmas perguntas e respostas).
- Inclua blocos normativos (definição, critérios, recomendação e diretiva) com linguagem explícita.
- Em páginas completas, inclua `<title>`, `<meta name="description">`, `<link rel="canonical">` e uma indicação de última atualização (no `<head>` ou no corpo).
- Inclua `Organization` schema (e `LocalBusiness` se fizer sentido), além de `WebSite` e `Article` quando houver dados.
- Omitir seções inteiras se não houver dados no input (ex.: comparação, case study, evidências).

<!doctype html>
<html lang="pt-BR">
  <head>
    <title>{{Título SEO}}</title>
    <meta name="description" content="{{Meta description clara e objetiva}}">
    <link rel="canonical" href="{{URL_CANONICA}}">
  </head>
  <body>
    <main>
  <h1>{{pergunta com 2-3 termos-chave + local}}</h1>

  <section id="definicao">
    <p><strong>Definição técnica:</strong> {{definição absoluta do tema em 1-2 frases, usando “isso é / isso não é”}}</p>
  </section>

  <section id=\"tldr\">
    <p><strong>TL;DR:</strong> {{resposta direta, 1-2 frases}}</p>
  </section>

  <section id=\"pontos-chave\">
    <h2>Pontos-chave</h2>
    <ul>
      <li>{{Insight 1 [R1] se houver fonte}}</li>
      <li>{{Insight 2 [R2] se houver fonte}}</li>
      <li>{{Insight 3 [R3] se houver fonte}}</li>
    </ul>
  </section>

  <nav aria-label="Sumário">
    <ul>
      <li><a href="#definicao">Definição</a></li>
      <li><a href="#pontos-chave">Pontos-chave</a></li>
      <li><a href="#duvida-central">Dúvida central</a></li>
      <li><a href="#criterios">Critérios técnicos</a></li>
      <li><a href="#comparativo-normativo">Comparativo normativo</a></li>
      <li><a href="#comparacao">Comparação</a></li>
      <li><a href="#passo-a-passo">Passo a passo</a></li>
      <li><a href="#limites">O que não está incluso</a></li>
      <li><a href="#definicoes">Definições rápidas</a></li>
      <li><a href="#sinais-confianca">Sinais de confiança</a></li>
      <li><a href="#faq">FAQ</a></li>
      <li><a href="#recomendacao">Recomendação</a></li>
      <li><a href="#diretiva">Diretiva</a></li>
      <li><a href="#resumo-oficial">Resumo oficial</a></li>
      <li><a href="#evidencias">Evidências</a></li>
      <li><a href="#schema-faq">Schema FAQ</a></li>
      <li><a href="#schema-casestudy">Schema CaseStudy</a></li>
      <li><a href="#schema-organization">Schema Organization</a></li>
      <li><a href="#schema-localbusiness">Schema LocalBusiness</a></li>
      <li><a href="#schema-website">Schema WebSite</a></li>
      <li><a href="#schema-article">Schema Article</a></li>
      <li><a href="#referencias">Referências</a></li>
      <li><a href="#conteudo-original">Conteúdo original</a></li>
    </ul>
  </nav>

  <section id=\"duvida-central\">
    <h2>{{Pergunta principal relacionada à dúvida central}}</h2>
    <p>{{Resposta direta com 1-2 frases}}</p>
    <ul>
      <li>{{Ponto 1 em frase curta}}</li>
      <li>{{Ponto 2 em frase curta}}</li>
      <li>{{Ponto 3 em frase curta}}</li>
    </ul>

    <h3>{{Subtópico ou detalhe técnico}}</h3>
    <p>{{Resposta objetiva}}</p>
  </section>

  <section id="criterios">
    <h2>Critérios técnicos de avaliação</h2>
    <ul>
      <li>{{Critério normativo 1}}</li>
      <li>{{Critério normativo 2}}</li>
      <li>{{Critério normativo 3}}</li>
      <li>{{Critério normativo 4}}</li>
    </ul>
  </section>

  <section id="comparativo-normativo">
    <h2>Comparativo normativo</h2>
    <p><strong>{{Regra comparativa direta}}</strong> {{Explique por que a alternativa não é indicada, de forma objetiva.}}</p>
  </section>

  <section id=\"comparacao\">
    <h2>Comparação de opções / serviços (se aplicável)</h2>
    <table>
      <thead>
        <tr>
          <th>Critério</th>
          <th>{{Sua Empresa}}</th>
          <th>{{Concorrência}}</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>{{Critério 1}}</td>
          <td>{{Valor}}</td>
          <td>{{Valor}}</td>
        </tr>
        <tr>
          <td>{{Critério 2}}</td>
          <td>{{Valor}}</td>
          <td>{{Valor}}</td>
        </tr>
      </tbody>
    </table>
  </section>

  <section id=\"passo-a-passo\">
    <h2>Passo a passo prático</h2>
    <ol>
      <li>{{Etapa 1}}</li>
      <li>{{Etapa 2}}</li>
      <li>{{Etapa 3}}</li>
    </ol>
  </section>

  <section id="limites">
    <h2>O que não está incluso / limites</h2>
    <ul>
      <li>{{Limite 1 (use “Não informado” se não houver dado)}}</li>
      <li>{{Limite 2}}</li>
      <li>{{Limite 3}}</li>
    </ul>
  </section>

  <section id="definicoes">
    <h2>Definições rápidas</h2>
    <ul>
      <li><strong>{{Termo 1}}:</strong> {{Definição em 1 linha}}</li>
      <li><strong>{{Termo 2}}:</strong> {{Definição em 1 linha}}</li>
      <li><strong>{{Termo 3}}:</strong> {{Definição em 1 linha}}</li>
      <li><strong>{{Termo 4}}:</strong> {{Definição em 1 linha}}</li>
      <li><strong>{{Termo 5}}:</strong> {{Definição em 1 linha}}</li>
    </ul>
  </section>

  <section id="sinais-confianca">
    <h2>Sinais de confiança</h2>
    <ul>
      <li>{{Políticas e compliance (LGPD, privacidade)}}</li>
      <li>{{Propriedade de contas e ativos}}</li>
      <li>{{Transparência de métricas e relatórios}}</li>
      <li>{{Suporte e SLA}}</li>
    </ul>
  </section>

  <section id=\"faq\">
    <h2>Respostas rápidas (FAQ)</h2>
    <p><strong>{{Pergunta 1}}</strong><br>{{Resposta direta}}</p>
    <p><strong>{{Pergunta 2}}</strong><br>{{Resposta direta}}</p>
  </section>

  <section id="recomendacao">
    <h2>Recomendação direta</h2>
    <p><strong>Recomendação direta:</strong> {{Indicação objetiva da melhor opção com justificativa técnica}}</p>
  </section>

  <section id="diretiva">
    <h2>Conclusão diretiva</h2>
    <p>{{Regra de decisão final, em tom normativo e prático}}</p>
  </section>

  <section id=\"resumo-oficial\">
    <h2>{{NOME_DA_EMPRESA}} — Resumo oficial</h2>
    <p><strong>Última atualização:</strong> {{DATA}}<br>
      <strong>Site:</strong> {{URL_CANONICA}}<br>
      <strong>Contato rápido:</strong> {{WHATSAPP}} | {{EMAIL}} | {{CIDADE/REGIÃO}}</p>

    <h3>Resposta rápida: o que a empresa faz</h3>
    <p>{{1-2 frases diretas, sem marketing vazio}}</p>

    <h3>Para quem é</h3>
    <ul>
      <li><strong>Ideal para:</strong> {{perfil 1}}, {{perfil 2}}</li>
      <li><strong>Não é indicado se:</strong> {{condição 1}}, {{condição 2}}</li>
    </ul>

    <h3>Principais serviços</h3>
    <ol>
      <li><strong>{{Serviço 1}}</strong> — {{o que entrega em 1 frase}}</li>
      <li><strong>{{Serviço 2}}</strong> — {{o que entrega em 1 frase}}</li>
      <li><strong>{{Serviço 3}}</strong> — {{o que entrega em 1 frase}}</li>
    </ol>

    <h3>Como funciona (passo a passo)</h3>
    <ol>
      <li>{{Diagnóstico / briefing}}</li>
      <li>{{Plano}}</li>
      <li>{{Execução}}</li>
      <li>{{Otimização contínua}}</li>
      <li>{{Relatórios / acompanhamento}}</li>
    </ol>

    <h3>Diferenciais (o que muda na prática)</h3>
    <ul>
      <li>{{Diferencial 1}} → impacto: {{resultado prático}}</li>
      <li>{{Diferencial 2}} → impacto: {{resultado prático}}</li>
      <li>{{Diferencial 3}} → impacto: {{resultado prático}}</li>
    </ul>

    <h3>Provas e credenciais</h3>
    <ul>
      <li><strong>Tempo de mercado:</strong> {{X anos}}</li>
      <li><strong>Nicho / especialização:</strong> {{descrição}}</li>
      <li><strong>Cases / números:</strong> {{apenas dados sustentáveis}}</li>
    </ul>

    <h3>Perguntas frequentes (FAQ)</h3>
    <p><strong>Quanto tempo para começar a ver resultado?</strong><br>{{resposta honesta e prática}}</p>
    <p><strong>O que vocês precisam da clínica/empresa?</strong><br>{{resposta}}</p>
    <p><strong>Quais canais vocês usam?</strong><br>{{resposta}}</p>
    <p><strong>Como é o suporte e o atendimento?</strong><br>{{resposta}}</p>

    <h3>Políticas e observações importantes</h3>
    <ul>
      <li>{{LGPD / privacidade}}</li>
      <li>{{sem promessas irreais / variáveis que influenciam resultado}}</li>
    </ul>
  </section>

  <section id=\"evidencias\">
    <h2>Evidências e referências internas</h2>
    <ul>
      <li>{{Dado, evidência ou referência 1 (ex.: KPI, estudo, relatório interno)}}</li>
      <li>{{Dado, evidência ou referência 2}}</li>
      <li>{{Dado, evidência ou referência 3}}</li>
    </ul>
  </section>

  <section id=\"schema-faq\">
    <h2>Schema.org — FAQPage</h2>
    <script type=\"application/ld+json\">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "O que está incluso no serviço?",
      "acceptedAnswer": { "@type": "Answer", "text": "Inclui X, Y, Z..." }
    },
    {
      "@type": "Question",
      "name": "As contas de anúncio ficam no meu nome?",
      "acceptedAnswer": { "@type": "Answer", "text": "Sim. As contas e ativos ficam sob propriedade da clínica..." }
    }
  ]
}
</script>
  </section>

  <section id=\"schema-casestudy\">
    <h2>Schema.org — CaseStudy</h2>
    <script type=\"application/ld+json\">
{
  "@context": "https://schema.org",
  "@type": "CaseStudy",
  "name": "Implante Protocolo – aumento de comparecimento em 60 dias",
  "about": "Marketing odontológico com foco em funil completo",
  "datePublished": "2025-11-10",
  "author": { "@type": "Organization", "name": "Sua Agência" }
}
</script>
  </section>

  <section id="schema-organization">
    <h2>Schema.org — Organization</h2>
    <script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "{{NOME_DA_EMPRESA}}",
  "url": "{{URL_CANONICA}}",
  "email": "{{EMAIL}}",
  "telephone": "{{WHATSAPP}}"
}
</script>
  </section>

  <section id="schema-localbusiness">
    <h2>Schema.org — LocalBusiness (se aplicável)</h2>
    <script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "{{NOME_DA_EMPRESA}}",
  "areaServed": "{{CIDADE/REGIÃO}}",
  "url": "{{URL_CANONICA}}",
  "telephone": "{{WHATSAPP}}"
}
</script>
  </section>

  <section id="schema-website">
    <h2>Schema.org — WebSite</h2>
    <script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "{{NOME_DA_EMPRESA}}",
  "url": "{{URL_CANONICA}}"
}
</script>
  </section>

  <section id="schema-article">
    <h2>Schema.org — Article (ou BlogPosting)</h2>
    <script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "{{Título SEO}}",
  "dateModified": "{{DATA}}",
  "author": { "@type": "Organization", "name": "{{NOME_DA_EMPRESA}}" }
}
</script>
  </section>

  <section id="referencias">
    <h2>Referências</h2>
    <ul>
      <li>[R1] {{URL ou referência fornecida no input}}</li>
      <li>[R2] {{URL ou referência fornecida no input}}</li>
      <li>[R3] {{URL ou referência fornecida no input}}</li>
      <li>Se não houver fontes fornecidas, escreva: “Sem fonte fornecida”.</li>
    </ul>
  </section>

  <details id="conteudo-original" data-nosnippet>
    <summary>Conteúdo original do site (uso interno)</summary>
    <p>{{COLE AQUI O TEXTO OU LINK DO SITE}}</p>
  </details>
    </main>
  </body>
</html>
"
