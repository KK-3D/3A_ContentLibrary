# 3A_Content Library

**Manual de utilização para LightWave Layout**

O **3A_Content Library** permite guardar, organizar e reutilizar objetos, materiais e cenas através de uma biblioteca local. A interface combina uma hierarquia de pastas, pesquisa por nome, miniaturas, favoritos e ferramentas de colocação de conteúdos na viewport.

Os nomes dos comandos são apresentados tal como aparecem na interface, em inglês. As explicações e os exemplos estão em português.

## Índice

- [1. Instalação e primeiros passos](#1-instalação-e-primeiros-passos)
- [2. Organização da interface](#2-organização-da-interface)
- [3. Caminhos e ficheiros](#3-caminhos-e-ficheiros)
- [4. Hierarquia de pastas](#4-hierarquia-de-pastas)
- [5. Pesquisa](#5-pesquisa)
- [6. Filtros, ordenação e favoritos](#6-filtros-ordenação-e-favoritos)
- [7. Miniaturas e seleção de assets](#7-miniaturas-e-seleção-de-assets)
- [8. Guardar conteúdos na biblioteca](#8-guardar-conteúdos-na-biblioteca)
- [9. Colocar objetos na cena](#9-colocar-objetos-na-cena)
- [10. Substituir objetos](#10-substituir-objetos)
- [11. Aplicar e restaurar materiais](#11-aplicar-e-restaurar-materiais)
- [12. Abrir e adicionar cenas](#12-abrir-e-adicionar-cenas)
- [13. Gestão de assets e pastas](#13-gestão-de-assets-e-pastas)
- [14. Integração com 3A_Scene List](#14-integração-com-3a_scene-list)
- [15. Cache e desempenho](#15-cache-e-desempenho)
- [16. Referência de atalhos](#16-referência-de-atalhos)
- [17. Exemplos de utilização](#17-exemplos-de-utilização)
- [18. Resolução de problemas](#18-resolução-de-problemas)
- [19. Cópias de segurança e transporte](#19-cópias-de-segurança-e-transporte)

## 1. Instalação e primeiros passos

### Instalação

O plugin destina-se ao **LightWave Layout para Windows de 64 bits**. O pacote compilado contém o ficheiro `3A_ContentLibrary.p`, dentro da pasta `3A_Content Library`.

1. Extraia o ZIP para uma pasta permanente do computador.
2. No Layout, utilize a gestão de plugins para adicionar `3A_ContentLibrary.p`.
3. Procure o comando **3A_ContentLibrary** e associe-o a um menu ou a um atalho, através da configuração do Layout.
4. Execute o comando para abrir a janela da biblioteca.

O ficheiro `.p` é o plugin que se instala. O pacote de código-fonte é disponibilizado separadamente e não é necessário para a utilização normal.

### Primeira utilização

1. Clique em **Browse...**, ao lado de **Library**, e escolha a pasta da biblioteca.
2. Crie ou selecione uma subpasta na hierarquia.
3. No Layout, selecione um objeto e clique em **Save Object**.
4. Selecione o asset criado e utilize **Set Thumbnail...** para lhe atribuir uma imagem.
5. Arraste a miniatura para uma viewport 3D do Layout.

Na ausência de uma localização previamente guardada, o plugin tenta utilizar a pasta `3A_Content Library` nos Documentos do utilizador.

### Definições iniciais

| Opção | Estado inicial |
| --- | --- |
| Tipo de conteúdo | **Show all** |
| Tamanho das miniaturas | **Medium** |
| Representação durante o arrasto | **Shaded Solid** |
| Snap à geometria | **Snap to mesh** ligado |

## 2. Organização da interface

| Área ou comando | Função |
| --- | --- |
| **Library** | Mostra a raiz da biblioteca local. |
| **Browse...** | Escolhe outra raiz para a biblioteca. |
| **Refresh** | Atualiza a hierarquia e os conteúdos apresentados. |
| **Show all / Objects / Materials / Scenes** | Seleciona os tipos de conteúdo a apresentar. |
| **Scene LWO** | Mostra o destino dos ficheiros `.lwo` extraídos para os objetos colocados por arrasto. |
| **Choose...** | Escolhe esse destino `.lwo`. |
| **Save Object** | Guarda os objetos selecionados no Layout como assets. |
| **Save Material** | Guarda a superfície selecionada no Surface Editor. |
| **Save Scene** | Guarda uma cópia da cena como asset. |
| **Set Thumbnail...** | Atribui uma imagem à miniatura do asset ativo. |
| **Manage...** | Disponibiliza operações de gestão. |
| **Sort** | Define a ordem dos assets. |
| **Favorites** | Apresenta os favoritos de toda a biblioteca, respeitando o filtro de tipo. |
| **Bounding Box / Wireframe / Shaded Solid** | Define a representação dos objetos durante o arrasto. |
| **Small / Medium / Large** | Define o tamanho das miniaturas. |
| **Search** | Localiza pastas e assets pelo nome. |
| Hierarquia lateral | Permite navegar e organizar as pastas. |
| Grelha de assets | Apresenta miniaturas, nomes, seleção e favoritos. |
| **Snap to mesh** | Coloca objetos sobre a geometria encontrada sob o cursor. |
| **Grid snap** | Ajusta a colocação à grelha quando é utilizado o plano de referência da vista. |
| **Restore last material** | Recupera a superfície anterior à última aplicação de material guardada pelo plugin. |
| Barra inferior | Apresenta resultados, instruções e mensagens de erro. |

A janela pode ser redimensionada. O separador à direita da hierarquia permite ajustar a largura da área lateral. O botão de seta junto à pesquisa oculta ou volta a mostrar essa área.

## 3. Caminhos e ficheiros

### Library: localização dos assets

**Library** é a pasta que contém a biblioteca e a sua organização. Alterá-la muda a coleção apresentada; não move automaticamente os conteúdos da biblioteca anterior.

Use **Browse...** para escolher a pasta. O campo mostra o caminho e não é um campo de edição livre. O botão **X**, dentro da barra, repõe a biblioteca predefinida nos Documentos; não elimina os ficheiros da biblioteca anterior.

### Scene LWO: localização dos objetos utilizados pela cena

Este caminho é independente de **Library**. Define onde são extraídos os ficheiros `.lwo` necessários aos objetos arrastados para a viewport.

Por exemplo, a biblioteca pode estar em `D:\Biblioteca` e os objetos utilizados num trabalho podem ser extraídos para `D:\Projetos\Interior\Objects`.

1. Clique em **Choose...**.
2. Selecione uma pasta existente do projeto.
3. Arraste os objetos da biblioteca para a cena.

O botão **X** repõe o comportamento **Alongside the library asset**: os ficheiros são extraídos junto dos assets da biblioteca. Esta alteração aplica-se às utilizações seguintes; não relocaliza os objetos já carregados.

Este campo não define o destino de **Save Object**, **Save Material** ou **Save Scene**. Esses comandos guardam na pasta ativa da hierarquia.

### Formatos utilizados

| Extensão | Conteúdo |
| --- | --- |
| `.3aobj` | Asset de objeto, com dados de objeto LightWave e eventual miniatura. |
| `.3amat` | Asset de material, com dados de superfície e eventual miniatura. |
| `.3ascene` | Asset de cena, com dados de cena e, quando disponíveis, o Content Directory e a miniatura. |
| `.lwo` | Objeto nativo extraído para utilização no Layout. |
| `.lws` | Cena nativa extraída para abertura ou importação. |
| `.slib` / `.srf` | Dados nativos de superfície utilizados na aplicação de materiais. |

A grelha reconhece os formatos de asset da biblioteca. Copiar um `.lwo`, `.lws` ou uma imagem para uma pasta não o converte automaticamente num asset; utilize os comandos **Save** apropriados.

Os ficheiros `.lwo` extraídos usam nomes curtos. Se existir um ficheiro diferente com o mesmo nome, o plugin pode acrescentar um sufixo como `-01` ou `-02`. Um ficheiro já extraído e idêntico pode ser reutilizado.

## 4. Hierarquia de pastas

### Selecionar e expandir

- Clique no **nome** da pasta para a selecionar e apresentar os seus conteúdos.
- Clique na **seta à esquerda** para abrir ou fechar os filhos dessa pasta.
- Mantenha **Ctrl** premido e clique na **seta** para expandir a pasta e todos os seus descendentes. Se o ramo estiver totalmente expandido, a mesma operação fecha-o.
- Se existirem descendentes fechados num ramo parcialmente aberto, **Ctrl + clique na seta** expande o ramo completo.

A operação recursiva fica limitada ao ramo escolhido. Selecionar o nome de uma pasta não deve, por si só, expandir a sua hierarquia.

Com a hierarquia focada, as teclas **Direita** e **Esquerda** abrem e fecham a pasta ativa.

### Conteúdo das pastas-mãe

Selecionar uma pasta apresenta também os assets existentes nas suas subpastas. Por exemplo, selecionar **Objects** permite consultar os objetos da categoria sem abrir cada pasta individualmente. O filtro de tipo continua a aplicar-se. Com **Favorites** ligado, a apresentação passa a usar os favoritos de toda a biblioteca.

### Seleção múltipla de pastas

| Gesto sobre os nomes | Resultado |
| --- | --- |
| Clique simples | Seleciona uma pasta. |
| **Ctrl + clique** | Acrescenta ou retira uma pasta da seleção. |
| **Shift + clique** | Seleciona um intervalo de pastas na ordem visível da hierarquia. |

Não confunda **Ctrl + clique no nome**, que altera a seleção, com **Ctrl + clique na seta**, que expande ou recolhe um ramo.

A seleção múltipla permite consultar conteúdos de várias pastas e mover pastas em conjunto. Os comandos de nomeação e eliminação de pasta atuam sobre a pasta ativa, não constituindo uma eliminação recursiva de todas as pastas selecionadas.

### Deslocamento e largura

Use a roda do rato e as barras horizontal e vertical para navegar. O desenho das barras acompanha o da área de assets. Para aumentar a largura da hierarquia, arraste o separador à sua direita; esse separador tem uma função diferente da barra de deslocamento horizontal.

## 5. Pesquisa

A barra **Search** encontra pastas e assets em toda a raiz da biblioteca, incluindo elementos dentro de pastas fechadas.

1. Escreva um nome completo, um prefixo, um sufixo ou outra parte do nome.
2. O plugin procura correspondências sem distinguir maiúsculas de minúsculas.
3. Ao encontrar uma pasta, abre o caminho necessário e seleciona-a.
4. Ao encontrar um asset, abre a pasta correspondente e seleciona a miniatura.

As correspondências exatas têm prioridade, seguindo-se os nomes que começam pelo texto introduzido e, depois, os que o contêm noutra posição. Se existirem várias correspondências, a barra inferior indica a quantidade; a navegação dirige-se à melhor correspondência encontrada. A pesquisa não apresenta uma grelha independente com todos os resultados.

Para tornar visível um resultado, a pesquisa pode mudar o filtro para **Show all** e desligar **Favorites**. O **X** limpa o texto, mas não repõe automaticamente a pasta anteriormente selecionada.

A primeira pesquisa numa biblioteca grande pode aguardar pela construção do índice de nomes.

## 6. Filtros, ordenação e favoritos

### Tipo de conteúdo

| Opção | Apresentação |
| --- | --- |
| **Show all** | Objetos, materiais e cenas. |
| **Objects** | Assets de objeto. |
| **Materials** | Assets de material. |
| **Scenes** | Assets de cena. |

O filtro atua na grelha e na hierarquia. As categorias principais reconhecidas, como **Objects**, **Materials** e **Scenes**, permitem organizar a biblioteca por tipo. Pastas com outros nomes são consideradas de acordo com o conteúdo encontrado.

### Sort

| Opção | Critério |
| --- | --- |
| **Name A-Z** | Nome por ordem alfabética crescente. |
| **Name Z-A** | Nome por ordem alfabética decrescente. |
| **First to last** | Data de criação do ficheiro de asset, dos mais antigos para os mais recentes. |
| **Last to first** | Data de criação do ficheiro de asset, dos mais recentes para os mais antigos. |
| **Largest first** | Tamanho do ficheiro de asset, do maior para o menor. |
| **Most used** | Contagem de utilizações registadas pelo plugin, das mais frequentes para as menos frequentes. |
| **Random** | Ordem aleatória. Uma atualização da coleção pode voltar a alterar a ordem. |
| **Last used** | Data da última utilização registada, das mais recentes para as mais antigas. |

**Largest first** mede o tamanho do ficheiro, não as dimensões físicas do objeto nem a sua quantidade de polígonos. As datas de criação podem mudar quando os ficheiros são copiados para outro disco. Os registos de utilização pertencem à biblioteca e não são um histórico global de todas as ações do Layout.

### Favorites

Clique na estrela no canto superior direito de uma miniatura para alternar o estado de favorito:

- **Cinzento:** asset não marcado.
- **Vermelho:** asset marcado como favorito.

Ative **Favorites** para mostrar os favoritos de toda a biblioteca, independentemente da pasta selecionada. O filtro de tipo continua a aplicar-se: escolha **Show all** para consultar favoritos de objetos, materiais e cenas em conjunto.

A marcação é guardada na biblioteca. Ao retirar a estrela a um asset enquanto **Favorites** está ligado, esse asset deixa de aparecer nessa vista.

## 7. Miniaturas e seleção de assets

### Tamanhos

| Opção | Dimensões da área da miniatura |
| --- | --- |
| **Small** | 135 × 135 píxeis |
| **Medium** | 280 × 280 píxeis |
| **Large** | 560 × 560 píxeis |

A imagem é ajustada à área da miniatura mantendo as proporções. Imagens não quadradas podem deixar espaço livre. Alterar o tamanho de apresentação não altera o objeto, o material ou a cena.

### Seleção

Clique numa miniatura para selecionar um asset. Use **Ctrl + clique** para uma seleção descontínua e **Shift + clique** para um intervalo na ordem apresentada.

A seleção utiliza uma borda azul `#307FFF`. A borda de passagem do cursor utiliza `#2FAEFF` e continua visível sobre assets selecionados.

A seleção múltipla serve para operações como copiar, mover e remover vários assets. O arrasto para a viewport utiliza o asset a partir do qual o gesto foi iniciado; não equivale à colocação em lote de todas as miniaturas selecionadas.

### Set Thumbnail...

1. Selecione o asset.
2. Clique em **Set Thumbnail...**, junto de **Manage...**, ou escolha **Set Thumbnail** no menu de contexto.
3. Escolha a imagem.

São aceites **PNG, JPG, JPEG e BMP**, até **16 MiB**, com dimensões até **8192 × 8192 píxeis**. A miniatura é guardada dentro do asset, pelo que não depende da permanência da imagem original no mesmo caminho.

O comando atua sobre o asset ativo. Não cria um render automático nem atribui imagens em lote. Sem uma imagem atribuída, o plugin pode apresentar uma representação geométrica simples do objeto ou uma indicação de ausência de pré-visualização.

## 8. Guardar conteúdos na biblioteca

### Save Object

1. Selecione a pasta de destino na hierarquia.
2. Selecione um ou mais objetos no Layout.
3. Clique em **Save Object**.
4. Consulte a barra inferior para confirmar o resultado.

Cada objeto selecionado é guardado como um asset separado, usando o nome do item. Quando já existe um asset com esse nome, é usado um nome disponível, evitando substituí-lo diretamente.

O plugin tenta guardar uma cópia do objeto através do Layout. Se essa exportação falhar, pode recorrer à geometria transformada do fotograma atual. Em determinadas situações, pode propor utilizar o ficheiro original já guardado; essa alternativa não inclui alterações ainda não guardadas e requer confirmação.

**Save Object** não substitui **Save Scene**: para reutilizar uma composição, animação ou conjunto de elementos com informação de cena, utilize um asset de cena.

### Save Material

1. Selecione a pasta de destino.
2. Abra o **Surface Editor**.
3. Selecione a superfície pretendida.
4. Clique em **Save Material**.

O plugin guarda os dados completos da superfície, incluindo os nós do material, com o nome da superfície. É guardada a superfície ativa, não todas as superfícies do objeto.

Um material pode continuar a referenciar imagens ou outros recursos externos. Guardar o asset não garante que essas dependências sejam copiadas para dentro dele.

### Save Scene

1. Prepare a cena no Layout.
2. Selecione a pasta de destino na biblioteca.
3. Clique em **Save Scene**.
4. Atribua uma miniatura para a identificar facilmente.

É guardada uma cópia da cena, juntamente com o Content Directory disponível no momento da gravação. **Os objetos e as texturas permanecem ligados aos ficheiros do projeto.** O asset de cena não constitui, por si só, um pacote autónomo com todas as dependências.

## 9. Colocar objetos na cena

### Arrastar e soltar

1. Escolha a representação de arrasto.
2. Prima o botão esquerdo sobre uma miniatura de objeto.
3. Arraste para uma viewport 3D do Layout.
4. Ajuste a posição, a rotação ou a escala, se necessário.
5. Solte o botão para carregar e colocar o objeto.

Durante o arrasto é apresentada uma representação de pré-visualização. O objeto é carregado quando a operação é confirmada. Prima **Esc**, antes de confirmar, para cancelar.

A vista deve ser uma viewport 3D válida; vistas UV e esquemáticas não são destinos de colocação.

### Modos de representação

| Modo | Utilização |
| --- | --- |
| **Bounding Box** | Mostra uma caixa com as proporções do objeto. É a opção mais económica para cenas exigentes. |
| **Wireframe** | Mostra a geometria de pré-visualização em linhas. |
| **Shaded Solid** | Mostra uma representação sólida sombreada. É a opção inicial. |

Estas opções alteram a pré-visualização durante o gesto, não a geometria final carregada. A representação sombreada é otimizada e não deve ser confundida com um render completo do objeto e dos seus materiais.

### Snap to mesh

Com **Snap to mesh** ligado, o plugin procura a geometria sob o cursor e utiliza o ponto de interseção para a colocação. O volume de uma Bounding Box não deve ser interpretado como a superfície final de contacto.

Em superfícies horizontais, como pisos e tampos de mesas, é preservada a orientação original do objeto. Em superfícies laterais ou inclinadas, é utilizada a direção frontal local do asset para calcular o alinhamento com a normal, com a convenção frontal invertida adotada pelo plugin.

O posicionamento depende da origem e do pivot do objeto. Não é um sistema de simulação física: não garante que toda a base do objeto assente na superfície nem impede todas as interpenetrações. Prepare a origem do objeto no Modeler de acordo com o ponto de apoio pretendido.

### Colocação no plano e Grid snap

Sem um contacto de malha, ou com **Snap to mesh** desligado, o objeto é colocado no plano de referência da vista.

**Grid snap** arredonda essa posição ao passo da grelha. Não força a deslocação de um ponto já encontrado na malha para outra posição da grelha.

### Rodar durante o arrasto

Mantenha o botão esquerdo premido, prima **Shift** e mova o rato horizontalmente. O objeto roda em **Heading**. A barra inferior apresenta o valor da rotação.

Ao libertar **Shift**, o cursor regressa à posição onde começou o ajuste e pode continuar a escolher o local de colocação.

### Alterar a escala durante o arrasto

Mantenha o botão esquerdo premido, prima **Ctrl** e mova o rato:

- Para a **direita**, aumenta a escala.
- Para a **esquerda**, reduz a escala.

A alteração é uniforme nos três eixos. A barra inferior apresenta a percentagem. Ao libertar **Ctrl**, o cursor regressa ao ponto inicial do ajuste e retoma a colocação. Estes são gestos de movimento do rato, não combinações com as teclas de seta.

### Duplo clique: origem da cena

Um duplo clique com o botão esquerdo num asset de objeto adiciona-o com referência à origem global **(0, 0, 0)**. A geometria pode continuar a ter um desfasamento relativamente à origem, consoante a forma como foi construída.

O caminho **Scene LWO** é destinado ao fluxo de arrasto. No fluxo de duplo clique, a extração inicial do objeto é feita junto do asset da biblioteca.

## 10. Substituir objetos

1. Selecione **exatamente um objeto** no Layout.
2. Na biblioteca, clique com o botão direito no objeto pretendido e escolha **Replace Object**.
3. Confirme em **Yes** ou cancele em **No**.

Também pode executar a operação com **duplo clique no botão central do rato** sobre o asset de objeto.

A confirmação apresenta a pergunta: **Are you sure you want to replace the selected object?**

A operação utiliza a substituição de objeto do Layout, atuando sobre o item selecionado em vez de criar uma colocação independente. Depois de substituir, confirme o resultado, sobretudo quando os objetos possuem camadas, pivots ou estruturas diferentes. Materiais e cenas não são substitutos de objeto neste comando.

## 11. Aplicar e restaurar materiais

### Arrastar um material para uma superfície

1. Identifique a superfície de destino na viewport.
2. Arraste a miniatura do material sobre um polígono dessa superfície.
3. Solte o botão do rato.
4. Confirme a mensagem de aplicação na barra inferior.

O plugin identifica o objeto e a superfície do polígono sob o cursor. A aplicação substitui os dados **da superfície inteira**: todos os polígonos que utilizem essa superfície podem ser afetados. Não se trata de pintura limitada à zona onde o rato foi largado.

O material é aplicado **ao soltar o botão**. Qualquer indicação de arrasto não significa que a superfície já foi alterada. **Esc** cancela o arrasto antes da confirmação.

### Aplicar através do Surface Editor

1. Abra o **Surface Editor**.
2. Selecione a superfície do objeto que pretende alterar.
3. Faça duplo clique com o botão esquerdo no material da biblioteca.

Este método é útil para escolher uma superfície de forma explícita, mesmo quando é difícil atingi-la na viewport.

### Materiais nativos e Octane

O plugin guarda e copia dados de superfície, incluindo nós específicos do renderizador. Para utilizar um material Octane, é necessário ter os componentes Octane correspondentes disponíveis no LightWave e utilizar uma configuração de renderização compatível.

O plugin não converte automaticamente materiais Octane em materiais nativos, nem o inverso. Também não deve ser considerado um validador automático do renderizador ativo. Texturas, nós de terceiros e outros recursos exigidos pelo material devem estar disponíveis.

### Restore last material

Antes de aplicar um material, o plugin guarda uma cópia da superfície de destino. Clique em **Restore last material** para recuperar essa cópia.

Esta função recupera a última alteração de material guardada pelo plugin; não é um histórico ilimitado de Undo. Depende de o objeto e a superfície de destino continuarem disponíveis e identificáveis.

Depois de aceitar uma alteração, guarde o objeto no Layout para a conservar no ficheiro nativo. Guardar apenas a cena não deve ser tomado como substituto da gravação dos dados de superfície do objeto.

## 12. Abrir e adicionar cenas

Arraste um asset de cena para uma viewport. Ao soltar, escolha:

| Opção | Resultado |
| --- | --- |
| **Open Scene** | Abre a cena da biblioteca em substituição da cena atual. |
| **Add to Scene** | Importa conteúdos para a cena que já está aberta. |
| **Cancel** | Cancela a operação. |

### Open Scene e Content Directory

Guarde o trabalho atual antes de abrir outra cena. Se o asset tiver um Content Directory registado e este for diferente do caminho ativo, surge a pergunta **Change Content Directory?**.

- **Yes:** muda o Content Directory para o caminho registado antes de abrir a cena.
- **No:** mantém o Content Directory atual.

A escolha influencia a resolução de caminhos relativos de objetos, imagens e outros recursos. Se escolher **Yes** e a pasta registada não existir, é necessário recuperar ou disponibilizar esse caminho. Assets antigos sem essa informação não permitem apresentar a mesma pergunta com base num caminho guardado.

### Add to Scene

Ao escolher **Add to Scene**, surge uma janela com:

| Opção | Estado inicial | Efeito quando ligada |
| --- | --- | --- |
| **Import Cameras** | Desligada | Inclui as câmaras da cena de origem. |
| **Import Lights** | Desligada | Inclui as luzes da cena de origem. |

Confirme para importar ou cancele para manter a cena atual sem essa importação. Esta operação adiciona conteúdos; não deve ser usada como garantia de substituição de todas as definições globais da cena atual.

A pergunta de mudança do Content Directory descrita acima pertence ao fluxo **Open Scene**. Na importação, confirme que os caminhos necessários ao conteúdo de origem continuam acessíveis.

## 13. Gestão de assets e pastas

### Menu de contexto dos assets

Clique com o botão direito numa miniatura.

| Comando | Função |
| --- | --- |
| **Rename** | Muda o nome do asset ativo, preservando a sua extensão. |
| **Set Thumbnail** | Escolhe a imagem do asset ativo. |
| **Delete** | Elimina o asset ativo após confirmação. |
| **Remove selected** | Elimina os assets selecionados após confirmação. |
| **Send to** | Move os assets selecionados para uma pasta da biblioteca. |
| **Copy to** | Copia os assets selecionados para outra pasta da biblioteca. |
| **Replace Object** | Substitui o objeto selecionado no Layout; disponível para assets de objeto. |
| **Open Location** | Abre no Explorador do Windows a pasta que contém o asset. |

**Send to** e **Copy to** apresentam destinos da hierarquia. **Open Location** abre a localização do asset na biblioteca, não necessariamente a pasta do objeto original de onde ele foi criado.

### Arrastar assets para uma pasta

Selecione um ou vários assets e arraste-os para uma pasta da hierarquia. Ao soltar, escolha **Move**, **Copy** ou **Cancel**.

**Move** altera a localização dos ficheiros. **Copy** conserva os originais e cria cópias. Se houver conflitos de nomes ou um destino inválido, alguns elementos podem ser ignorados; a barra inferior indica quantos foram processados e ignorados.

### Menu de contexto das pastas

| Comando | Função |
| --- | --- |
| **New Folder** | Cria uma subpasta dentro da pasta ativa. |
| **Rename** | Altera o nome da pasta ativa. |
| **Delete** | Elimina a pasta ativa se estiver vazia, após confirmação. |
| **Open Location** | Abre a pasta no Explorador do Windows. |

Para mover uma pasta, arraste o seu nome para outra pasta da hierarquia. É possível mover pastas selecionadas em conjunto. Uma pasta não pode ser movida para dentro de si própria ou de um dos seus descendentes. A raiz da biblioteca não é uma pasta de trabalho que possa ser movida ou eliminada através destes comandos.

### Manage...

| Comando | Utilização |
| --- | --- |
| **Rename Folder** | Renomear a pasta ativa. |
| **Move Folder...** | Escolher outro destino para a pasta ativa, dentro da biblioteca. |
| **Delete Empty Folder** | Eliminar a pasta ativa, apenas se estiver vazia. |
| **Rename Asset** | Renomear o asset ativo. |
| **Move Asset...** | Mover o asset ativo para outra pasta da biblioteca. |
| **Remove Sel Assets** | Acesso à remoção do asset ativo. Para remover vários de uma só vez, utilize **Remove selected** no menu de contexto ou **Delete** com a grelha focada. |

### Introdução de nomes

As caixas de criação e alteração de nomes recebem foco automaticamente para permitir escrever sem selecionar primeiro o campo com o rato.

- **Enter:** aceita o texto e fecha a janela, executando a operação se o nome for válido.
- **Esc:** cancela e fecha a janela.

São aplicadas as restrições de nomes de ficheiro do Windows. Nomes vazios, caracteres reservados e conflitos com ficheiros ou pastas existentes podem impedir a operação.

### Eliminação e seleção seguinte

A eliminação é confirmada antes de apagar. Os ficheiros são removidos diretamente; não deve contar com a Reciclagem nem com o Undo do Layout para recuperar assets eliminados.

Depois de remover um asset, a seleção passa para um asset adjacente disponível. Depois de remover uma pasta vazia, é selecionada uma pasta irmã adjacente; se não existir outra, é selecionada a pasta-mãe. O estado de expansão dos restantes ramos é preservado.

## 14. Integração com 3A_Scene List

Se estiver selecionada **uma única pasta reconhecida pelo 3A_Scene List**, os objetos adicionados podem ser colocados dentro dessa pasta, mantendo a posição de colocação na cena.

1. Selecione a pasta pretendida no **3A_Scene List**.
2. Arraste um objeto do Content Library para o ponto desejado na viewport.
3. O objeto entra na pasta selecionada, preservando a colocação global.

Esta regra não se aplica a um objeto normal apenas por estar selecionado, nem a qualquer Null sem a identificação de pasta do Scene List.

Na operação **Add to Scene**, os novos elementos de topo podem também ser associados à pasta selecionada. A hierarquia interna dos conteúdos importados é preservada: os filhos não são todos reparentados diretamente para a pasta.

## 15. Cache e desempenho

O plugin reutiliza miniaturas em memória e mantém uma cache local em disco. O objetivo é reduzir a descodificação repetida das mesmas imagens durante a navegação e entre sessões.

As entradas da cache são verificadas face ao caminho, tamanho e data de alteração do asset. Uma imagem modificada pode, por isso, voltar a ser carregada. A cache é gerida automaticamente e pode descartar entradas antigas quando cresce.

O carregamento de miniaturas é feito em segundo plano, dando prioridade ao conteúdo visível. Ainda assim, a leitura inicial de uma biblioteca, a extração de objetos e a avaliação de uma cena pelo Layout têm custos reais.

Para trabalhar com cenas grandes:

1. Escolha **Bounding Box** quando não precisar de ver a forma detalhada durante o arrasto.
2. Use **Snap to mesh** quando for necessário colocar sobre geometria; desligue-o quando bastar o plano de referência.
3. Mantenha a biblioteca e o projeto num disco local com boa velocidade de leitura.
4. Evite atualizar repetidamente a biblioteca enquanto decorre uma operação de carregamento.
5. Aguarde a conclusão indicada na barra inferior antes de iniciar outra operação dependente.

A cache de miniaturas não elimina o tempo necessário para o LightWave carregar geometria, resolver texturas ou avaliar a cena. Não existe garantia de um tempo constante para cenas de qualquer dimensão.

## 16. Referência de atalhos

**LMB** = botão esquerdo; **RMB** = botão direito; **MMB** = botão central.

| Contexto | Gesto ou tecla | Ação |
| --- | --- | --- |
| Nome de pasta | LMB | Selecionar sem expandir o ramo. |
| Seta de pasta | LMB | Abrir ou fechar individualmente. |
| Seta de pasta | Ctrl + LMB | Expandir ou recolher o ramo e os seus descendentes. |
| Nomes de pastas | Ctrl + LMB | Seleção descontínua. |
| Nomes de pastas | Shift + LMB | Seleção de intervalo visível. |
| Hierarquia focada | Direita / Esquerda | Abrir / fechar a pasta ativa. |
| Miniaturas | LMB | Selecionar um asset. |
| Miniaturas | Ctrl + LMB | Acrescentar ou retirar da seleção. |
| Miniaturas | Shift + LMB | Selecionar um intervalo. |
| Objeto | Duplo LMB | Adicionar com referência à origem global. |
| Material | Duplo LMB | Aplicar à superfície selecionada no Surface Editor. |
| Objeto | Duplo MMB | Pedir substituição do objeto selecionado no Layout. |
| Asset ou pasta | RMB | Abrir o menu de contexto. |
| Objeto em arrasto | Shift + movimento horizontal | Ajustar Heading. |
| Objeto em arrasto | Ctrl + movimento horizontal | Ajustar a escala uniforme. |
| Arrasto | Esc | Cancelar antes da confirmação. |
| Grelha focada | Delete | Pedir eliminação dos assets selecionados. |
| Hierarquia focada | Delete | Pedir eliminação da pasta ativa, se estiver vazia. |
| Caixa de nome | Enter | Aceitar e fechar. |
| Caixa de nome | Esc | Cancelar e fechar. |
| Pesquisa | X | Limpar o texto da pesquisa. |

## 17. Exemplos de utilização

### Criar uma coleção de mobiliário

1. Crie `Objects` e uma subpasta `Mobiliário`.
2. Selecione os objetos no Layout e use **Save Object**.
3. Atribua uma miniatura a cada asset.
4. Marque como favoritos os elementos mais utilizados.
5. Escolha uma pasta do projeto em **Scene LWO** antes de colocar os objetos por arrasto.

### Aplicar diferentes acabamentos

1. Guarde as superfícies com **Save Material**, numa pasta `Materials`.
2. Selecione uma superfície no Surface Editor.
3. Faça duplo clique no material pretendido.
4. Use **Restore last material** se quiser regressar ao estado anterior guardado.
5. Guarde o objeto quando aceitar o acabamento.

### Reutilizar uma composição

1. Prepare uma cena com os elementos pretendidos.
2. Guarde-a com **Save Scene**.
3. Abra a cena de destino.
4. Arraste o asset e escolha **Add to Scene**.
5. Ligue **Import Cameras** ou **Import Lights** apenas se pretender importar esses elementos.

## 18. Resolução de problemas

| Sintoma ou mensagem | Verificação e ação |
| --- | --- |
| Biblioteca vazia | Confirme **Library**, a pasta selecionada, o filtro de tipo e **Favorites**. Utilize **Refresh** após alterações externas. |
| Um ficheiro `.lwo` não aparece na grelha | O ficheiro nativo não é automaticamente um asset. Carregue-o no Layout e utilize **Save Object**. |
| A pesquisa ainda não encontra um elemento novo | Atualize a biblioteca e aguarde a indexação dos nomes. |
| Uma miniatura não aparece | Atribua uma imagem com **Set Thumbnail...** e confirme formato, dimensões e tamanho do ficheiro. |
| **No mesh hit. Drop the material directly on a polygon mesh.** | Solte sobre uma superfície poligonal visível numa viewport 3D. Em alternativa, selecione a superfície no Surface Editor e aplique por duplo clique. |
| Material aplicado a uma área maior do que a esperada | A operação substitui a superfície inteira. Verifique que polígonos partilham essa superfície. |
| Material Octane sem o aspeto esperado | Confirme os componentes Octane, os nós, o renderizador e os caminhos das texturas. Não existe conversão automática entre renderizadores. |
| **Restore last material** não recupera o material | Confirme que existe uma aplicação anterior guardada e que o objeto e a superfície ainda existem. |
| Objeto colocado acima ou abaixo do apoio | Verifique origem e pivot no Modeler. O snap não calcula automaticamente a base física do objeto. |
| Arrasto lento | Experimente **Bounding Box**, avalie a necessidade de snap e confirme os tempos de carregamento da geometria e de avaliação da cena. |
| Não é possível guardar ou mover | Confirme permissões de escrita, existência da pasta e conflitos de nomes. |
| Não é possível eliminar uma pasta | A pasta tem de estar vazia. Verifique também ficheiros nativos extraídos e ficheiros não apresentados como assets. |
| **Replace Object** não executa | Selecione exatamente um objeto no Layout e utilize um asset de objeto. |
| Cena com objetos ou texturas em falta | Confirme o Content Directory e a disponibilidade dos ficheiros externos referenciados. |
| Uma cópia ou transferência ignora elementos | Verifique conflitos de nomes, origem e destino. Consulte a contagem na barra inferior. |

Se o Layout fechar inesperadamente, anote a operação, o asset utilizado e a configuração do LightWave e do renderizador. Preserve uma cópia do projeto e os registos de diagnóstico disponíveis antes de repetir o teste.

As preferências, a cache e os registos locais ficam em `%LOCALAPPDATA%\3A_Content Library`. Entre os ficheiros de diagnóstico podem encontrar-se `startup.log`, relativo à abertura do plugin, e `material-drop.log`, relativo à aplicação de materiais por arrasto. Estes registos ajudam a identificar a etapa em que ocorreu um problema; não substituem os ficheiros do projeto.

## 19. Cópias de segurança e transporte

Para preservar a biblioteca, copie a pasta definida em **Library**, incluindo os ficheiros ocultos. O ficheiro `.3a-library-index` guarda favoritos e registos de utilização associados aos caminhos relativos dos assets.

Para transportar um projeto, preserve também:

- Os ficheiros `.lwo` efetivamente utilizados pela cena, incluindo os extraídos para **Scene LWO**.
- As cenas nativas e os seus Content Directories.
- Imagens, texturas e restantes recursos externos.
- Os plugins e nós exigidos pelos materiais e objetos.

Não elimine ficheiros nativos extraídos apenas porque o asset continua na biblioteca: uma cena guardada pode estar a referenciar esses ficheiros. A cache de miniaturas é regenerável, mas não substitui os assets nem os ficheiros do projeto.

---

Este manual descreve as funcionalidades do **3A_Content Library**. Os nomes apresentados em inglês correspondem aos comandos da interface.
