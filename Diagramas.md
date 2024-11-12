## Diagrama de Classes
![Captura de tela 2024-11-12 060708](https://github.com/user-attachments/assets/f8e9b7ed-e0dd-4c9e-a07a-6b2f4e9f2995)

## Caso de Uso do Aplicativo:

### Fluxo Principal

1. **Abrir o Aplicativo**: O usuário abre o aplicativo.

2. **Visualizar a Biografia de Alexey**:
   - O usuário seleciona a opção de visualizar a biografia de Alexey.
   - O sistema acessa a classe `BiografiaAlexey` e exibe os detalhes, como `Imagem`, `Texto`, `Título` e `Categoria`.
   - O método `exibirConteudo()` da classe `BiografiaAlexey` é chamado para renderizar o conteúdo na tela.
   - Caso o usuário queira navegar entre as seções da biografia, o método `navegacao()` permite essa interação.

3. **Visualizar Trabalhos de Alexey**:
   - O usuário navega para a seção "Trabalhos" no aplicativo.
   - O sistema exibe a lista de trabalhos, com os atributos `Imagem`, `Texto` e `Título`, armazenados na classe `Trabalhos`.
   - O método `exibirConteudo()` é chamado para mostrar detalhes de cada trabalho.
   - O método `navegacao()` possibilita a navegação entre diferentes trabalhos.

4. **Visualizar Jogos Feitos por Alexey**:
   - O usuário acessa a seção "Jogos Feitos".
   - O sistema exibe a lista de jogos, com informações como `Título`, `Descrição`, `Imagem` e `VideoUrl` da classe `JogosFeitos`.
   - O método `exibirConteudo()` é usado para mostrar detalhes de cada jogo, enquanto o `navegacao()` permite a navegação entre os jogos.
   - Caso o usuário queira ver um vídeo demonstrativo do jogo, o aplicativo acessa o `VideoUrl` e exibe o conteúdo.

5. **Exibir Imagens**:
   - Em todas as seções (`JogosFeitos`, `BiografiaAlexey`, `Trabalhos`), o sistema pode utilizar a classe `Imagem` para exibir as imagens associadas.
   - O método `exibirConteudo()` da classe `Imagem` é chamado para renderizar as imagens na tela, conforme as associações definidas no diagrama (por exemplo, `Mostra` para jogos e `Apresenta` para a biografia).
