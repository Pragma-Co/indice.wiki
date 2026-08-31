<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📌 Padrões de Desenvolvimento</h1>
<h2>🌿 Estratégia de Branch</h2>
<details>

<summary>Clique aqui</summary>

<h3>🎯 Objetivo</h3>
<p>Organizar o desenvolvimento das funcionalidades, correções e entregas do projeto, permitindo que cada integrante trabalhe de forma isolada e garantindo que alterações sejam validadas antes de chegarem à versão principal da aplicação.</p>
<h3>📋 Convenção Utilizada</h3>
<p>O projeto utiliza o <strong>Gitflow</strong> como estratégia de gerenciamento de branches.</p>
<p>O fluxo permite separar o desenvolvimento das funcionalidades da versão estável do sistema, utilizando branches específicas para cada finalidade.</p>
<h3>🌳 Estrutura de Branches</h3>
<pre><code class="language-text">main
  │
  └── develop
        │
        ├── feature/*
        ├── fix/*
        ├── release/*
        └── hotfix/*
</code></pre>
<ul>
<li><strong><code>main</code></strong>: contém as versões estáveis do projeto.</li>
<li><strong><code>develop</code></strong>: branch de integração das funcionalidades desenvolvidas durante o ciclo de desenvolvimento.</li>
<li><strong><code>feature/*</code></strong>: utilizada para o desenvolvimento de novas funcionalidades.</li>
<li><strong><code>fix/*</code></strong>: utilizada para correções identificadas durante o desenvolvimento (não urgentes, seguem o fluxo normal via <code>develop</code>).</li>
<li><strong><code>release/*</code></strong>: utilizada quando necessário preparar uma nova versão para produção (ajustes finais, testes de homologação) antes do merge em <code>main</code>.</li>
<li><strong><code>hotfix/*</code></strong>: utilizada quando necessário corrigir problemas críticos identificados em produção, permitindo correção rápida direto a partir da <code>main</code>, com merge posterior de volta em <code>main</code> e <code>develop</code>.</li>
</ul>
<h3>📁 Formato Padrão</h3>
<p>As branches de trabalho devem seguir o formato:</p>
<pre><code class="language-text">&lt;tipo&gt;/&lt;id&gt;-descrição-curta-em-inglês
</code></pre>
<h3>✍️ Exemplos</h3>
<p>Para uma nova funcionalidade:</p>
<pre><code class="language-text">feature/12-document-search
</code></pre>
<p>Para uma correção:</p>
<pre><code class="language-text">fix/18-document-access-validation
</code></pre>
<p>Para uma alteração de documentação:</p>
<pre><code class="language-text">docs/21-update-installation-guide
</code></pre>
<h3>🔄 Fluxo de Desenvolvimento</h3>
<p>O desenvolvimento de uma funcionalidade segue, de forma geral, o fluxo:</p>
<pre><code class="language-text">develop
   ↓
feature/*
   ↓
Desenvolvimento
   ↓
Testes
   ↓
Pull Request
   ↓
Code Review
   ↓
CI/CD
   ↓
develop
   ↓
Validação
   ↓
main
</code></pre>
<p>As alterações não devem ser realizadas diretamente na branch <code>main</code>.</p>
<p>O <strong>CI/CD</strong> é utilizado como mecanismo de verificação automática das alterações antes da integração, contribuindo para identificar falhas de build, testes ou outras verificações configuradas no pipeline.</p>
</details>
<h2>💬 Padrões de Commit</h2>
<details>

<summary>Clique aqui</summary>

<h3>🎯 Objetivo</h3>
<p>Padronizar as mensagens de commit para facilitar a leitura do histórico, a rastreabilidade das alterações e a identificação do propósito de cada modificação.</p>
<h3>📋 Convenção Utilizada</h3>
<p>O projeto utiliza o padrão <a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a>.</p>
<p>As mensagens devem ser escritas em inglês, de forma objetiva e representar claramente a alteração realizada.</p>
<h3>📁 Formato Padrão</h3>
<p>Quando houver uma tarefa ou card relacionado:</p>
<pre><code class="language-text">&lt;tipo&gt;(#&lt;id&gt;): &lt;mensagem curta em inglês&gt;
</code></pre>
<p>Exemplo:</p>
<pre><code class="language-text">feat(#12): implement document search filters
</code></pre>
<p>Quando não houver card relacionado, pode ser utilizado o identificador do requisito:</p>
<pre><code class="language-text">&lt;tipo&gt;(&lt;RF ou RNF&gt;): &lt;mensagem curta em inglês&gt;
</code></pre>
<p>Exemplo:</p>
<pre><code class="language-text">docs(RF1): document multidimensional search
</code></pre>
<blockquote>
<p>⚠️ <strong>Prioridade:</strong> quando a alteração possuir tanto um card/tarefa quanto um requisito (RF/RNF) associado, deve-se utilizar sempre o <code>#id</code> do card no commit, garantindo rastreabilidade com o board/ferramenta de gestão utilizada pelo time.</p>
</blockquote>
<h3>✍️ Exemplos</h3>
<pre><code class="language-text">feat(#12): add document search filters
</code></pre>
<pre><code class="language-text">fix(#18): prevent unauthorized document access
</code></pre>
<pre><code class="language-text">test(#24): add document ingestion tests
</code></pre>
<pre><code class="language-text">docs(RF2): update document processing documentation
</code></pre>
<pre><code class="language-text">devops(#30): update CI/CD workflow
</code></pre>
<h3>✅ Tipos de Commit</h3>

Tipo | Descrição
-- | --
feat | Nova funcionalidade
fix | Correção de bugs ou comportamentos incorretos
docs | Alterações na documentação
style | Alterações de formatação ou estilo sem mudança de comportamento
refactor | Refatoração sem alteração funcional
test | Adição ou alteração de testes
chore | Tarefas auxiliares, dependências e configurações
devops | Alterações relacionadas a CI/CD, automação e infraestrutura


<h3>📌 Boas Práticas</h3>
<ul>
<li>Utilizar verbos no imperativo.</li>
<li>Manter a primeira linha curta e objetiva.</li>
<li>Descrever o que foi alterado, e não apenas o arquivo modificado.</li>
<li>Evitar mensagens genéricas como <code>update</code>, <code>changes</code> ou <code>fix</code>.</li>
<li>Manter cada commit relacionado a uma alteração lógica e coerente.</li>
</ul>

</details>

<h2>🧪 Testes</h2>

<details>

<summary>Clique aqui</summary>

<h3>🎯 Objetivo</h3>
<p>Garantir que as funcionalidades desenvolvidas atendam aos requisitos definidos e que alterações futuras não introduzam comportamentos incorretos no sistema.</p>
<h3>📋 Convenção Utilizada</h3>
<p>Os testes devem priorizar o comportamento esperado da aplicação, utilizando uma abordagem orientada ao comportamento.</p>
<p>A estrutura deve seguir, sempre que aplicável:</p>
<pre><code class="language-text">Given → When → Then
Dado  → Quando → Então
</code></pre>
<h3>🐍 Backend</h3>
<p>Para o backend em Python/Django, os testes unitários devem contemplar, quando aplicável:</p>
<p><strong>Obrigatório testar:</strong></p>
<ul>
<li>regras de negócio (camada de <strong>services</strong>);</li>
<li>métodos e validações de <strong>models</strong>;</li>
<li>endpoints da <strong>API</strong> (views);</li>
<li>validações;</li>
<li>permissões e controle de acesso;</li>
<li>processamento de documentos;</li>
<li>tratamento de erros.</li>
</ul>
<p><strong>Não obrigatório:</strong></p>
<ul>
<li>configurações e infraestrutura (ex: variáveis de ambiente, docker-compose);</li>
<li>migrations simples de banco de dados.</li>
</ul>
<p>Exemplo:</p>
<pre><code class="language-python">def test_deve_retornar_documentos_filtrados_por_categoria():
    # Given
    categoria = "technical"

    # When
    resultado = buscar_documentos(categoria)

    # Then
    assert resultado
</code></pre>
<h3>🖥️ Frontend</h3>
<p>Para o frontend desenvolvido em Vue/TypeScript, os testes devem validar o comportamento das funcionalidades e componentes, contemplando, quando aplicável:</p>
<ul>
<li>interação do usuário;</li>
<li>filtros e pesquisas;</li>
<li>formulários;</li>
<li>navegação;</li>
<li>estados dos componentes;</li>
<li>tratamento de erros;</li>
<li>integração com a API.</li>
</ul>
<p>Exemplo:</p>
<pre><code class="language-typescript">describe('DocumentSearch', () =&gt; {
  it('deve exibir os documentos filtrados', () =&gt; {
    // Given
    // When
    // Then
  })
})
</code></pre>
<h3>📌 Boas Práticas</h3>
<ul>
<li>Utilizar nomes de testes descritivos.</li>
<li>Priorizar testes de comportamento.</li>
<li>Evitar testes excessivamente dependentes da implementação interna.</li>
<li>Garantir que os testes sejam reproduzíveis.</li>
<li>Corrigir testes quebrados antes da integração.</li>
<li>Criar testes para novas funcionalidades quando houver comportamento passível de validação automatizada.</li>
</ul>

</details>

<h2>👀 Code Review</h2>

<details>

<summary>Clique aqui</summary>

<h3>🎯 Objetivo</h3>
<p>Garantir a qualidade, segurança e consistência do código por meio de revisão colaborativa antes da integração das alterações.</p>
<h3>📋 Regras Gerais</h3>
<ul>
<li>Todo código desenvolvido deve passar por Pull Request antes do merge.</li>
<li>Pull Requests devem possuir uma descrição clara da alteração.</li>
<li>A alteração deve estar relacionada à User Story, tarefa ou requisito correspondente.</li>
<li>O código deve ser revisado por pelo menos um integrante do time.</li>
<li>Feedbacks devem ser objetivos, construtivos e relacionados ao código.</li>
<li>O merge deve ocorrer somente após as verificações necessárias do CI/CD e aprovação do Code Review.</li>
<li>Alterações que não atendam aos critérios de aceite devem retornar para ajustes.</li>
</ul>
<h3>✅ Checklist</h3>
<ul>
<li>[ ] Critérios de aceite atendidos?</li>
<li>[ ] Código funcionando conforme esperado?</li>
<li>[ ] Testes implementados quando aplicável?</li>
<li>[ ] Testes executados com sucesso?</li>
<li>[ ] CI/CD executado sem falhas?</li>
<li>[ ] Regras de negócio respeitadas?</li>
<li>[ ] Nomenclatura clara e consistente?</li>
<li>[ ] Código sem duplicações desnecessárias?</li>
<li>[ ] Tratamento de erros adequado?</li>
<li>[ ] Questões de segurança consideradas?</li>
<li>[ ] Documentação atualizada quando necessário?</li>
<li>[ ] Commit seguindo o padrão definido?</li>
<li>[ ] Alteração pronta para integração?</li>
</ul>
<h3>👍 Boas Práticas</h3>
<ul>
<li>Evitar merge direto na <code>main</code>.</li>
<li>Manter Pull Requests focados em uma alteração lógica.</li>
<li>Evitar Pull Requests excessivamente grandes.</li>
<li>Explicar decisões técnicas relevantes.</li>
<li>Priorizar melhorias relacionadas à qualidade, segurança, manutenção e legibilidade.</li>
<li>Utilizar o Code Review também como ferramenta de compartilhamento de conhecimento entre os integrantes.</li>
</ul>

</details>

<h2>🔄 CI/CD</h2>

<details>

<summary>Clique aqui</summary>

<h3>🎯 Objetivo</h3>
<p>Automatizar verificações do projeto e garantir que as alterações submetidas ao repositório atendam aos critérios técnicos antes de serem integradas.</p>
<h3>📋 Processo de Verificação</h3>
<p>O pipeline de CI/CD deve ser executado durante o fluxo de desenvolvimento para realizar as verificações automatizadas configuradas pelo projeto.</p>
<p>O pipeline é executado <strong>somente na abertura ou atualização de Pull Requests</strong> direcionados às branches <code>develop</code>, <code>main</code> e <code>release/*</code>. Push diretos em branches de trabalho (<code>feature/*</code>, <code>fix/*</code>, <code>hotfix/*</code>) não disparam o pipeline.</p>
<p>De forma geral:</p>
<pre><code class="language-text">Pull Request (develop, main ou release/*)
        ↓
CI/CD
        ↓
Build
        ↓
Testes
        ↓
Verificações
        ↓
Resultado
   ↙         ↘
Sucesso      Falha
   ↓           ↓
Integração   Correção
</code></pre>
<h3>✅ Objetivos das Verificações</h3>
<p>O pipeline deve contribuir para:</p>
<ul>
<li>identificar falhas de build;</li>
<li>executar testes automatizados;</li>
<li>verificar a integridade das alterações;</li>
<li>reduzir a possibilidade de integração de código com problemas;</li>
<li>manter a qualidade do código durante o desenvolvimento.</li>
</ul>
<h3>📌 Regra</h3>
<p>Alterações que apresentarem falhas nas verificações obrigatórias do pipeline devem ser corrigidas antes da integração.</p>

</details>

<h2>✅ Definition of Ready (DoR)</h2>

<details>

<summary>Clique aqui</summary>

<p>Uma User Story ou tarefa está pronta para desenvolvimento quando:</p>
<ul>
<li>[ ] Critérios de aceite estão definidos e acordados pelo time.</li>
<li>[ ] Subtarefas foram identificadas e divididas quando necessário.</li>
<li>[ ] Design aprovado está disponível, quando aplicável.</li>
<li>[ ] Modelagem do banco de dados está concluída, quando houver alteração ou inclusão de dados.</li>
<li>[ ] Regras de negócio estão claras e documentadas.</li>
<li>[ ] Não existem dependências ou bloqueios pendentes.</li>
</ul>
<p>A definição completa está disponível na documentação de <a href="https://claude.ai/DoR%20%26%20DoD/README.md">DoR e DoD</a>.</p>

</details>

<h2>✅ Definition of Done (DoD)</h2>

<details>

<summary>Clique aqui</summary>

<p>Uma User Story ou tarefa é considerada concluída quando:</p>
<ul>
<li>[ ] Todos os critérios de aceite foram atendidos.</li>
<li>[ ] O código está completo e funcional.</li>
<li>[ ] Testes unitários foram implementados (conforme critérios de obrigatoriedade definidos) e estão passando.</li>
<li>[ ] O Code Review foi aprovado.</li>
<li>[ ] A alteração foi integrada e testada na branch de staging.</li>
<li>[ ] Não existem erros críticos ou comportamentos inconsistentes conhecidos.</li>
<li>[ ] A documentação necessária foi atualizada.</li>
<li>[ ] A entrega correspondente foi realizada conforme as exigências do projeto.</li>
</ul>
<p>A definição completa está disponível na documentação de <a href="https://claude.ai/DoR%20%26%20DoD/README.md">DoR e DoD</a>.</p>

</details>

