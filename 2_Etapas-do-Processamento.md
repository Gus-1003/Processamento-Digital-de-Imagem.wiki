# Passos Fundamentais em Projetos de PDI:
## Aquisição:
* Transforma ondas eletromagnéticas em dados digitais;
* Escolha da melhor forma de aquisição (Hora, luminosidade, fundo, resolução da câmera);
* Quanto mais padronizada for a aquisição menor será a complexidade do algoritmo;
* Conceitos:
	* Iluminação;
	* Elementos na cena;
	* Sistema de imageamento;
	* Projeção da cena num plano;
	* Imagem digitalizada;
	* Resolução Espacial;
		- É a medida do menor detalhe discernível em uma imagem (Medida: Pontos por polegada - DPI)
	* Resolução da Intensidade;
		- É a menor variação discernível de nível (Grau) de intensidade em uma imagem (Intervalo de níveis de cinza)
			+ 8 bits = 0 - 255
			+ 16 bits = 0 - 65535
			+ 32 bits = ...
		- Quanto maior a quantidade de bits (o intervalo de níveis de cinza) mais preciso e nítido se torna a imagem
* Componentes:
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