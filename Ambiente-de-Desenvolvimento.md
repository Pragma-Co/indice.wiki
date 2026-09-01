<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ambiente de desenvolvimento</h1>
<p>Esse documento descreve como iniciar o ambiente de desenvolvimento do Índice em sua máquina. O backend roda inteiramente em Docker (sem precisar instalar Python ou banco de dados localmente); o frontend roda direto com Node.js.</p>
<h2>Requisitos</h2>
<h3>Backend</h3>
<ul>
<li>Docker Engine 24.0+ com Compose plugin v2.20+ (Linux), ou Docker Desktop 4.30+ (Windows/macOS)</li>
<li>Git</li>
<li>Hardware mínimo: 2 CPU cores (4 recomendado), 4 GB RAM (8 GB recomendado no Windows, já que o WSL2 compartilha memória com o host), ~5 GB de espaço livre</li>
</ul>
<blockquote>
<p>Windows: recomendado usar o backend WSL2 com o Docker Desktop.</p>
</blockquote>
<h3>Frontend</h3>
<ul>
<li>Node.js 20.19+ (qualquer LTS 20+, Node 22 LTS recomendado)</li>
<li>npm 10+ (já vem com o Node.js)</li>
<li>Git</li>
<li>Backend rodando (ver seção acima)</li>
<li>Hardware mínimo: qualquer máquina dual-core, 2 GB RAM, ~300 MB de espaço livre</li>
</ul>
<p>Verifique suas versões:</p>
<pre><code>docker --version
docker compose version
node --version
npm --version
</code></pre>
<h2>Stack</h2>

Tecnologia | Versão | Papel
-- | -- | --
Python | 3.12 | Linguagem (dentro do container)
Django | 5.2 LTS | Framework web / API
PostgreSQL | 17 | Banco relacional
MongoDB | 8.2 | Banco não relacional (documentos)
Docker Compose | v2 | Orquestração dos serviços
Vue | 3.5 | Framework de UI
Vite | 7.3 | Dev server, build e proxy da API

O frontend fala com o backend através do proxy do Vite (`/api/...`), então o navegador nunca faz uma requisição cross-origin diretamente — o backend não expõe CORS para outras origens.
 
## Backend
 
Clone o repositório:
 
```
git clone https://github.com/Pragma-Co/backend-api-6.git
cd backend-api-6
```
 
Gere o `.env` (cria segredos aleatórios e um `CREDENTIALS.txt` com eles):
 
Linux/macOS:
```
docker run --rm --user "$(id -u):$(id -g)" -v "$(pwd):/app" -w /app python:3.12-slim python scripts/setup_env.py
```
 
Windows (PowerShell):
```
docker run --rm -v "${PWD}:/app" -w /app python:3.12-slim python scripts/setup_env.py
```
 
> **LGPD:** `.env` e `CREDENTIALS.txt` guardam credenciais reais e não vão pro Git. Salve as senhas em um gerenciador de senhas e apague o `CREDENTIALS.txt` em seguida. Nunca cole o conteúdo desses arquivos em chats ou issues.
 
Suba os serviços (api + postgres + mongodb):
 
```
docker compose up --build
```
 
Verifique se está tudo certo em `http://localhost:8000/health/` — a resposta deve mostrar PostgreSQL e MongoDB conectados.
 
Um superusuário é criado automaticamente no primeiro start, usando `DJANGO_SUPERUSER_USERNAME`/`DJANGO_SUPERUSER_PASSWORD` do `.env`. Acesse `http://localhost:8000/admin/` para entrar no admin do Django.
 
## Frontend
 
Em outro terminal, clone o repositório:
 
```
git clone https://github.com/Pragma-Co/frontend-api-6.git
cd frontend-api-6
```
 
Crie o `.env`:
 
Linux/macOS:
```
cp .env.example .env
```
 
Windows (PowerShell):
```
Copy-Item .env.example .env
```
 
Garanta que `VITE_API_PORT` está igual à porta do backend (padrão `8000`).
 
Instale e rode:
 
```
npm install
npm run dev
```
 
## Acessando o Índice
 
Com backend e frontend rodando, acesse `http://localhost:5173/`. Para confirmar a conexão com o backend, `http://localhost:5173/api/health/` (endpoint do backend, via proxy do Vite).
 
## Comandos úteis
 
**Backend — ciclo de vida (Docker Compose)**
```
docker compose up -d              # sobe tudo em background
docker compose down               # para tudo (mantém os dados)
docker compose down -v            # para e APAGA os dados dos bancos (cuidado!)
docker compose restart api        # reinicia só o Django
docker compose ps                 # lista os serviços rodando
docker compose logs -f api        # acompanha os logs do Django (também: postgres, mongodb)
```
 
**Backend — Django**
```
docker compose exec api python manage.py migrate
docker compose exec api python manage.py makemigrations
docker compose exec api python manage.py createsuperuser
docker compose exec api python manage.py shell
docker compose exec api python manage.py test
```
 
**Backend — acesso direto aos bancos**
```
docker compose exec postgres psql -U api6_admin -d api6
docker compose exec mongodb mongosh -u api6_admin -p --authenticationDatabase admin api6
```
 
**Frontend**
```
npm run dev                  # servidor de desenvolvimento
npm run build                # build de produção em dist/
npm run preview              # serve o build localmente
```
 
## Solução de problemas
 
| Problema | Solução |
| - | - |
| Porta já em uso | Defina `API_PORT`, `POSTGRES_PORT` ou `MONGO_PORT` no `.env` do backend, ou rode `npm run dev -- --port 5174` no frontend |
| Falha de autenticação após editar `.env` | O volume do banco foi criado com a senha antiga: `docker compose down -v && docker compose up -d` (apaga os dados) |
| Erro de CORS no navegador | Adicione a origem em `DJANGO_CORS_ALLOWED_ORIGINS` no `.env` do backend e rode `docker compose restart api` |
| Frontend não conecta no backend | Backend não está rodando, ou `VITE_API_PORT` não bate com a porta publicada pelo backend |
| Erros estranhos de fim de linha no Windows | Reclone o projeto ou rode `git rm --cached -r . && git reset --hard` |
| Lento no Windows | Mantenha o projeto dentro do sistema de arquivos do WSL2 (`\\wsl$\Ubuntu\home\...`), não em `C:\` |


<p>Não há Dev Container nem comando de seed de banco no projeto — os dados são versionados e aplicados via migrations do Django.</p></body></html><!--EndFragment-->
</body>
</html>