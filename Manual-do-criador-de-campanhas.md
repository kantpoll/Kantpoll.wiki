## Introdução

Campanha eleitoral é o período em que os candidatos apresentam seus projetos e propostas para a população. Ao final desse período, os eleitores são chamados para escolher seus representantes.
Não existem muitos softwares livres para se criar e administrar eleições, talvez por que os ganhos financeiros sejam poucos e o trabalho, muito, para desenvolver tal software.

O projeto se encontra em estágio *alpha*, isto quer dizer que algumas funcionalidades ainda não foram implementadas. Por exemplo, o módulo de microdoações, que permitirá que os eleitores façam pequenas doações anônimas para seus candidatos. Vale ressaltar que, apesar de as doações serem anônimas, haverá transparência quanto o montante recebido por cada candidato, a fim de coibir fraudes e caixa-dois.

Embora o projeto não esteja completo, ele é funcional e possui alguns diferenciais em relação às poucas alternativas existentes. O primeiro deles é uma preocupação extrema com a segurança e o anonimato dos eleitores. Por esse motivo, a comunicação entre os eleitores e o(s) servidor(es) da campanha ocorre via Tor Hidden Services, além disso, essa comunicação é criptografada com um algorítmo resistente a computadores quânticos chamado NTRU.

Nenhum script externo à campanha é chamado na página que armazena o voto dos eleitores, por isso não há propagandas do Google AdSense ou botões de curtir do Facebook, por exemplo. A Política de Segurança de Conteúdo (CSP) da página é a mais restritiva possível, se fosse mais, alguns scripts deixariam de funcionar. 

Foi feito um esforço para obfuscar as variáveis mais sensíveis do código. Além disso, a chave do usuário é gerada a partir da senha, do nome de usuário e de um mnemônico contido em um arquivo chamado cofre. Apesar desses esforços, sabemos que nenhum código é invunerável (especialmente se um hacker tiver acessso ao computador ou ao celular do usuário) _ desconfie dos projetos e dos especialistas que afirmam o contrário. Sabendo que nosso projeto pode ter vulnerabilidades, decidimos expor o seu código, para que outras pessoas possam encontrar e apontar suas falhas.

Outra preocupação relacionada com a segurança do eleitor é a possibilidade de compra de votos e de coação. Esse ponto costuma ser ignorado pelos projetos de e-voting, mas está sendo tratado pelo nosso projeto na etapa de cancelamento de votos.

Muitos projetos de e-voting esbarram no problema do registro de eleitores. Tentamos resolver isso de três maneiras, cada uma delas adequada a campanhas de porte diferente. Para pequenas campanhas, estamos permitindo o cadastro direto dos eleitores. Para campanhas médias, sugerimos que os criadores usem um servidor de e-mail com um domínio próprio e usem também nosso provedor de login. Para grandes campanhas, recomendamos que o criador da campanha crie seu próprio provedor de login, o qual deverá implementar os mesmos serviços que o nosso.

Existem outros diferenciais. Estamos propondo um papel mais ativo para os observadores eleitorais, usando a propriedade dos blockchains de serem transparentes e quase imutáveis em seus registros.

Também estamos usando uma propriedade do algoritmo criptográfico URS (Unique Ring Signatures) que permite traçar um perfil demográfico dos eleitores de cada candidato sem violar o anonimato dos eleitores.

Por fim, estamos trabalhando para tornar o projeto mais escalável ao dividir parte do processamento e do fornecimento de informações sobre a campanha entre diversos nós da rede.

## Antes de criar a campanha

O criador, antes de qualquer outra coisa, precisa ter uma ideia da quantidade de eleitores que participarão da campanha, quais serão as categorias de grupo de eleitor que ele criará (por exemplo, homens e mulheres), se haverá grupos anônimos, se haverá observadores eleitorais, qual será a data inicial e final da eleição e se há um site oficial da campanha.

Se a campanha for pequena, ele poderá deixar em branco os campos com o prefixo, sufixo e expressão regular de validação dos eleitores e adicionar posteriormente o e-mail (ou telefone) de cada eleitor.

