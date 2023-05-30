# INTRODUÇÃO
O desenvolvimento deste Projeto Integrado propicia a oportunidade de aplicação prática dos conceitos teóricos estudos nas disciplinas ao decorrer do semestre, desenvolvendo no aluno o conhecimento necessário para o futuro cotidiano profissional, e uma vivência prática dentro das organizações.
Deste modo, através da elaboração deste relatório, são colocadas as informações apresentadas sobre a arquitetura de computadores, melhorias de processo de software, plataformas contêineres de programação, e segurança em tecnologias RFID. Inserindo assim, o aluno em um momento que poderá vivenciar novas experiências, mesmo que maneira hipotética. Fortalecendo assim, a fixação do aprendizado e tem como finalidade a apresentação de conceitos e fundamentos sobre diversos aspectos e disciplinas; buscando evidenciar características sobre assuntos pertinentes em áreas específicas de atuação.


# DESENVOLVIMENTO

## TAREFA 1

O processamento paralelo é um método de computação de executar dois ou mais processadores (CPUs) para lidar com partes separadas de uma tarefa geral. Dividir diferentes partes de uma tarefa entre vários processadores ajudará a reduzir a quantidade de tempo para executar um programa. Qualquer sistema que tenha mais de uma CPU pode executar processamento paralelo, bem como processadores multi-core que são comumente encontrados em computadores hoje.
Ratifica Silberschatz (2013), que “o   conceito   de   paralelismo,   também   conhecido   como   processamento   paralelo   (ou programação paralela), refere-se à capacidade computacional de executar dois ou mais processos simultaneamente.”
O processamento paralelo é comumente usado para executar tarefas e cálculos complexos. Os cientistas de dados geralmente fazem uso de processamento paralelo para tarefas de computação e uso intensivo de dados.
Normalmente, cada processador funcionará normalmente e executará operações em paralelo conforme as instruções, extraindo dados da memória do computador. Os processadores também contarão com software para se comunicarem uns com os outros para que possam ficar em sincronia em relação às alterações nos valores dos dados. Supondo que todos os processadores permaneçam sincronizados entre si, no final de uma tarefa, o software encaixará todos os dados.
Computadores sem vários processadores ainda podem ser usados em processamento paralelo se estiverem conectados em rede para formar um cluster.
Multithreading é um recurso de CPU  que permite que dois ou mais threads de instruções sejam executados independentemente enquanto compartilham o mesmo recurso. Uma thread é uma sequência independente de instruções que podem ser executadas em paralelo com outras threads que fazem parte do mesmo processo raiz.
O multithreading permite que várias tarefas simultâneas possam ser executadas em um único processo. Quando os cientistas de dados estão treinando algoritmos de aprendizado de máquina, uma abordagem multithread à programação pode melhorar a velocidade quando comparada aos programas tradicionais de multiprocessamento paralelo.
Embora seja mais rápido para um sistema operacional alternar entre threads para uma tarefa de CPU ativa do que alternar entre processos diferentes, o multithreading requer uma programação cuidadosa para evitar conflitos.
Processadores multi-core são chips que contêm dois ou mais processadores para melhor desempenho, consumo de energia reduzido e processamento mais eficiente de várias tarefas. Essas configurações de vários núcleos são semelhantes a ter vários processadores separados instalados no mesmo computador. A maioria dos computadores pode ter de dois a quatro núcleos; aumentando até 12 núcleos.
	Há algumas décadas, o mercado de processadores é dominado por dois grandes fabricantes. O primeiro sem dúvida é a Intel que inclusive nos primórdios da era PC foi a criadora da plataforma X86. E o segundo fabricante é AMD, que tem como singularidade a busca pela inovação ou algum tipo de vantagem competitiva sobre a Intel, incorporando custo x benefício em sua linha de produtos.
	Deste modo, desde 2019 ambos os fabricantes lançaram uma geração moderna de processadores, denominada de “Linha 9”. A Intel com o poderoso processador Intel Core i9-9900K,  e a AMD trouxe  o Ryzen 9 3900X.
	Dentre suas principais características o processador Intel Core i9-9900K é considerado o processador para jogos mais rápido do mundo, operando em frequências que podem variar de 3,7 Ghz; até 5,3 Ghz com Max Turbo. Ainda conta com 10 núcleos de processamento e 20 linhas de thread para execução e Cache 20MB.
	Em contrapartida o AMD Ryzen 9 3900 X opera com um clock de 3,7 Ghz e 4,8 Ghz para o Max Turbo; 24 linhas de execução thread e 24 Linhas de processamento, Cache 70MB, e 12 núcleos de processamento.

