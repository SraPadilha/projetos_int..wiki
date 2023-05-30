# INTRODUÇÃO

O desenvolvimento deste Projeto Integrado propicia a oportunidade de aplicação prática dos conceitos teóricos estudos nas disciplinas ao decorrer do semestre, desenvolvendo no aluno o conhecimento necessário para o futuro cotidiano profissional, e uma vivência prática dentro das organizações.
Deste modo, através da elaboração deste relatório, são colocadas as informações apresentadas sobre a arquitetura de computadores, melhorias de processo de software, plataformas contêineres de programação, e segurança em tecnologias RFID. Inserindo assim, o aluno em um momento que poderá vivenciar novas experiências, mesmo que maneira hipotética. Fortalecendo assim, a fixação do aprendizado e tem como finalidade a apresentação de conceitos e fundamentos sobre diversos aspectos e disciplinas; buscando evidenciar características sobre assuntos pertinentes em áreas específicas de atuação.

#  DESENVOLVIMENTO

##  TAREFA 1

A UML (Linguagem de modelagem unificada) é uma linguagem padrão para a elaboração da estrutura de projetos de software. Ela pode ser empregada para a visualização, a especificação, a construção e a documentação de artefatos que façam uso de sistemas complexos de software. A UML possui diagramas estruturais e comportamentais. Sobre esse assunto, responda as questões a seguir:

• Descreva a diferença entre os diagramas estruturais e comportamentais; 
Para começarmos e para entendermos melhor sobre as principais diferenças entre os diagramas estruturais e os diagramas comportamentais, vamos primeiramente entender separadamente o que cada um é e quais características possuem, além de identificarmos qual a aplicação mais adequada para cada caso.
 A UML usa elementos e associa-os de diferentes maneiras para formar diagramas que representam aspectos estáticos ou estruturais de um sistema, além de formar diagramas comportamentais, que registram os aspectos dinâmicos de um sistema. Ao todo existem 14 tipos diferentes de diagramas e dentre eles temos os estruturais e comportamentais.
Diagramas estruturais descrevem como os objetos interagem uns com os outros para criar um sistema funcional, priorizam a descrição estática de estruturas de um sistema, como classes, atributos e operações destas últimas, além de prováveis relacionamentos entre tais construções. Quanto à tipo, existem 7 tipos de diagramas estruturais sendo eles de classe, objetos, pacotes, estrutura composta, componentes, instalação (implantação) e o de perfil. 
Diagramas Comportamentais: detalha o funcionamento (comportamento) de partes de um sistema ou processos de negócio relacionados a tal aplicação. Descrevem o sistema computacional modelado em execução, isto é, como a modelagem dinâmica do sistema. São usados para visualizar, especificar, construir e documentar os aspectos dinâmicos de um sistema que é a representação das partes que “sofrem alterações”. Os diagramas comportamentais são divididos em 7 outros diagramas, assim como os estruturais, são eles caso de uso, atividades máquina de estado, e mais 4 que são classificados também como diagramas de interação sendo eles de sequência, comunicação, tempos, visão geral de interação.
Com isso podemos concluir que quanto a diferença temos que os diagramas de estrutura mostram as coisas no sistema modelado, em um termo mais técnico, eles mostram diferentes objetos em um sistema. Já os diagramas

comportamentais, mostram o que deve acontecer num sistema. Eles descrevem como os objetos interagem uns com os outros para criar um sistema funcional.

• Escolha um diagrama comportamental e um diagrama estrutural e descreva as suas principais características e em qual momento do projeto eles se encaixam. 
Fase de Concepção:
Diagrama de Caso de Uso.
Diagrama de Sequência.
Diagrama de Colaboração.
Diagrama de Atividades.
Diagrama de Máquina de Estados.
Fase de Elaboração
Diagrama de Classes.
Diagrama de Sequência.
Diagrama de Colaboração.
Diagrama de Atividades.
Diagrama de Máquina de Estados.
Fase de Construção
Diagrama de Instalação.
Fase de Implementação
Diagrama de Classes.
Diagrama de Sequência.
Diagrama de Colaboração.
Diagrama de Atividades.

## TAREFA 2

Para o design de interfaces, devemos nos preocupar com diversos aspectos. Imagine que você desenvolverá a página inicial do site de um programa para o ministério da educação. Ele poderá ser acessado tanto na web quanto nos dispositivos móveis. Esse programa fará o mapeamento de faculdades com cursos de tecnologia que existem no Brasil. Alguns itens importantes e necessários nessa interface: 
a) Login e senha 
b) Cadastro 
c) Uma parte visual, onde será colocado o mapa do Brasil e teremos o mapeamento de quantas faculdades temos no estado, quais as cidades que as oferecem e se entrarmos na cidade, poderemos ver quais são as faculdades naquele município. 
Faça uma pesquisa e descreva como você fará: 

