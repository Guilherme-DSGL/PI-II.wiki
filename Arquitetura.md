## 🏗️ Arquitetura

A aplicação seguirá o padrão **MVC** (Model-View-Controller) com o objetivo de separar as responsabilidades do sistema e facilitar a manutenção.

![Arquitetura](https://github.com/Guilherme-DSGL/PI-II/blob/main/doc/arquitetura.png)

### **Camada de View/Interface:**
- Responsável pela interação com o usuário através de comandos e respostas no Discord.
- Implementada utilizando a biblioteca [discord.js](https://discord.js.org/), que fornece as ferramentas necessárias para criar e gerenciar as interações do usuário no Discord.

### **Camada de Controller:**
- Contém a lógica de negócios para processar os comandos do usuário.
- Utiliza [discord.js](https://discord.js.org/) para integrar a interação do usuário com a lógica de execução do bot.

### **Camada de Model:**
- Gerencia a lógica de dados e interage diretamente com a base de dados (neste caso, um arquivo CSV).
- Utiliza a biblioteca **csv-parser** para realizar a leitura e o processamento dos dados contidos no arquivo CSV, que armazena as questões e informações relacionadas à OBI.

### **Camada de Serviços:**
- Responsável por interagir com serviços externos, como a **API Gemini**, para buscar insights relacionados às questões da OBI.
- Utiliza a biblioteca **[google/generative-ai](https://ai.google.dev/)** para realizar chamadas à API e obter sugestões de resolução de questões.

### **Base de Dados:**
- O sistema armazena as questões e informações relacionadas à OBI em um arquivo **CSV**, que é processado e manipulado pelas camadas do modelo e controller.

---


## 🛠️ Tecnologias e bibliotecas que irão ser utilizadas

- **[![Discord.js](https://img.icons8.com/color/20/discord-logo.png) Discord.js](https://discord.js.org/):** Biblioteca Node.js para criar bots no Discord.  
- **[![Node.js](https://img.icons8.com/fluency/20/node-js.png) Node.js](https://nodejs.org/):** Ambiente de execução JavaScript no lado do servidor.  
- **[![CSV](https://img.icons8.com/ios/20/ffffff/csv.png) csv-parser](https://www.npmjs.com/package/csv-parser):** Biblioteca para ler e processar arquivos CSV, utilizada para acessar dados das questões da OBI.  
- **[![Generative AI](https://img.icons8.com/fluency/20/artificial-intelligence.png) generative-ai](https://ai.google.dev/):** Biblioteca para integração com a API Gemini, utilizada para gerar insights sobre as questões da OBI.