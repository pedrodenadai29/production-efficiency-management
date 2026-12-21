# Gestão de Eficiência

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![Python](https://img.shields.io/badge/Python-096B66?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-365B89?style=flat-square)

**Demonstração:** Simulação local com dados sintéticos; servidor local opcional.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/production-efficiency-management/actions)

## Visão geral

Sistema web de apoio à gestão de eficiência e capacidade produtiva, com visões gerencial e operacional, cadastros industriais, importações, apontamentos e movimentações de colaboradores entre setores.

## Exemplo ilustrativo

Uma meta em unidades precisa ser traduzida em carga de trabalho antes de decidir sobre reforço de pessoal. Use o tempo de roteiro na mesma unidade da capacidade disponível.

| Situação | Como interpretar |
| --- | --- |
| 120 peças a 6 minutos de mão de obra por peça | A carga teórica é de 720 minutos, ou 12 horas de trabalho. |
| Duas pessoas com 7 horas disponíveis cada | A carga equivale a 85,7% das 14 horas disponíveis. Confira separadamente as restrições de máquina. |

## Demonstração visual

![Prévia de Gestão de Eficiência](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/eficiencia.jpg)

## Como investigar uma meta em risco?

1. Selecione fábrica, setor, produto e período. Compare a meta com a produção realizada e confira os tempos de roteiro utilizados na análise.
2. Examine capacidade e mão de obra no mesmo período. Se houver necessidade de reforço, consulte ofertas ou registre uma solicitação de transferência.
3. Acompanhe o aceite e a liberação no histórico antes de contar com o reforço. Compare o resultado operacional com a visão gerencial usando os mesmos filtros.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Produção"] --> C["Análise"]
    B["Roteiros"] --> C
    D["Capacidade"] --> C
    E["Meta"] --> C
    F["Equipe"] --> C
```

**Para explorar o código** · [index.html](index.html)

## Funcionalidades

- Acompanhamento de metas, produção, eficiência, capacidade e efetivo por fábrica, setor, produto e período.
- Consulta operacional por setor e turno.
- Cadastros de fábricas, setores, cargos, colaboradores, produtos/roteiros e usuários.
- Importação de produção diária, fábricas, setores, cargos, colaboradores e tempos de roteiro por CSV UTF-8/XLSX.
- Solicitações, ofertas, aceite/liberação e histórico de empréstimos entre setores, com restrições por perfil.
- Relatórios gerenciais em Excel/PDF e assistente local de consulta.
- Perfis Gerencial, Engenharia de Processos e Fábrica/setor; no modo compartilhado, o escopo é validado no servidor.

## Tecnologias e arquitetura

HTML5, CSS3 e JavaScript modular; Python 3.10+ com servidor HTTP e SQLite; CSV UTF-8/XLSX. A aplicação separa a simulação local da persistência compartilhada no servidor. Cookies de sessão HttpOnly e autorização no servidor são utilizados no modo compartilhado.

## Requisitos e execução

**Simulação local:** extraia o repositório e abra `index.html` no Chrome/Edge. A simulação utiliza dados sintéticos no armazenamento local do navegador.

**Servidor compartilhado no Windows:** configure as variáveis de ambiente `EFICIENCIA_GERENCIAL_SENHA` e `EFICIENCIA_PROCESSOS_SENHA` e execute `INICIAR_EFICIENCIA.bat`. Endereço padrão: `http://127.0.0.1:8003`.

Alternativamente, execute `python servidor.py --host 127.0.0.1 --port 8003`. O banco SQLite é criado em `dados/eficiencia.sqlite3`; a base de simulação não é copiada para o servidor.

## Configuração

A senha complementar da simulação pode ser definida em `config.js`, a partir de `config.example.js`. Essa proteção é exclusivamente local e não substitui autenticação/autorização do servidor. Não há senhas padrão embutidas no código versionado.

## Dados, segurança e privacidade

Bancos, backups, logs, importações operacionais e configurações locais ficam fora do Git. A importação de produção diária pode sincronizar a base completa e remover registros ausentes do arquivo; consulte `docs/IMPORTACOES.md` antes de utilizá-la. A integração TEEP/HCM está em modo mock nesta baseline. Não exponha o servidor à rede sem revisar TLS, autenticação, autorização, firewall e backup.

## Testes e documentação

Consulte `PROJECT_CONTEXT.md`, `CHANGELOG.md`, `docs/REQUISITOS_ATUAIS.json`, `docs/IMPORTACOES.md` e as evidências de `docs/`. As validações registradas correspondem à baseline indicada; uma publicação no GitHub não equivale a homologação de produção.

## Estrutura principal

- `index.html`: shell da aplicação.
- `script.js` e módulos JS: autenticação, empréstimos, operação manual, engenharia e interface.
- `compartilhamento.js` e `servidor.py`: comunicação e persistência compartilhada.
- `sistema.css`, `assets/`: interface e recursos visuais.
- `modelos/`: modelos de importação.
- `docs/`: requisitos, importações e evidências.
