<h1 align="center">Mapa de Atividades</h1>

<p align="center">
  Sistema de <b>checklists, auditorias e contagem de estoque</b> para as lojas e os centros de distribuição
  de uma rede de varejo. Tem um <b>app Android que funciona offline</b> para quem está em campo e um
  <b>painel web</b> com dashboards para a gestão.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React_Native-Expo_58-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Docker-nginx-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

> **Repositório de vitrine.** O sistema é de uso interno de uma empresa, então o código-fonte não é
> público. Esta página apresenta o projeto, a arquitetura e as telas, sempre com dados fictícios.

---

## Telas

<p align="center">
  <img src="docs/prints/painel-dashboard.png" width="90%" alt="Dashboard geral do painel web" />
  <br /><em>Dashboard com indicadores de conformidade, conclusão e pontualidade</em>
</p>

<p align="center">
  <img src="docs/prints/painel-construtor.png" width="49%" alt="Construtor de checklists" />
  <img src="docs/prints/painel-andamento.png" width="49%" alt="Acompanhamento das atividades" />
</p>

<p align="center">
  <img src="docs/prints/app-inicio.png" width="24%" alt="App: início" />
  <img src="docs/prints/app-checklist.png" width="24%" alt="App: preenchendo um checklist" />
  <img src="docs/prints/app-foto-assinatura.png" width="24%" alt="App: foto e assinatura" />
  <img src="docs/prints/app-contagem.png" width="24%" alt="App: contagem de estoque" />
</p>

## O problema

As inspeções do setor de Prevenção eram feitas em papel e planilhas espalhadas. Não havia como saber,
em tempo real, quais lojas cumpriam a rotina, onde estavam as não conformidades nem quanto tempo cada
inspeção levava. O Mapa de Atividades digitaliza todo o ciclo: **criar o checklist → programar → aplicar
em campo (mesmo sem internet) → pontuar → analisar no dashboard → gerar o PDF**.

## Funcionalidades

**Painel web (gestão)**
- Construtor de checklists e formulários com seções, pesos, perguntas críticas, perguntas condicionais, escalas, fotos e assinatura.
- Versões publicadas imutáveis, rascunhos, duplicação e pastas por unidade.
- Agenda de atividades recorrentes, geradas automaticamente a cada dia.
- Acompanhamento das atividades: programadas, em andamento, atrasadas e concluídas.
- **Dashboards personalizáveis**, no estilo Power BI: cada pessoa monta o seu e pode enviar o desenho para colegas.
- Indicadores de conformidade, taxa de conclusão, pontualidade, não conformidades (críticas ou não), tempo médio e mediano, ranking de unidades e mapa de calor.
- Metas por indicador, unidade e modelo, com comparação com o período anterior.
- Controle de auditoria e contagem de estoque com base de produtos e leitura de código de barras.
- Relatório em **PDF** de cada registro (com fotos) e exportação para **Excel**.
- Cadastro de usuários e unidades, importação de usuários em lote e publicação de novas versões do app.

**App Android (campo)**
- Login por matrícula, com código provisório no primeiro acesso.
- Preenchimento com salvamento automático, barra de progresso, pendências, fotos pela câmera e assinatura.
- **Offline primeiro:** tudo fica no aparelho (SQLite) e é sincronizado quando a conexão volta, por até 7 dias sem rede.
- Leitor de código de barras para a contagem de estoque.
- **Atualização automática** do APK, com aviso de novidades e versões obrigatórias.
- Também roda no navegador, a partir do mesmo código, para testes e para uso no computador.

## Arquitetura

```mermaid
flowchart TB
    subgraph Clientes
        APP["App Android<br/>React Native + Expo<br/>SQLite offline"]
        WEB["Painel web<br/>Next.js"]
    end
    subgraph Supabase
        AUTH["Auth<br/>login por matrícula"]
        DB[("PostgreSQL<br/>Row Level Security<br/>regras e indicadores em SQL")]
        ST["Storage<br/>fotos das evidências"]
        EF["Edge Functions<br/>login, importação, publicação"]
        CRON["pg_cron<br/>agenda diária"]
    end
    APP -- "sincronização idempotente" --> DB
    APP --> ST
    APP --> EF
    WEB --> DB
    WEB --> EF
    EF --> AUTH
    CRON --> DB
```

**O banco é a fonte das regras.** A pontuação, as permissões, o protocolo e todos os indicadores são
calculados em funções SQL. O app, o painel, as exportações e o PDF só exibem os resultados, então os
números são **sempre os mesmos** em qualquer lugar.

## Decisões técnicas

- **Sincronização offline idempotente.** O aparelho gera os UUIDs. O envio segue sempre a ordem execução → respostas → evidências → conclusão e pode ser repetido sem duplicar nada. Fotos podem chegar depois da conclusão.
- **Segurança em camadas.** Há Row Level Security em todas as tabelas. Nenhuma função pode ser chamada sem login, e o `search_path` é fixo. Os dados de acesso ficam numa tabela que só as Edge Functions enxergam.
- **Login por matrícula sobre o Supabase Auth.** A senha gravada é um HMAC com chave guardada no Vault, o que impede contornar o bloqueio por tentativas usando a chave pública. O código provisório é guardado só como hash e vale uma única vez.
- **Histórico imutável.** As versões publicadas não mudam, nada é apagado silenciosamente e toda alteração depois da conclusão fica registrada em auditoria.
- **Indicadores documentados.** Há um dicionário com a definição oficial, a fórmula e a função de origem de cada número do dashboard.
- **Banco testado.** São 43 migrações versionadas, com testes em pgTAP.
- **Implantação na própria empresa.** O painel e a versão web do app sobem com Docker Compose e nginx.

## Stack

| Parte | Tecnologias |
|---|---|
| Painel web | Next.js 16, React 19, TypeScript, Tailwind CSS, Recharts, pdf-lib, ExcelJS |
| App | Expo SDK 58, React Native, Expo Router, expo-sqlite, expo-camera, TypeScript |
| Backend | Supabase: PostgreSQL 15+, Row Level Security, Auth, Storage, Edge Functions (Deno), pg_cron, Vault |
| Testes | pgTAP (banco) |
| Infra | Docker Compose, nginx |

## Meu papel

Fui o desenvolvedor do sistema de ponta a ponta. Fiz o levantamento de requisitos com a área de
Prevenção, a modelagem do banco e das regras de pontuação, o painel, o app, a segurança, a
implantação e as atualizações posteriores à entrega.

## Autor

**Italo Ferreira**
