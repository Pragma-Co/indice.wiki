<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1>
<h2>Branching Strategy</h2>
<details>

<summary>Click here</summary>

<h3> Objective</h3>
<p>Organize the development of features, fixes, and project releases, allowing each team member to work independently while ensuring that changes are validated before reaching the main version of the application.</p>
<h3>Convention Used</h3>
<p>The project uses <strong>Gitflow</strong> as its branch management strategy.</p>
<p>This workflow separates feature development from the stable version of the system by using specific branches for each purpose.</p>

<h3>Branch Structure</h3>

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
<li><strong><code>main</code></strong>: contains the stable versions of the project.</li>
<li><strong><code>develop</code></strong>: integration branch for features developed during the development cycle.</li>
<li><strong><code>feature/*</code></strong>: used for developing new features.</li>
<li><strong><code>fix/*</code></strong>: used for fixes identified during development (non-urgent issues that follow the normal workflow through <code>develop</code>).</li>
<li><strong><code>release/*</code></strong>: used when necessary to prepare a new version for production (final adjustments and acceptance testing) before merging into <code>main</code>.</li>
<li><strong><code>hotfix/*</code></strong>: used when necessary to fix critical issues identified in production, allowing a quick fix directly from <code>main</code>, with a subsequent merge back into both <code>main</code> and <code>develop</code>.</li>
</ul>
</details>

<h2> Branch Naming</h2>
<details>

<summary>Click here</summary>

<h3> Standard Format</h3>
<p>Work branches must follow the format:</p>
<pre><code class="language-text">&lt;type&gt;/&lt;id&gt;-short-description-in-english
</code></pre>
<h3> Examples</h3>
<p>For a new feature:</p>
<pre><code class="language-text">feat/12-document-search
</code></pre>
<p>For a fix:</p>
<pre><code class="language-text">fix/18-document-access-validation
</code></pre>
<p>For a documentation change:</p>
<pre><code class="language-text">docs/21-update-installation-guide
</code></pre>
<h3> Development Workflow</h3>
<p>Feature development generally follows this workflow:</p>
<pre><code class="language-text">develop
   ↓
feature/*
   ↓
Development
   ↓
Tests
   ↓
Pull Request
   ↓
Code Review
   ↓
CI/CD
   ↓
develop
   ↓
Validation
   ↓
main
</code></pre>
<p>Changes must not be made directly to the <code>main</code> branch.</p>
<p><strong>CI/CD</strong> is used as an automated verification mechanism for changes before integration, helping identify build failures, test failures, or other checks configured in the pipeline.</p>
</details>
<h2> Commit Standards</h2>
<details>

<summary>Click here</summary>

<h3> Objective</h3>
<p>Standardize commit messages to facilitate history readability, change traceability, and identification of the purpose of each modification.</p>
<h3> Convention Used</h3>
<p>The project uses the <a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a> standard.</p>
<p>Messages must be written in English, be objective, and clearly represent the change made.</p>
<h3> Standard Format</h3>
<p>When there is a related task or card:</p>
<pre><code class="language-text">&lt;type&gt;(#&lt;id&gt;): &lt;short message in english&gt;
</code></pre>
<p>Example:</p>
<pre><code class="language-text">feat(#12): implement document search filters
</code></pre>
<p>When there is no related card, the requirement identifier may be used:</p>
<pre><code class="language-text">&lt;type&gt;(&lt;FR or NFR&gt;): &lt;short message in english&gt;
</code></pre>
<p>Example:</p>
<pre><code class="language-text">docs(FR1): document multidimensional search
</code></pre>
<blockquote>
<p> <strong>Priority:</strong> when a change is associated with both a card/task and a requirement (FR/NFR), always use the <code>#id</code> of the card in the commit, ensuring traceability with the board/project management tool used by the team.</p>
</blockquote>
<h3> Examples</h3>
<pre><code class="language-text">feat(#12): add document search filters
</code></pre>
<pre><code class="language-text">fix(#18): prevent unauthorized document access
</code></pre>
<pre><code class="language-text">test(#24): add document ingestion tests
</code></pre>
<pre><code class="language-text">docs(FR2): update document processing documentation
</code></pre>
<pre><code class="language-text">ci(#30): update CI/CD workflow
</code></pre>
<h3> Commit Types</h3>

| Type     | Description                                           |
| -------- | ----------------------------------------------------- |
| feat     | New feature                                           |
| fix      | Bug fixes or incorrect behavior corrections           |
| docs     | Documentation changes                                 |
| style    | Formatting or style changes without behavior changes  |
| refactor | Refactoring without functional changes                |
| test     | Adding or modifying tests                             |
| chore    | Auxiliary tasks, dependencies, and configurations     |
| ci       | CI/CD, automation, and infrastructure-related changes |

<h3> Best Practices</h3>
<ul>
<li>Use imperative verbs.</li>
<li>Keep the first line short and objective.</li>
<li>Describe what was changed, not just the modified file.</li>
<li>Avoid generic messages such as <code>update</code>, <code>changes</code>, or <code>fix</code>.</li>
<li>Keep each commit related to a logical and coherent change.</li>
</ul>

</details>

<h2>Pull Request Guidelines</h2>
<details>

<summary>Click here</summary>

<h3>Best Practices</h3>

<ul>
<li><strong>Assignee:</strong> assign the PR to the developer responsible for the implementation.</li>
<li><strong>Draft:</strong> if the implementation is not yet complete or the PR is not ready for review, open it as a Draft.</li>
<li><strong>Title:</strong> follow the team's defined naming convention.</li>
<li><strong>Description:</strong> write the description in English using the template below.</li>
<li><strong>Jira:</strong> include the link to the related Jira card in the PR description.</li>
<li><strong>Screenshots:</strong> add screenshots when there are visual changes to the interface.</li>
<li><strong>Validation:</strong> provide the validations and tests performed.</li>
</ul>

<h3>PR Title</h3>

<p>Suggested format, following the convention already used by the team:</p>

<pre><code class="language-text">&lt;type&gt;(#&lt;card-number&gt;): &lt;short-description&gt;</code></pre>

<p><strong>Examples:</strong></p>

<ul>
<li><code>feat(#26): control of duplicate files</code></li>
<li><code>fix(#18): validate document access</code></li>
<li><code>docs(#21): update installation guide</code></li>
</ul>

<h3>Description Template</h3>

<p>Use the template below as a reference and adapt the content according to the card and the changes implemented.</p>

<pre><code class="language-markdown">## Summary

Brief description of what this PR delivers.

## Jira

[SCRUM-XX](link-to-the-jira-card)

## Changes

- Change 1
- Change 2
- Change 3

### How it was implemented

- Implementation detail 1
- Implementation detail 2

## How to test

1. Step 1
2. Step 2
3. Run the relevant tests and validation commands.

## Screenshots

*(Add screenshots if applicable.)*

## Validation

- [ ] Build completed successfully
- [ ] Tests completed successfully
</code></pre>

</details>



<h2> Testing</h2>

<details>

<summary>Click here</summary>

<h3> Objective</h3>
<p>Ensure that developed features meet the defined requirements and that future changes do not introduce incorrect behavior into the system.</p>
<h3> Convention Used</h3>
<p>Tests should prioritize the expected behavior of the application, using a behavior-driven approach.</p>
<p>The structure should follow, whenever applicable:</p>
<pre><code class="language-text">Given → When → Then
</code></pre>
<h3> Backend</h3>
<p>For the Python/Django backend, unit tests should cover, when applicable:</p>
<p><strong>Required to test:</strong></p>
<ul>
<li>business rules (<strong>services</strong> layer);</li>
<li><strong>models</strong> methods and validations;</li>
<li><strong>API</strong> endpoints (views);</li>
<li>validations;</li>
<li>permissions and access control;</li>
<li>document processing;</li>
<li>error handling.</li>
</ul>
<p><strong>Not required:</strong></p>
<ul>
<li>configuration and infrastructure (e.g., environment variables, docker-compose);</li>
<li>simple database migrations.</li>
</ul>
<p>Example:</p>
<pre><code class="language-python">def test_should_return_documents_filtered_by_category():
    # Given
    category = "technical"

    # When
    result = search_documents(category)

    # Then
    assert result
</code></pre>

<h3> Frontend</h3>
<p>For the Vue/TypeScript frontend, tests should validate the behavior of features and components, covering, when applicable:</p>
<ul>
<li>user interaction;</li>
<li>filters and searches;</li>
<li>forms;</li>
<li>navigation;</li>
<li>component states;</li>
<li>error handling;</li>
<li>API integration.</li>
</ul>
<p>Example:</p>
<pre><code class="language-typescript">describe('DocumentSearch', () => {
  it('should display filtered documents', () => {
    // Given
    // When
    // Then
  })
})
</code></pre>
<h3> Best Practices</h3>
<ul>
<li>Use descriptive test names.</li>
<li>Prioritize behavior-based tests.</li>
<li>Avoid tests that are overly dependent on internal implementation.</li>
<li>Ensure that tests are reproducible.</li>
<li>Fix broken tests before integration.</li>
<li>Create tests for new features when there is behavior that can be validated automatically.</li>
</ul>

</details>

<h2> Code Review</h2>

<details>

<summary>Click here</summary>

<h3>Objective</h3>
<p>Ensure code quality, security, and consistency through collaborative review before integrating changes.</p>
<h3> General Rules</h3>
<ul>
<li>All developed code must go through a Pull Request before being merged.</li>
<li>Pull Requests must have a clear description of the change.</li>
<li>The change must be related to the corresponding User Story, task, or requirement.</li>
<li>The code must be reviewed by at least one team member.</li>
<li>Feedback must be objective, constructive, and related to the code.</li>
<li>The merge must only occur after the required CI/CD checks and Code Review approval.</li>
<li>Changes that do not meet the acceptance criteria must be returned for adjustments.</li>
</ul>
<h3>Checklist</h3>
<ul>
<li>[ ] Acceptance criteria met?</li>
<li>[ ] Code working as expected?</li>
<li>[ ] Tests implemented when applicable?</li>
<li>[ ] Tests executed successfully?</li>
<li>[ ] CI/CD executed without failures?</li>
<li>[ ] Business rules respected?</li>
<li>[ ] Clear and consistent naming?</li>
<li>[ ] Code free of unnecessary duplication?</li>
<li>[ ] Appropriate error handling?</li>
<li>[ ] Security considerations addressed?</li>
<li>[ ] Documentation updated when necessary?</li>
<li>[ ] Commit following the defined standard?</li>
<li>[ ] Change ready for integration?</li>
</ul>
<h3> Best Practices</h3>
<ul>
<li>Avoid direct merges into <code>main</code>.</li>
<li>Keep Pull Requests focused on a single logical change.</li>
<li>Avoid excessively large Pull Requests.</li>
<li>Explain relevant technical decisions.</li>
<li>Prioritize improvements related to quality, security, maintainability, and readability.</li>
<li>Use Code Review as a knowledge-sharing tool among team members.</li>
</ul>

</details>

<h2> CI/CD</h2>

<details>

<summary>Click here</summary>

<h3>Objective</h3>
<p>Automate project checks and ensure that changes submitted to the repository meet technical criteria before being integrated.</p>
<h3> Verification Process</h3>
<p>The CI/CD pipeline should run during the development workflow to perform the automated checks configured by the project.</p>
<p>The pipeline runs <strong>only when Pull Requests are opened or updated</strong> targeting the <code>develop</code>, <code>main</code>, and <code>release/*</code> branches. Direct pushes to work branches (<code>feature/*</code>, <code>fix/*</code>, <code>hotfix/*</code>) do not trigger the pipeline.</p>
<p>In general:</p>
<pre><code class="language-text">Pull Request (develop, main, or release/*)
        ↓
CI/CD
        ↓
Build
        ↓
Tests
        ↓
Checks
        ↓
Result
   ↙         ↘
Success      Failure
   ↓           ↓
Integration   Fix
</code></pre>
<h3> Verification Objectives</h3>
<p>The pipeline should help to:</p>
<ul>
<li>identify build failures;</li>
<li>run automated tests;</li>
<li>verify the integrity of changes;</li>
<li>reduce the possibility of integrating problematic code;</li>
<li>maintain code quality throughout development.</li>
</ul>
<h3> Rule</h3>
<p>Changes that fail mandatory pipeline checks must be fixed before integration.</p>

</details>


## Definition of Ready (DoR)
 
Consulte a definição completa em [DoR e DoD](https://github.com/Pragma-Co/indice/tree/main/documentation/DoR%20%26%20DoD).
 
## Definition of Done (DoD)
 
Consulte a definição completa em [DoR e DoD](https://github.com/Pragma-Co/indice/tree/main/documentation/DoR%20%26%20DoD).