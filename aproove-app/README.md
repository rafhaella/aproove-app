# AprooveApp

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.2.19.

# Plataforma de Gestão de Code Reviews e PRs

Este projeto pessoal é um painel administrativo focado em gerenciar processos de code review e Pull Requests (PRs). 
O objetivo da aplicação é oferecer um ambiente onde diferentes organizações gerenciam suas métricas, equipes e repositórios de forma centralizada.

A ideia final é que o sistema opere com espaços de trabalho isolados.
Cada organização terá acesso exclusivo aos seus próprios dados. 
O fluxo de informações é estruturado com base em diferentes níveis de permissão. 
Isso garante que os usuários visualizem apenas as áreas e ações correspondentes às suas funções.

## Perfis de Acesso

Os acessos são divididos em três papéis principais:

* **Admin:** responsável pela gestão total do espaço. Inclui a administração de usuários, papéis, permissões e a configuração de repositórios conectados.
* **Tech Lead:** atua na aprovação de PRs e acompanha as métricas de produtividade e revisão do time.
* **Dev:** foca no acompanhamento de seus próprios Pull Requests e nas interações durante as revisões.

## Áreas da Plataforma

A aplicação consolida o acompanhamento do fluxo de desenvolvimento em seções específicas:

* **Dashboard:** exibe indicadores de desempenho da equipe. Apresenta o número de PRs abertos, tempo médio até a primeira revisão e tempo total até o merge.
* **Pull Requests:** fornece uma interface para listagem com filtros por status e autor, visualização das alterações de código e leitura das discussões.
* **Times e Repositórios:** permite a organização dos desenvolvedores em equipes e a vinculação aos projetos em plataformas externas.
