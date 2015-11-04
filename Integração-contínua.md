## O que é?

A integração  contínua  é  um  termo  originado  na  metodologia  ágil  XP  e  utilizado  em diversas metodologias, consistindo em algo simples: o desenvolvedor integra o código alterado  e/ou  desenvolvido  ao  projeto  principal  na  mesma  frequência  com  que  as funcionalidades são desenvolvidas, sendo feito muitas vezes ao dia em vez de apenas uma  vez.  O  objetivo  principal  de  utilizar  a  integração  contínua  é  verificar  se  as alterações  ou  novas  funcionalidades  não  criaram  novos  defeitos  no  projeto  já existente.  A  prática  da  integração  contínua  pode  ser  feita  através  de  processos manuais  ou  automatizados,  utilizando  ferramentas  como  o  Jenkins,  Hudson  entre outros.  *GGÁS*

> Integração Contínua é uma pratica de desenvolvimento de software onde os membros de  um  time  integram  seu  trabalho  frequentemente,  geralmente  cada  pessoa  integra pelo  menos  diariamente  –  podendo  haver  múltiplas  integrações  por  dia.  Cada integração  é  verificada  por  um  build  automatizado  (incluindo  testes)  para  detectar erros de integração o mais rápido possível. Muitos times acham que essa abordagem leva a uma significante redução nos problemas de integração e permite que um time desenvolva software coeso mais rapidamente. *Martin Fowler*

## Jenkins
 A ferramenta Jenkins  é  uma  forma  de  prover integração  contínua,  uma  das  práticas mais  importantes  do  desenvolvimento  ágil.  Através  dela,  é  possível  agilizar  tarefas demoradas  como  a  compilação  de  um  projeto  e  a  execução  dos  seus  testes automatizados.  Com  um  servidor  de  integração  contínua  bem  configurado,  essas tarefas são executadas a cada mudança no repositório de código e, em caso de erros de  compilação  ou  falhas  nos  testes  automatizados,  todos  os  desenvolvedores  são alertados  rapidamente.  Dessa  forma,  se  o  servidor  de  integração  não  aponta problemas no projeto, a equipe tem a segurança de que as mudanças no código estão de acordo com a bateria de testes. Jenkins  é  um  sistema  de  Integração  Contínua  (CI),  projetado  para  fazer  builds automáticos de um projeto a partir de gatilhos pré-definidos (periódico, a cada push no repositório, ao acessar uma URL, etc). A ideia é garantir que apenas builds de sucesso possam ser publicados em produção, usando para isso um cartridge Jenkins, disponível na plataforma. 

Para maiores informações, ver: 

https://wiki.jenkins-ci.org/display/JENKINS/Meet+Jenkins 

http://blog.caelum.com.br/integracao-continua-de-projeto-java-com-jenkins/ 

https://getupcloud.com/blog/integracao-continua-com-jenkins 

## Instalação

Para instalar o Jenkins, selecione [aqui](https://jenkins-ci.org/).