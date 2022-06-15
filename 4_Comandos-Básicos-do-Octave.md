## Funções:

1. Variável = imread (endereço da imagem); -> O octave insere dentro da variável o conteúdo da foto;
2. figure (Variável); -> O octave imprime uma janela com a imagem;
	
3. Dimensões da imagem:
	* size (Variável); -> O octave imprime os valores de X e Y da matriz;
	* size (Variável, 1); -> O octave imprime os a quantidade de linhas da matriz;
	* size (Variável, 2); -> O octave imprime os a quantidade de colunas da matriz;
		
4. Canais de cores:
	* figure, imshow(Variável(:,:,1)); -> Exibe o canal Red;
	* figure, imshow(Variável(:,:,2)); -> Exibe o canal Green;
	* figure, imshow(Variável(:,:,3)); -> Exibe o canal Blue;

        ***

	* Variável(:,:,1)) = 0 até 255; -> Varia a intensidade de cores de cina do canal Red;
	* Variável(:,:,2)) = 0 até 255; -> Varia a intensidade de cores de cina do canal Green;
	* Variável(:,:,3)) = 0 até 255; -> Varia a intensidade de cores de cina do canal Blue;
		
5. Atribuir um canal de cor a outra variável:
	* R = Variável(:,:,1);
	* figure, imshow(Variável);
		
6. Rotação da imagem:
	* I2 = rotate(Variável(:,:,1));
	* imshow(I2);
		
7. Salvar imagem no disco:
	* imwrite (Variável, 'endereço.jpg/png');

## Algoritmos:
- Criar imagem: 
	* X = zeros(10,20) -> 10 sendo as linhas e 20 sendo as colunas;

- Plotar a imagem em intensidades de cinza:
	* X = unint8(x) -> A profundidade da intensidade das cores de cinza é de 8 bits;

- Transformar (RGB -> Gray):
	* cinza = rgb2gray (x);
	* imshow(cinza);