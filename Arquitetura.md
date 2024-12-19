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