a) Como você desenhará essa página inicial
         Uma tela inicial é o primeiro contato que os usuários veem quando iniciam um aplicativo ou site. É a oportunidade de construir a identidade de uma marca e mantém os usuários ocupados enquanto o aplicativo é carregado em segundo plano. Essa tela pode ser uma imagem, gráfico, logotipo ou animação, no caso proposto um mapa interativo.  
         A tela inicial define o padrão do que seus usuários devem esperar quando começam a interagir com seu aplicativo como o Login e Senha. Receber os usuários e definir os cadastros necessários e as expectativas é muito importante porque, se os usuários perceberem seu aplicativo de forma positiva nas primeiras instâncias de interação com ele, certamente aqui o usuário define se teve uma experiência positiva.

b) Que técnicas poderemos trabalhar para desenvolver essa página e 

Inicialmente vamos escolher uma técnica muito usada nas fazes iniciais e de aprendizagem que é a prototipagem que é uma técnica para construir uma versão rápida e aproximada de um sistema desejado ou partes desse sistema. O protótipo ilustra o sistema para usuários e designers. Isso permite que eles vejam falhas e inventem maneiras de melhorar o sistema. Ele serve como um veículo de comunicação para permitir que as pessoas que precisam do sistema revisem a interação proposta do usuário com o sistema. Para este propósito, é muito mais eficaz do que revisar as especificações do papel.

c) Quais os aspectos importantes da criação dessa página, como usabilidade entre outros 
Quanto aos aspectos importantes A usabilidade de um design depende de quão bem seus recursos acomodam as necessidades e contextos dos usuários. Portanto, a usabilidade do design deve conter estes elementos:
• Eficácia— Apoia os usuários na conclusão de ações com precisão.
• Eficiência — Os usuários podem executar tarefas rapidamente por meio do processo mais fácil.
• Engajamento — Os usuários acham agradável de usar e apropriado para seu setor/tema.
• Tolerância a erros —Suporta uma variedade de ações do usuário e só mostra um erro em situações errôneas genuínas.
• Facilidade de Aprendizagem — Novos usuários podem atingir metas com facilidade e ainda mais facilmente em visitas futuras.
Quando os usuários encontram uma interface pela primeira vez, devem ser capazes de encontrar o caminho com facilidade suficiente para atingir os objetivos sem depender de fatores complexos em nosso caso deve conseguir navegar com facilidade em um mapa interativo capaz de identificar as faculdades que temos no estado, quais as cidades que as oferecem e se entrarmos na cidade, poderemos ver quais são as faculdades naquele município com um simples comando.

d) Lembrando que deveremos desenvolver um protótipo dessa tela, como faremos isso?  
Em questão de desenvolver um protótipo, todos os itens acima, se fazem valer. Fazer um desenho do protótipo no Figma (caso não for necessário codificar). No Figma não é só possível desenhar as telas, como também deixar elas interativas. é possível usar quase que de maneira completa como uma aplicação codificada. Fazer o uso do style guide do Google. No figma inclusive, é possível baixar modelos com o style guide pronto.
Se necessário codificar, legal pensar em linguagens web mais básicas ou mais indicadas para a finalidade. O Python é muito utilizado para aplicações no geral e vem se mostrando cada vez mais utilizado. É uma linguagem de alto nível que serve para propósitos gerais, mas existem outras línguas que podem ser utilizadas para fazer este tipo de aplicação, alguns exemplos são, c#, c++, Javascript, PHP... dentre outras. depende do que será desenvolvido e, até mesmo uma API Jquery para consumir dados no mapa do Brasil, ou alguma outra API. Em paralelo, podendo alimentar com dados vindos do banco de dados.

##  TAREFA 3

1. def remove(self, valor): 
2. if self.head.data == valor: 
3. self.head = self.head.nextitem 
4. else: 
5. before = None 
6. navegar = self.head 
7. while navegar and navegar.data != valor: 
8. before = navegar 
9. navegar = navegar.nextitem 
10. if navegar: 
11. before.nextItem = navegar.nextItem 
12. else: 
13. before.nextItem = None 

a) Descreva como o método recebe o valor: 

 O método recebe o valor, que é vinculado a variável “valor”, através da função “remove”. Em seguida esse valor é procurado na lista. É importante ressaltar que há a verificação se o valor buscado corresponde ao item do cabeçalho(código 2).

b) Não sendo o método, como será a busca? Lembre-se do head. 

 Caso não seja o método, o programa busca o anterior (variável “before”) e o próximo (variável “nextitem”) em relação ao head.

c) Quais alterações ocorrerá na lista?

  Após o reconhecimento, ao invés de alterar toda a lista, apenas o valor do item anterior e do próximo é mudado. O que torna mais eficiente pois apenas o “before” e “nextitem” relacionados são alterados.


## TAREFA 4 

Instanciação é um processo muito comum na programação orientada a objetos. Isso porque, de certa forma, instanciar é o mesmo que realizar uma “cópia” de algo. Dessa forma, analise o código a seguir, identifique as linhas tracejadas (3 e 9) e escreva o código que falta para que ele funcione perfeitamente. Uma dica, a classe que você utilizará nesse código se chama user e o método que você precisará para conexão com o bando de dados se chama conectar.

