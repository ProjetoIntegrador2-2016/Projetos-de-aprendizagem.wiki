
### [Siglas](Glossary#siglas)

[A](Glossary#a-1) - [B](Glossary#b-1) - [C](Glossary#c-1) - [D](Glossary#d-1) - [F](Glossary#f-1) - [G](Glossary#g-1) - [H](Glossary#h-1) - [I](Glossary#i-1) - [J](Glossary#j-1) - [K](Glossary#k-1) - [L](Glossary#l-1) - [M](Glossary#m-1) - [N](Glossary#n-1) - [O](Glossary#o-1) - [P](Glossary#p-1) - [Q](Glossary#q-1) - [R](Glossary#r-1) - [S](Glossary#s-1) - [T](Glossary#t-1) - [U](Glossary#u-1) - [V](Glossary#v-1) - [X](Glossary#x-1) - [Y](Glossary#y-1) - [Z](Glossary#z-1)

***

###A

**argparse**

O módulo argparse possibilita passar argumentos ao programa que está sendo rodado através da própria linha de comando. O argparse permite também definir argumentos obrigatórios e não obrigatórios.

Referência: https://docs.python.org/3/library/argparse.html

###C

**Canny**

Canny Edge Detection é um algoritmo de detecção de bordas.

Referência: http://docs.opencv.org/3.1.0/da/d22/tutorial_py_canny.html

**cv2.Canny(image, minVal, maxVal)**

Quaisquer arestas com gradiente de intensidade superior a *maxVal* a certeza de ser bordas e aqueles abaixo minval a certeza de ser não-arestas, de modo descartados. Aqueles que ficam entre estes dois limites são bordas classificados ou não arestas com base em sua conectividade. Se eles estiverem conectados à pixels "certeza de ponta", eles são considerados parte de bordas. Caso contrário, eles também são descartados.

O primeiro argumento é a imagem de entrada. Segundo e terceiro argumento são os valores mínimo e máximoL respectivamente. O terceiro argumento é o tamanho da abertura

** cv2.approxPolyD(contour, precision)**

Se aproxima de uma curva(s) poligonal com a precisão que se deseje. Dada uma curva composta de segmentos de linhas, esta função encontra uma curva semelhante com n pontos.

precision = distância máxima do contorno para contorno aproximado. É um parâmetro de precisão, ou seja, o quanto é aceitável.

![Ramer-Douglas](https://upload.wikimedia.org/wikipedia/commons/thumb/3/30/Douglas-Peucker_animated.gif/220px-Douglas-Peucker_animated.gif)

**cv2.arcLength()**

Calcula um perímetro de contorno de um comprimento da curva.

http://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html#arclength

**cv2.boundingRect**
Calcula o up-direito retângulo delimitador de um conjunto de pontos.

**cv2.cvtColor()**

Função que converte imagens de um sistema de cores para outro, como BGR ↔ cinza, BGR ↔ HSV, entre outros.

Referência: http://docs.opencv.org/3.1.0/df/d9d/tutorial_py_colorspaces.html

**cv2.findContours()**

Referências: 

- Encontrar contornos
    * http://docs.opencv.org/trunk/d4/d73/tutorial_py_contours_begin.html

- Contour Retrieval Mode

    * http://docs.opencv.org/trunk/d9/d8b/tutorial_py_contours_hierarchy.html

- Flags: CHAIN_APPROX_SIMPLE e CHAIN_APPROX_NONE

    * http://opencvpython.blogspot.com.br/2013/01/contours-5-hierarchy.html

**cv2.contourArea()**

Calcula uma área de contorno.

Referência: http://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html#contourarea

**cv2.drawContours()**

###D

**deque**

Biblioteca com uma estrutura de dados semelhante à uma lista com que empilha e desempilha para manter uma lista das últimas localizações N (x, y) do target no fluxo de vídeo. Manter tal fila nos permite desenhar o rastro da bola como rastreá-la.

###I

**imutils**

Biblioteca de funções de conveniência do OpenCV para fazer algumas tarefas básicas facilmente, por exemplo, fazer redimensionamentos.