## Conceitos utilizados
Dos conceitos vistos em aula, os mais importantes para este projeto foram os mencionados abaixo.

### Rigging e Weight Painting
Ao importar um objeto do tipo obj, ou seja, um objeto que não é nativo do three.js, temos algum problemas referentes à movimentação. No caso deste projeto, ao importar somente, por exemplo, a figura do Stormtrooper, não conseguíamos fazer nenhum tipo de movimento que não fosse mover a malha toda e, consequentemente, o objeto todo para pontos aleatórios do cenário.      
Pra resolver esse problema, usamos o rigging, que é basicamente criar um grafo que ajudou na movimentação necessária para a animação. Para objetos humanoides, como o Stormtrooper, os vértices são articulações e as arestas simulam os ossos. Dessa forma, fica bem mais simples imaginar e simular as animações.    
Para além da criação desse esqueleto, tivemos que cuidar da associação de peso para cada um dos ossos, visto que não podíamos ter casos nos quais, ao tentar levantar um braço, havia deformações no tórax. Pra isso, foi usado o weight panting, que é uma ferramenta do Blender.

### Interpolações entre KeyFrames
As animações foram feitas a partir de diferentes interpolações entre as poses criadas e adicionadas como KeyFrames.
Neste projeto foram usadas as seguintes interpolações:
- interpolação linear
- interpolação quadrática
- interpolação de grau cinco
- interpolação por Bézier

### Sistemas de Coordenadas
Como visto em sala, existem alguns sistemas de coordenadas principais na hora de colocar um objeto em cena. 
#### Objeto
Primeiro, trabalhamos com o sistema de coordenadas do objeto. Esse sistema foi o usado no momento da modelagem, rigging e animação. Não nos preocupamos com o tamanho do objeto, sua posição ou rotação em relação a cena, apenas com os aspectos que diziam diretamente ao objeto.

#### Cena
Após a modelagem do objeto, o inserimos na cena. No caso deste projeto houve uma facilidade, uma vez que o Blender importa o arquivo .obj de forma que conseguimos visualizar como o objeto se comportava em relação a cena. Então a escala e rotação foi bem mais simples.

#### Câmera
O sistema de coordenadas da câmera foi o último passo, sendo que foi mexido apenas quando já havíamos inseridos todos os objetos no three.js. 