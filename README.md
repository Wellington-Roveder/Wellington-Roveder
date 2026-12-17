<div align="center">

<img src="https://raw.githubusercontent.com/Wellington-Roveder/Wellington-Roveder/main/banner.svg" alt="Wellington Roveder, engenharia de IA com Python. Trajetória: automação, backend e engenharia de IA" width="100%" />

<h1>Wellington Roveder | Desenvolvedor Python | Engenharia de IA | LLMs, Agentes e RAG | FastAPI</h1>

<p>Estudante de Ciência da Computação (5º semestre, conclusão prevista para janeiro de 2029) e certificado AI Engineer for Developers Associate pela DataCamp.</p>

<p>Desenvolvo em Python agentes com LLM e tool calling, RAG com embeddings e busca semântica, APIs com FastAPI e avaliação de agentes com testes e métricas.</p>

<p>Comecei automatizando o fechamento de caixa de um restaurante, hoje em uso diário, avancei para o back-end com FastAPI e agora construo agentes de IA com avaliação e aprovação humana.</p>

<p>Minha base de soft skills vem da operação: atendente desde 2018, treinador em 2021 e gerente de plantão desde 2021, liderando equipes em operação de alto movimento.</p>

<p>Busco estágio ou vaga júnior em engenharia de IA ou desenvolvimento Python, a partir de fevereiro de 2027.</p>

<p>
  <a href="mailto:rovederwellington@gmail.com"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Gmail-140E0C?style=for-the-badge&logo=gmail&logoColor=E09870" />
  <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Gmail-F8FAFC?style=for-the-badge&logo=gmail&logoColor=A5745C" />
  <img src="https://img.shields.io/badge/Gmail-140E0C?style=for-the-badge&logo=gmail&logoColor=E09870" alt="Gmail" />
</picture></a>
  <a href="https://www.linkedin.com/in/wellington-roveder/" target="_blank"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/LinkedIn-140E0C?style=for-the-badge&logo=linkedin&logoColor=E09870" />
  <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/LinkedIn-F8FAFC?style=for-the-badge&logo=linkedin&logoColor=A5745C" />
  <img src="https://img.shields.io/badge/LinkedIn-140E0C?style=for-the-badge&logo=linkedin&logoColor=E09870" alt="LinkedIn" />
</picture></a>
  <a href="https://wellington-roveder.github.io/portifolio-Wellington-Roveder/" target="_blank"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Portf%C3%B3lio-140E0C?style=for-the-badge&logo=githubpages&logoColor=E09870" />
  <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Portf%C3%B3lio-F8FAFC?style=for-the-badge&logo=githubpages&logoColor=A5745C" />
  <img src="https://img.shields.io/badge/Portf%C3%B3lio-140E0C?style=for-the-badge&logo=githubpages&logoColor=E09870" alt="Portfólio" />
</picture></a>
  <a href="https://www.wellingtonroveder.dev" target="_blank"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Portf%C3%B3lio_interativo-140E0C?style=for-the-badge&logo=nextdotjs&logoColor=E09870" />
  <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Portf%C3%B3lio_interativo-F8FAFC?style=for-the-badge&logo=nextdotjs&logoColor=A5745C" />
  <img src="https://img.shields.io/badge/Portf%C3%B3lio_interativo-140E0C?style=for-the-badge&logo=nextdotjs&logoColor=E09870" alt="Portfólio interativo" />
</picture></a>
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/WellingtonDaniloRoveder-4131/B02AE92A072FD515?sharingId=A5585B6CBA90CF9" target="_blank"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/GitHub_Foundations-140E0C?style=for-the-badge&logo=github&logoColor=E09870" />
  <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/GitHub_Foundations-F8FAFC?style=for-the-badge&logo=github&logoColor=A5745C" />
  <img src="https://img.shields.io/badge/GitHub_Foundations-140E0C?style=for-the-badge&logo=github&logoColor=E09870" alt="Certificação GitHub Foundations" />
</picture></a>
</p>

<sub>São José dos Campos, SP · Disponível para estágio de 30 horas semanais: remoto, híbrido ou presencial em SJC</sub>

</div>

<h2 align="center">Projetos em destaque</h2>

