# ChargeGrid Intelligence - Sprint 2

Simulação do sistema de carregamento inteligente de veículos elétricos da GoodWe.

Disciplina: Pensamento Computacional e Automação com Python
Curso: Ciência da Computação - FIAP

\---

## Integrantes

David Gabriel Silva de Souza - RM: 574147
Enzo Christino de Freitas - RM: 572037
Filipe Gunther - RM: 571131
Guilherme Guimarães - RM: 572957
João Lucas - RM: 571355
Lucas Pinheiro Barbosa - RM: 573497

\---

## Sobre o projeto

Na Sprint 1 a gente fez a pesquisa sobre o ChargeGrid e identificou os principais problemas. Nessa Sprint 2 criamos uma simulação funcional mostrando como o sistema funcionaria na prática.

O dashboard simula:

* 6 carregadores com status em tempo real
* Distribuição automática de carga entre os veículos
* Tarifação dinâmica por horário (pico, normal e solar)
* Recomendações da IA com base na demanda atual
* Registro de consumo e cobrança por kWh

\---

## Como rodar

Só baixar o arquivo index.html e abrir no navegador. Não precisa instalar nada.

\---

## Como o sistema funciona

1. Usuário conecta o veículo
2. Sistema verifica a capacidade disponível da rede
3. Se tiver capacidade suficiente, carrega na potência máxima
4. Se não tiver, divide a carga igualmente entre os veículos ativos
5. A IA reajusta a distribuição a cada 60 segundos
6. No fim da sessão, registra o consumo e gera a cobrança automaticamente

\---

## Tecnologias

HTML, CSS e JavaScript puro.

\---

## Links

Video: 
Kanban: https://trello.com/b/SltlH7et/hargegrid-intelligence-sprint-2

