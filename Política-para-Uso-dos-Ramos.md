O repositório tem dois ramos principais: `dev` e `master`. O ramo `master` é o ramo que mantém a versão estável que está disponível e entregue (_deployed_) para os usuários. O ramo `dev` é o ramo que são realizadas as possíveis modificações. 

No ramo `dev`, poderão ser criados os seguintes sub-ramos:
- `feature-<num-issue>`: para uma nova funcionalidade a ser criada no site;
- `bug-<num-issue>`: para correção de um possível _bug_.

Entende-se assim que, antes de criar um ramo no `dev`, é obrigatória a criação de uma _issue_ dentro do projeto.

No momento, **somente o Prof. Esdras** é responsável por fazer _merge_s no ramo `master` do projeto.