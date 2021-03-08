Welcome to the nodejs-projeto-barber wiki!
## Inicializando Projeto
Inicializa um projeto utilizando o yarn
``yarn init -y``

`yarn add <nome do pacote>` adiciona qualquer tipo de pacote. Desse modo o código abaixo adiciona o express. O express é um dos pacotes mais conhecidos do node segundo o site da [Mozzilla](https://developer.mozilla.org/pt-BR/docs/Learn/Server-side/Express_Nodejs/Introduction), e trabalha com as requisições web.
* Gerenciar requisições de diferentes verbos HTTP em diferentes URLs.
* Integrar "view engines" para inserir dados nos templates.
* Definir as configurações comuns da aplicação web, como a porta a ser usada para conexão e a localização dos modelos que são usados para renderizar a resposta.
* Adicionar novos processos de requisição por meio de "middleware" em qualquer ponto da "fila" de requisições.

``yarn add express``

O TypeScript é um pacote bastante importante. Ele permite, dentro do código javascript, obrigar a trabalhar com tipagem semelhante ao C# e Java. A pesar de não exatamente a mesma coisa, isso permite uma melhor organização do código, bem como trabalhar com Padrões de Projeto. Além disso ele reconhece os pacotes instalados e permite ver as propriedades e metodos públicos.

``yarn add typescript -D``

O comando abaixo gera o arquivo de configuração do typescript

``yarn tsc --init``

Nem sempre o type script reconhecerá os pacotes existentes desse modo é preciso utilizar o comando yarn add @types/<nome-do-pacote>

``yarn add @types/express -D``