Se a campanha tiver um número razoavelmente grande de eleitores, digamos, mais de cinco mil, o criador poderá usar o e-mail institucional de sua organização para validar os eleitores. Vamos dar um exemplo. O criador de uma eleição que envolva todos os alunos, professores e funcionários de uma universidade poderia usar como sufixo de validação "@suauniversidade.br" ou "@eleicao2018.suauniversidade.br".

Tratar de eleições de grande porte foge do escopo deste manual. Caso sua organização precise de ajuda para organizar uma eleição desse tipo, entre em contato conosco pelo e-mail contact@kantcoin.org.

## Como criar uma campanha

Assista esse [vídeo](https://www.youtube.com/watch?v=JVGMO7cArDg).

## Administrando uma campanha

Campanhas eleitorais apresentam etapas bem definidas:
1. Crie a campanha.
2. Crie as categorias de grupo (exemplo: homens, mulheres, anônimo).
3. Adicione certa quantidade de grupos de cada categoria. Lembre-se que cada grupo pode ter até 15 eleitores (atualmente).
    1. Se necessário, adicione mais grupos. (A próxima versão do *Kantcoin Server* virá com a taxa de ocupação dos grupos de cada categoria, a fim de facilitar a administração dos grupos)
4. Convide os eleitores a participarem da campanha e a escolherem um grupo.
    1. Faça isso compartilhando o link da campanha com eles. Esse link pode ser encontrado na página "Campanha" logo abaixo das "Informações básicas".
5. Insira um turno.
    1. Pode haver até cinco turnos. Turnos de doação serão possíveis na versão *beta* do *Kantcoin Server*, por enquanto, apenas turnos "normais" podem ser criados.
    2. O nome do turno deve ser pequeno (até 32 caracteres, sendo permitido apenas letras, números e alguns sinais de pontuação)
    3. Quando o turno é criado ele fica automaticamente ativo.
6. Insira os candidatos (obs. o link da imagem do candidato deverá terminar com uma extensão de arquivo de imagem (ex. jpg, png, bmp)
    1. Os candidatos poderão criar uma página pessoal (estilo blog) que ficará na rede IPFS, para isso eles precisarão baixar o *Kantcoin Server*, localizar a campanha, ir em "Meu perfil" e editar suas páginas e informações pessoais.
    2. Essa página deverá ser informada ao criador da campanha para que ele a adicione no campo "Inserir candidatos".
    3. Por enquanto, no endereço Ethereum dos candidatos, pode-se colocar 0x0, pois essa funcionalidade estará disponível somente a partir da versão *beta* do *Kantcoin Server*.
7. [Opcional] Insira os partidos e as questões (que são discussões nas redes sociais sobre temas relacionados à campanha).

*As últimas etapas devem ser seguidas exatamente nessa ordem.*

## Como adicionar administradores (avançado)

## Como adicionar nós observadores (avançado)

Após criada uma campanha, nós observadores podem ser adicionados facilmente. Basta instalar o *Kantcoin Server* em cada uma das máquinas que funcionarão como observadores, fazer login, definir o IP do enode, na página de configurações, e os três últimos digitos da porta do enode. Esses três últimos dígitos devem ser diferentes de 001, que é reservado para o criador da campanha, e devem ser únicos para cada nó.

Em cada nó, deve-se abrir o console (clicando-se com o botão direito no ícone do programa na barra de tarefas do Windows), digitar "whatIsMyEnode()" e depois "enode_without_ip", copiar o valor que aparece, alterar "[::]" pelo IP, e então inserir esse valor no campo "Enviar observadores eleitorais", da aba "Rede", no computador do criador da campanha. Até o momento, testamos apenas IPs de rede privada para configurar os nós.

Feito isso, em cada nó, deve-se localizar a campanha que se deseja observar, digitando o seu endereço IPFS no campo de pesquisa. Lembre-se de que o número de nós observadores não deverá ser maior que o número de nós da campanha que foi definido no momento de criação da mesma.

Pronto, os nós tentarão se conectar automaticamente, formando uma rede blockchain. Para verificar se os nós se conectaram corretamente, digite no console "the_contract.chairperson()", se tudo estiver OK, aparecerá um valor diferente de um monte de zeros.


