# Manual do criador de campanhas

## Do que se trata tudo isso?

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

