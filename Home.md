# Bem vindos a Wiki do projeto
##### Escrito por mim

## Pq isso aqui foi criado?
desde o começo da sprint tivemos problemas gigantescos com _branchs _ e cada um seguindo um padrão de código ( veja imagem do git kraken abaixo) 

![git](https://github.com/jhennerson/ScrumProjectLDSD5/assets/43907990/d37ec6f1-57fd-49f8-9814-b6fac75d555f)

Então foi decidido que seguiremos um padrão de commits para evitar futuros problemas

## Padrão de commit

Para cada tarefa criada no Jira haverá uma branch especifica : 

[SIGLA-DO-PROJETO]-[NUMERO-DA-TAREFA]--[RESUMO-DA-TAREFA]
SDCPS-666--criar-wiki

## FAQ


### MaS e sE eU pReCiSaR do CoDiGo dE fUlAnO ??

basta pedir para o fulano fazer um merge request para a sprint atual e vc fazer um `git rebase` na sua tarefa
exemplo, estou na **SDCPS-666--criar-wiki** e preciso do código do fulano que está na **SDCPS-420--achar-o-sentido-da-vida** , peça para fulano fazer um _merge request_ para _sprint _ atual e depois usar o comando `git rebase`, assim sua branch se atualizará com o mais recente da sprint atual

### pQ eU nÃo cOnSiGo cRiAr BrAnCh nO gItHuB ? 

para evitar problemas do passado , será implementado um sistema que impeça branchs aleatorias, você ainda será capaz de criar _branchs _ locais, mas as remotas serão restritas para contemplar somente as tarefas