1<?php
2require_once’usuarios.php’;
3 $user= new user();_______________________
4 if (isset($_POST['usuario'])){
5 $user = addslashes($_POST['usuario']);
6 $passwd = addslashes($_POST['senha']);
7
8 if (!empty($usuario) && !empty($senha)){
9 $u->$ user.conectar__________("nomeDB", "localhost", "user", "password");
10 if ($u->msgErro == ""){
11 if (!$u->logar($user, $passwd)){
12 echo "Credenciais incorretas!";
13 }
14 } else{
15 echo "Erro: " . $u->msgErro;
16 }
17 } else{
18 echo "Preencha todos os campos obrigatórios!";
19 }
20 }
21 ?>

Resolução:
<?php
require_once 'usuarios.php":
if (isset($_POST['usuario']}}
$user = addslashes($_POST['usuario']);
Spasswd = addslashes($_POST['senha']);
if (empty(Susuario) && (empty($senha}}{
Su = new User(); 
Su->conectar("nomeDB", "localhost", "user", "password"); 
if (Su->msgErro == "") { 
if ((Su->logar Suser, Spasswd}}{ 13 echo "Credencials incorretas!";
} else{
echo "Erro:"SumagErro
} 
} else {
echo "Preencha todos os campos obrigatórios!";
} 
?>

## TAREFA 5

Qual a diferença entre Bancos de dados relacionais e não relacionais? Cite as principais características e diferenças entre cada um deles.

Um banco de dados relacional é um tipo de banco de dados que armazena e fornece acesso a pontos de dados relacionados entre si. Banco de dados relacionais são baseados no modelo relacional, uma maneira intuitiva e direta de representar dados em tabelas. Em um banco de dados relacional, cada linha na tabela é um registro com uma ID exclusiva chamada chave. As colunas da tabela contêm atributos dos dados e cada registro geralmente tem um valor para cada atributo, facilitando o estabelecimento das relações entre os pontos de dados.
Já o banco de dados não relacional é um banco de dados que possibilita a flexibilidade na hora de armazenar os dados, já que não se limita a tabelas com linhas e colunas, como o banco de dados relacional. Esse tipo de banco de dados usa um modelo de armazenamento otimizado, que é adaptável para o requisito específico de cada dado, por exemplo: possibilita que os dados sejam armazenados como chave/valor simples; documento no formato JSON ou até mesmo em forma de gráfico, composto de bordas e vértices.
O banco de dados não relacional é um banco de dados que possibilita a flexibilidade na hora de armazenar os dados, já que não se limita a tabelas com linhas e colunas, como o banco de dados relacional. Esse tipo de banco de dados usa um modelo de armazenamento otimizado, que é adaptável para o requisito específico de cada dado, por exemplo: possibilita que os dados sejam armazenados como chave/valor simples; documento no formato JSON ou até mesmo em forma de gráfico, composto de bordas e vértices. Bancos de Dados Relacionais se adaptam mal a mudanças nas entidades, enquanto o Banco de Dados não Relacionais consegue manipular com facilidade mudanças em entidades, pois não precisa seguir uma estrutura pré-definida. Os Bancos de Dados Relacionais têm vantagens em consultas avançadas, graças às SQL queries, alguns Bancos de Dados não Relacionais também possuem capacidade de realizar consultas. Bancos de Dados não Relacionais têm a capacidade de armazenar quantidades gigantescas de dados, que fariam um Banco
de Dados Relacional parar de funcionar ou ficar superlento. Pelo fato dos Bancos de Dados não Relacionais focarem em usar um conjunto muito pequeno de funcionalidades de banco de dados, eles processam dados mais rápidos em relação aos Bancos de Dados Relacionais. Banco de Dados não Relacional se torna a melhor opção para armazenar dados não estruturados, não relacionados e de gigantesca escala. O maior motivo de usar um Banco de Dados não Relacional é poder manipular dados não estruturados com flexibilidade e com maior garantia na performance. Banco de Dados não Relacionais se tornam uma melhor opção para lidar com dados não estruturados como sistemas de logs, sistema de mensageria e é uma ótima opção para armazenar dados de jogos online. Banco de Dados Relacional, embora não seja a melhor opção para quantidades gigantes de dados, ainda assim não deixa de ser uma boa opção na maioria dos casos. Porém, isso pode gerar complexidade para a empresa que for manter a aplicação.O maior motivo de usar um Banco de Dados relacional é poder manipular dados estruturados através da incrível linguagem SQL. Banco de Dados Relacionais se tornam a melhor opção para lidar com dados estruturados como sistema que manipula documentos ou contratos, como por exemplo, sistema de folha de pagamentos ou sistema de passagens aéreas.

# CONCLUSÃO 

O trabalho foi elaborado visando apresentar uma breve aplicação prática sobre os tópicos estudados no período, observando as características de cada tema e abordando de forma clara e objetiva. Podendo aplicar as linguagens de programação na execução de tarefas, e aprofundar um pouco no conteúdo de Ferramentas.

# REFERÊNCIAS

https://creately.com/pt

https://natahouse.com/pt

https://kondado.com.br/blog/

https://www.oracle.com/br/cloud/

livro: Python Levado a Sério: Conselhos de um Faixa-preta Sobre Implantação,
Escalabilidade, Testes e Outros Assuntos 