### Vetou — API de confiança entre agentes pessoais e negócios (em desenvolvimento)

Integra agentes pessoais a negócios transformando conversa em intenção estruturada, com aprovação humana antes de executar e trilha auditável de cada decisão. Fundação em construção, código fechado para demonstração, com entrega assumida antes das candidaturas em fevereiro de 2027.

### [ReservaBot — Agente de reservas para restaurante](https://github.com/Wellington-Roveder/ReservaBot)

Agente que cria, consulta e cancela reservas por linguagem natural. Um roteador semântico local (embeddings) filtra mensagens fora do escopo antes de chamar o LLM, que opera as reservas via tool calling. Registra tokens, custo estimado e tempo das ferramentas. SQLite, Streamlit, Pytest e CI. [Ver demo](https://reservas-wellingtonroveder.streamlit.app/)

### [Assistente de perguntas em PDFs com RAG](https://github.com/Wellington-Roveder/assistente-rag-pdfs)

Pipeline em Python que lê PDFs, divide em trechos com sobreposição, indexa no ChromaDB e retorna os 3 trechos mais parecidos, com arquivo, página e distância. Respostas com modelo local via Ollama apenas com base nos trechos, citando arquivo e página e recusando quando a resposta não está no documento. Testes com Pytest.

### [Agente de Simulação Tributária — RTC](https://github.com/Wellington-Roveder/agente-simulacao-rtc)

Agente conversacional com FastAPI, Next.js, Redis e Docker em que o LLM orquestra ferramentas via tool calling, sem calcular tributos por conta própria. Busca vetorial com embeddings, confirmação humana antes de simular, mascaramento de dados pessoais e suíte de evals com 58 casos em 8 categorias.

### FechaBot — Automação e SaaS para restaurante

Automação em Python e Pandas que reduziu o fechamento de caixa de cerca de 20 minutos para 30 segundos, em uso diário pelo cliente. Evolução para SaaS multi-tenant com FastAPI, PostgreSQL, Redis e Celery, assistente com Claude API e 66 testes automatizados em CI. Código do SaaS privado, documentação pública no [fechabot-case-study](https://github.com/Wellington-Roveder/fechabot-case-study). [FechaBot-MVP](https://github.com/Wellington-Roveder/FechaBot-MVP)

<h2 align="center">Avaliações do ReservaBot</h2>

<table align="center">
  <tr><th align="left">O que foi medido</th><th align="left">Resultado</th></tr>
  <tr>
    <td><a href="https://github.com/Wellington-Roveder/ReservaBot/blob/main/docs/adr/0003-avaliacao-ponta-a-ponta-agente.md">Agente ponta a ponta</a><br /><sub>16 cenários, com chamadas reais ao LLM</sub></td>
    <td>Ferramenta correta em 15/16, argumentos em 11/12, reservas concluídas em 5/6</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Wellington-Roveder/ReservaBot/blob/main/docs/adr/0001-avaliacao-do-roteador-semantico.md">Roteador semântico</a><br /><sub>80 mensagens rotuladas</sub></td>
    <td>86% de acerto na decisão de escopo e 67,5% na de intenção</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Wellington-Roveder/ReservaBot/blob/main/docs/adr/0005-avaliacao-classificadores-nlu.md">Classificadores de intenção</a><br /><sub>teste de 44 mensagens</sub></td>
    <td>F1-macro: regressão logística 0,87, roteador atual 0,81, BERTimbau com fine-tuning 0,80.<br />Mantive o roteador atual na aplicação</td>
  </tr>
</table>
<p align="center"><sub>Conjuntos pequenos: os números orientam decisões do projeto e não generalizam.</sub></p>

<h2 align="center">Habilidades</h2>

**IA:** LLMs, tool calling, agentes, RAG, embeddings, busca semântica, evals, Ollama, Claude API

**Back-end:** Python, FastAPI, APIs REST, Celery

**Dados:** PostgreSQL, SQLite, Redis, ChromaDB, Pandas

**Testes e ferramentas:** Pytest, Docker, Git, CI, Streamlit

<h2 align="center">Formação e certificações</h2>

- Ciência da Computação — Centro Universitário Anhanguera Pitágoras Ampli, 5º semestre, conclusão prevista para janeiro de 2029
- AI Engineer for Developers Associate — DataCamp (2026)
- [Python Developer Certification — freeCodeCamp (2026)](https://freecodecamp.org/certification/wellingtonroveder/python-v9)
- [GitHub Foundations](https://learn.microsoft.com/api/credentials/share/en-us/WellingtonDaniloRoveder-4131/B02AE92A072FD515?sharingId=A5585B6CBA90CF9)

<h2 align="center">Outros projetos</h2>

### [Audioguia Cultural SJC](https://github.com/Wellington-Roveder/audioguia-cultural-sjc)

Plataforma web para exposições culturais, com QR Code por obra, texto, áudio, audiodescrição e Libras. MVP publicado, com 126 testes automatizados.

<h2 align="center">Métricas</h2>

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Wellington-Roveder&show_icons=true&count_private=true&hide_border=false&locale=pt-br&bg_color=140E0C&title_color=E09870&text_color=F0E4DC&icon_color=E09870&border_color=2C211C" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Wellington-Roveder&show_icons=true&count_private=true&hide_border=false&locale=pt-br&bg_color=F8FAFC&title_color=A5745C&text_color=334155&icon_color=A5745C&border_color=E2E8F0" />
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=Wellington-Roveder&show_icons=true&count_private=true&hide_border=false&locale=pt-br&bg_color=140E0C&title_color=E09870&text_color=F0E4DC&icon_color=E09870&border_color=2C211C" alt="Estatísticas do GitHub" />
</picture>
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Wellington-Roveder&layout=compact&langs_count=6&hide=css%2Chtml&locale=pt-br&bg_color=140E0C&title_color=E09870&text_color=F0E4DC&border_color=2C211C" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Wellington-Roveder&layout=compact&langs_count=6&hide=css%2Chtml&locale=pt-br&bg_color=F8FAFC&title_color=A5745C&text_color=334155&border_color=E2E8F0" />
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Wellington-Roveder&layout=compact&langs_count=6&hide=css%2Chtml&locale=pt-br&bg_color=140E0C&title_color=E09870&text_color=F0E4DC&border_color=2C211C" alt="Linguagens mais usadas" />
</picture>
</p>
<p align="center">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Wellington-Roveder&locale=pt_BR&background=140E0C&ring=E09870&fire=E09870&currStreakNum=FBF6F2&sideNums=FBF6F2&currStreakLabel=E09870&sideLabels=F0E4DC&dates=B5A093&border=2C211C" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=Wellington-Roveder&locale=pt_BR&background=F8FAFC&ring=A5745C&fire=A5745C&currStreakNum=0F172A&sideNums=0F172A&currStreakLabel=A5745C&sideLabels=334155&dates=64748B&border=E2E8F0" />
  <img width="98%" src="https://streak-stats.demolab.com/?user=Wellington-Roveder&locale=pt_BR&background=140E0C&ring=E09870&fire=E09870&currStreakNum=FBF6F2&sideNums=FBF6F2&currStreakLabel=E09870&sideLabels=F0E4DC&dates=B5A093&border=2C211C" alt="Sequência de contribuições" />
</picture>
</p>

<h2 align="center">Contribuições</h2>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Wellington-Roveder/Wellington-Roveder/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Wellington-Roveder/Wellington-Roveder/output/github-contribution-grid-snake.svg" />
    <img alt="Gráfico de contribuições animado" src="https://raw.githubusercontent.com/Wellington-Roveder/Wellington-Roveder/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

<details>
  <summary><b>Estudos e projetos pausados</b></summary>
  <br />

  - [SentinelLog](https://github.com/Wellington-Roveder/SentinelLog-game-price-monitor): pipeline ETL que monitora preços de jogos via API e dispara alertas pelo n8n, com dashboard em Streamlit. Pausado, aguardando um novo deploy.
  - [Django Produtos API](https://github.com/Wellington-Roveder/django-produtos-api): API REST com Django REST Framework e testes unitários nos endpoints. Projeto de estudo.
  - [Rick & Morty Pipeline](https://github.com/Wellington-Roveder/rick-morty-pipeline): pipeline em Python que extrai dados da API pública do Rick & Morty e gera um relatório em Excel. Projeto de estudo.
</details>
