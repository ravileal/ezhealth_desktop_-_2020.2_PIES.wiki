## Modelagem de classes

O diagrama de Classes abaixo mostra todas as classes do sistema EzHealth, contendo também todos os seus relacionamentos, métodos e atributos. 

![](https://github.com/ravileal/ezhealth_desktop_-_2020.2_PIES/blob/main/docs/Imagens/class_diagram.png)

Modelo gerado a partir do [Visual Paradigm](https://www.visual-paradigm.com/).

## Descrição dos pacotes do diagrama

### Model

Neste pacote criamos todas as classes de modelo do sistema. Entre elas: usuario, exercicio, refeição, alimento e abstractAlimentacao. Nessa camada do sistema implementamos as regras de negócio referentes ao contexto em que o sistema está inserido.
A maioria das classes desse pacote está como uma classe concreta para sua instanciação e possui apenas uma classe abstrata(abstractAlimentacao) para representar de forma geral atributos que estão em comum entre classes de alimento e refeição.

### View

Para a classe de model criamos dois layouts principais. Esses layouts servem como modelos que podem ser estendidos para as demais classes que necessitem usa-los. Existem apenas dois layouts no sistema, o layout principal nomeado de `LayoutMain` e o layout de popus nomeado de `LayoutPopup`. Eles representam respectivamente, os modelos que devem servir para apresentação principal das telas, como a home, e para apresentação de telas de popup, utilizando `JDialog`, como é caso da tela popup editar exercício. As demais classes desse pacote são classificadas entre "Telas" e "Popups", com cada uma estendendo o `LayoutMain` para as "Telas" e o `LayoutPopup` para os "Popups". 

### Controllers

Para realizar a implementação dos controladores do projeto utilizamos a interface `CRUD` do pacote `Util`, tornando obrigatório a construção do escopo das operações essenciais. Além das operações necessárias cara classes controller devera conter os métodos necessários dependendo de seu contexto. Para realizar a validação de dados e tratamento de erros foram utilizadas exceções criadas no pacote `Exceptions`. As excessões serão "levantadas" de acordo com usa necessidade e deverão ser tratadas no pacote `View` apresentando para o usuário uma mensagem de auxilie ele realizar o fluxo correto na aplicação. 