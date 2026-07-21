\# Portfólio — Paulo Antonio Siqueira Júnior



Site de portfólio profissional em página única (HTML/CSS/JS puro, sem dependências de build), pronto para publicar no \*\*GitHub Pages\*\*.



\## Como publicar no GitHub Pages (passo a passo)



1\. Crie um repositório novo no GitHub, por exemplo `portfolio` (pode ser público).

2\. No seu computador, dentro da pasta `portfolio` (que contém o `index.html`), rode:

&#x20;  ```bash

&#x20;  git init

&#x20;  git add .

&#x20;  git commit -m "Portfólio inicial"

&#x20;  git branch -M main

&#x20;  git remote add origin https://github.com/SEU-USUARIO/portfolio.git

&#x20;  git push -u origin main

&#x20;  ```

3\. No GitHub, entre no repositório → \*\*Settings\*\* → \*\*Pages\*\*.

4\. Em "Build and deployment", selecione \*\*Deploy from a branch\*\*, branch `main`, pasta `/ (root)` → \*\*Save\*\*.

5\. Em 1–2 minutos o site estará no ar em:

&#x20;  ```

&#x20;  https://SEU-USUARIO.github.io/portfolio/

&#x20;  ```

6\. Use esse link no e-mail para a empresa (junto com o currículo em anexo).



\## Estrutura



\- `index.html` — página única com todo o conteúdo, estilo e scripts embutidos. Basta editar direto esse arquivo para atualizar informações, projetos ou contato.



\## Observação sobre os projetos listados



Os projetos foram descritos em nível de visão geral (funcionalidades e stack), sem expor código-fonte de sistemas de clientes/hospitais, por confidencialidade. Se quiser publicar o código de algum projeto pessoal (ex.: o rastreador GPS ou algum protótipo), crie um repositório separado para ele e adicione o link no card correspondente dentro do `index.html` (procure pela div `.card` do projeto e adicione um `<a>` com o link do repositório).

