# luizfellipe-aula05-pi
 1. Criação do repositório
A criação do repositório é o primeiro passo para iniciar um projeto no GitHub. Um repositório é o local onde ficam armazenados os arquivos do projeto e todo o histórico de alterações realizadas nele. Ao criar um repositório, podemos definir se ele será público ou privado e adicionar arquivos iniciais, como o README, que serve para explicar o projeto.
 2. Clone do repositório
Clonar um repositório significa copiar o projeto que está no GitHub para o computador local. Isso permite que o desenvolvedor trabalhe nos arquivos do projeto em sua própria máquina, mantendo a conexão com o repositório original.

Exemplo de comando:
git clone URL_DO_REPOSITORIO

 3. Criação de branch
Uma branch é uma ramificação do projeto principal. Ela permite que novas funcionalidades ou correções sejam desenvolvidas sem alterar diretamente a versão principal do código. Isso ajuda a evitar conflitos e facilita o trabalho em equipe.

Exemplo:
git checkout -b nova-branch

 4. Registro de commits
O commit é o registro das alterações feitas no projeto. Cada commit salva uma versão das mudanças realizadas nos arquivos e inclui uma mensagem explicando o que foi modificado. Isso ajuda a manter o histórico do projeto organizado.

Exemplo:
git commit -m "Adiciona documentação inicial"

 5. Envio das alterações (push)
O comando push é utilizado para enviar as alterações feitas no repositório local para o repositório remoto no GitHub. Dessa forma, outras pessoas que trabalham no projeto podem acessar as mudanças realizadas.

Exemplo:
git push origin main

 6. Atualização do repositório local (pull)
O comando pull serve para atualizar o repositório local com as alterações feitas no repositório remoto. Ele baixa as mudanças mais recentes e integra essas alterações ao projeto local.

Exemplo:
git pull origin main

8. Criação de Issues
As Issues são usadas para registrar tarefas, erros, sugestões ou melhorias no projeto. Elas ajudam a organizar o trabalho e permitem acompanhar o que precisa ser feito ou corrigido.
 9. Organização com Milestone
Milestones são utilizadas para agrupar várias Issues relacionadas a um mesmo objetivo, como uma versão do projeto ou uma etapa importante do desenvolvimento. Elas ajudam a acompanhar o progresso das tarefas.
 10. Gerenciamento com Project
O recurso de Projects no GitHub permite organizar tarefas de forma visual, geralmente utilizando um quadro parecido com o método Kanban. As tarefas podem ser divididas em colunas como: a fazer, em andamento e concluído.
 11. Abertura de Pull Request
O Pull Request é utilizado para propor alterações em um projeto. Ele permite que mudanças feitas em uma branch sejam revisadas antes de serem adicionadas à branch principal. Durante esse processo, outros colaboradores podem revisar e comentar o código.
 12. Realização de Merge
O merge é o processo de unir as alterações de uma branch com outra, normalmente integrando uma branch de desenvolvimento com a branch principal do projeto. Após a aprovação do Pull Request, o merge é realizado para que as mudanças passem a fazer parte do código principal.
