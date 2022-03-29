Welcome to the UE5-Particles wiki!

Partículas são efeitos visuais, planos voltados para o usuário que através da texturização e animação criam efeitos visuais no cenário. Há diversos tipos de partículas, água, terra, fumaça, fogo, explosões, as folhas que caem das árvores e assim por diante. A Unreal Engine 5 fornece grandes possibilidades de efeitos, entendendo sua lógica se consegue resultados muito satisfatórios.

Para colocar uma partícula no cenário basta ir na pasta Content > StarterContent > Particles
Nela estarão disponíveis algumas partículas já configuradas, para criar uma do zero basta clicar com botão direito e selecionar Sistema de Partículas.
Para colocar ela no cenário basta arrastar a partícula.
Para configurar uma partícula se deve selecionar ela, abrindo uma nova aba com as sua configurações. A maneira como a Unreal lê as partículas é pelos emissores, da esquerda para direita, e dentro do emissor de cima para baixo. Desse modo partículas se trabalham por camadas. Para encontrar a BLueprints de um emissor, selecione Necessário e nos Detalhes clique em Material.
Para anexar a nova particula, tem que apertar o botão direito e clicar na opção Blueprint Class na opção Ator. Vai gerar uma nova janela, entre nela faça as configurações e coloque o objeto que quer que a particula surja no jogo.