![image](https://github.com/SraPadilha/projetos_int./assets/110247189/ca85daef-49e5-48c9-8654-0da01bd87f48)

## TAREFA 2

	Melhoria de Processos de Software Brasileiro (MPS.BR), trata-se de um modelo de qualidade desenvolvido na década de 2000 tendo como finalidade aprimorar a capacidade de desenvolvimento de software das empresas brasileiras.
	Suas definições foram fomentadas pela ISO/IEC 12207 e ISO/IEC 15504, que são modelos e normas conhecidos internacionalmente; porém na MPS.BR tais modelos foram reajustados e adaptados para a realidade brasileira.
	O modelo brasileiro estabelece patamares evolutivos dos processos, que são denominados de níveis de maturidade. Ainda, de acordo com o modelo, cada um dos 7 níveis de maturidade que uma organização se encontra; demonstrará a sua capacidade futura de execução de novos processos.

![image](https://github.com/SraPadilha/projetos_int./assets/110247189/08214409-4bfa-4dd1-bf2b-55346e9e9ce8)

O primeiro nível de maturidade a ser implementado é o nível G, enquanto o nível máximo a ser alcançado é o nível A.
	Deste modo para que o Nível G implementado é necessário seguir dois propósitos com os seguintes objetivos:
•	Gerência de Requisitos – tem como objetivo principal gerenciar e identificar possíveis erros naquilo que está sendo entregue ao cliente final. Permitindo assim, identificar problemas com produtos, componentes e inconsistências com o projeto.
•	Gerência de Projetos – Tem objetivo de estabelecer e acompanhar se as metas e requisitos estão sendo atendidos de acordo com o escopo, prazo e custos estabelecidos; fornecendo assim informações que possam corrigir possíveis desvios.

## TAREFA 3

Os contêineres são uma forma de virtualização do sistema operacional. Um único contêiner pode ser usado para executar qualquer coisa, desde um pequeno micro serviço ou processo de software até um aplicativo maior. Dentro de um contêiner estão todos os executáveis necessários, código binário, bibliotecas e arquivos de configuração. Em comparação com as abordagens de virtualização de servidor ou máquina, no entanto, os contêineres não contêm imagens do sistema operacional. Isso os torna mais leves e portáteis, com uma sobrecarga significativamente menor. Em implantações de aplicativos maiores, vários contêineres podem ser implantados como um ou mais clusters de contêiner. Esses clusters podem ser gerenciados por uma plataforma de contêiner, como o Kubernetes.
Os contêineres são uma maneira simplificada de criar, testar, implantar e reimplantar aplicativos em vários ambientes, do laptop local de um desenvolvedor a um data center local e até a nuvem. Os benefícios dos contêineres incluem:

•	Menos sobrecarga do Sistema Operacional - contêineres exigem menos recursos do sistema do que os ambientes de máquina virtual tradicional ou de hardware porque não incluem imagens do sistema operacional.
•	Maior portabilidade - Os aplicativos executados em contêineres podem ser implantados facilmente em vários sistemas operacionais e plataformas de hardware diferentes.
•	Operações mais consistentes – As equipes de DevOps sabem que os aplicativos em contêineres serão executados da mesma forma, independentemente de onde forem implantados.
•	Maior eficiência - Os contêineres permitem que os aplicativos sejam implantados, corrigidos ou dimensionados mais rapidamente.
•	Melhor desenvolvimento de aplicativos - Os contêineres suportam esforços ágeis e DevOps para acelerar os ciclos de desenvolvimento, teste e produção.

## TAREFA 4

	Nos últimos anos, o RFID tem sido aplicado em toda a indústria e serviços, graças à sua facilidade de uso e suas múltiplas aplicações práticas, incluindo identificação de animais, controle de acesso, verificação de passaporte, cartões de transporte e pagamento, controle de acesso de carros, rastreabilidade da cadeia de suprimentos, logística , ou pagamento de pedágio. No entanto, apesar de se tornar uma tecnologia cotidiana, muitas entidades públicas e privadas não têm considerado a segurança dos sistemas RFID como um requisito básico. Na verdade, é fácil encontrar muitos sistemas comerciais que contêm falhas críticas de segurança e vulnerabilidades que permitem a clonagem de tags ou a reprodução direta de sinais. Essas vulnerabilidades permitem que os invasores acessem determinados serviços ou instalações, obtenham ou alterem informações pessoais e até rastreiem pessoas.
	Confidencialidade, integridade e disponibilidade, é o conjunto de 3 pilares da CID; sendo um modelo desenvolvido para orientar as políticas de segurança da informação.
•	A confidencialidade é aproximadamente equivalente à privacidade. As medidas de confidencialidade são projetadas para evitar informações confidenciais de tentativas de acesso não autorizado. É comum que os dados sejam categorizados de acordo com a quantidade e o tipo de dano que poderia ser causado se caísse em mãos erradas. Medidas mais ou menos rigorosas podem então ser implementadas de acordo com essas categorias.
•	A integridade envolve a manutenção da consistência, precisão e confiabilidade dos dados durante todo o seu ciclo de vida. Os dados não devem ser alterados em trânsito e devem ser tomadas medidas para garantir que os dados não possam ser alterados por pessoas não autorizadas (por exemplo, em violação de confidencialidade).
•	Disponibilidade significa que a informação deve ser consistente e prontamente acessível para as partes autorizadas. Isso envolve a manutenção adequada de hardware e infraestrutura técnica e sistemas que armazenam e exibem as informações.
Sabe-se que a segurança é quase inexistente nas tags RFID, embora a escrita não seja permitida, a tag envia continuamente os dados armazenados sem qualquer requisito de autenticação.
Neste sentido, a sugestão trata-se de uma situação totalmente hipotética, uma vez que não é possível reconstruir a tecnologia que é uma realidade existente.
Utilizando-se do princípio da integridade, que entre seus aspectos prioriza a confiabilidade da fonte de dados fornecida. A sugestão seria a utilização de uma tecnologia de leitura aplicada a um mecanismo de dois fatores.
Neste dispositivo aprimorado, somente a após  a primeira leitura, seria habilitada a leitura da tag principal. Deste modo, a primeira leitura representa uma espécie de “senha” para o leitor, que entenderia que aquela é a fonte confiável. 
Deste modo, uma possível informação enviada de tags sem permissão, ou que não possuam a primeira leitura, seriam ignoradas.

# CONCLUSÃO

Ao desenvolver este relatório fica evidenciado que desde o lançamento da plataforma X86, a indústria de processadores ao longo de décadas nunca parou no tempo, onde existe uma constante evolução de seus componentes e as tecnologias aplicadas, tendo como foco principal incremento de desempenho e redução da dissipação de calor e consumo de energia.
O relatório discorre também sobre a Melhoria do Processo de Software Brasileiro, conceituando-o e apresentando os seus níveis de maturidade aplicados.
Outro ponto abordado, foi o uso da plataforma de contêineres em programação, considerando as vantagens do gerenciador Kubernetes. 
Finaliza-se este objeto de estudo, onde embora os sistemas RFID possam implementar medidas de segurança sofisticadas, alguns desenvolvedores adotaram a tecnologia sem levar em conta tais mecanismos. Uma metodologia como a proposta neste trabalhos poderia ajudar a realizar auditorias e determinar o nível de segurança de um sistema RFID antes de levá-lo de um ambiente de teste para uma situação real.
Neste sentido, a elaboração deste projeto, trouxe um bom aprendizado e uma possibilidade de potencializar os estudos e os conhecimentos dos futuros profissionais da área de desenvolvimento.

# REFERÊNCIAS

J. Abawajy. Aprimorando a resistência da etiqueta RFID contra ataques de clonagem. In: Terceira Conferência Internacional sobre Segurança de Redes e Sistemas; 2009; Costa Dourada, Austrália. pág. 18-23. doi:10.1109/NSS.2009.101

Processamento Paralelo. TechTarget. 2019. Disponível em: https://www.techtarget.com/searchdatacenter/definition/parallel-processing Acesso em 09 maio 2022.

Silberschatz, A. Fundamentos de Sistemas Operacionais: princípios básicos 1a ed., LTC, 2013

Tanenbaum, A. S. Sistemas Operacionais modernos.  3a ed., Pearson/Prentice Hall,2010.





