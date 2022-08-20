# Passos Fundamentais em Projetos de PDI:
## Aquisição:
* Transforma ondas eletromagnéticas em dados digitais;
* Escolha da melhor forma de aquisição (Hora, luminosidade, fundo, resolução da câmera);
* Quanto mais padronizada for a aquisição menor será a complexidade do algoritmo;

### Conceitos base para aquisição de imagens:
* Iluminação;
* Elementos na cena;
* Sistema de imageamento;
* Projeção da cena num plano;
* _**Dimensões da Imagem:**_ Número total de pixels de largura e altura de uma imagem;
* Imagem digitalizada;

* _**Resolução Espectral:**_    
	- Está associado ao número de bandas espectrais que o sensor possui, a largura em comprimento de onda dessas bandas e as posições que as bandas estão situadas no espectro eletromagnético;
	- O melhor sensor possui: maior número de bandas, situadas em diferentes regiões e com larguras estreitas de comprimento de onda;
	- Desvantagens:
		+ Mais bandas = maior taxa de transmissão de dados = maior consumo de energia;
		+ Largura de banda mais estreita = captação de menor quantidade de radiação = baixa razão sinal/ruído;

* _**Resolução Espacial / óptica:**_    
	- Grau de detalhes = Maior quantidade de informações que podem ser extraídas da imagem;
	- É a medida do menor detalhe discernível em uma imagem (Medida: Pontos por polegada - DPI)
	- Em relação a impressões o ideal é a quantidade de "300 DPI".
        
* _**Resolução Temporal:**_
	- Capacidade de produzir um maior número de quadros em um determinado intervalo de tempo;
	- Permite o registro do movimento das estruturas;

* _**Resolução de Intensidade / contraste / Radiométrica:**_
	- É a menor variação discernível de nível (Grau) de intensidade em uma imagem (Intervalo de níveis de cinza)
		+ 8 bits = 0 - 255
		+ 16 bits = 0 - 65535
		+ 32 bits = ...
	- Quanto maior a quantidade de bits (o intervalo de níveis de cinza) mais preciso e nítido se torna a imagem

* Redimensionamento da imagem;

***

## Pré-processamento:
- Consiste no enfoque das características de interesse;
- Recuperar imagens que sofreram alguma perda;
	
- Componentes:
	* Filtragem / Realce
	* Restauração
	* Processamento de Imagens Coloridas
	* Wavelets e Processamento multirresolução 
	* Compressão
	* Processamento morfológico

***

## Segmentação:
- Consiste na extração ou identificação dos objetos contidos na imagem;
- Separando a região de interesse do resto;

***

## Representação e descrição:
- Extrair dados sobre o objeto (características superficiais);
- Ainda não pode ser considerado uma informação;

***
	
## Reconhecimento e Interpretação:
- Transforma as características e os dados (imagens) tratadas até agora e transformam em informação (Atribuindo rótulos a um objeto ou região);
- Produz informações que serão utilizadas na tomada de decisão;