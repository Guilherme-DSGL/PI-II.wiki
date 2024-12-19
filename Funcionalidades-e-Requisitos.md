## 📜 Funcionalidades

### 1. **Buscar insights sobre questões específicas**
- **Objetivo:** O bot deve ser capaz de fornecer insights e dicas sobre questões específicas da OBI.
- **Processo:**
  - O usuário envia um **link de uma questão** por meio do comando slash (`/`) no Discord.
  - O bot localiza a questão correspondente na base de dados (arquivo CSV).
  - O bot faz uma consulta à **API Gemini**, que retorna **insights** e **dicas** sobre como resolver a questão.

### 2. **Buscar questões por tema**
- **Objetivo:** O bot deve permitir a busca por questões relacionadas a um tema específico.
- **Processo:**
  - O usuário envia um **tema** via comando slash (`/`).
  - O bot consulta a base de dados (arquivo CSV) e retorna uma lista de questões relacionadas ao tema especificado.

---

## 📋 Requisitos do Projeto

1. **Base de dados CSV:**
   - O sistema deve ser capaz de carregar e processar um arquivo CSV contendo questões da OBI.

2. **Integração com API Gemini:**
   - O bot deve ser capaz de enviar dados sobre uma questão para a API Gemini e receber dicas e insights sobre a resolução da questão.

3. **Comando para buscar insights sobre questões:**  
   - O usuário deve enviar um **link de uma questão** do site da OBI para o bot.
   - O bot deve buscar a questão correspondente na base de dados e consultar a **API Gemini** para retornar dicas e insights sobre a questão.

4. **Comando para buscar questões por tema:**  
   - O bot deve permitir que o usuário envie um **tema** e retorne uma lista de questões relacionadas a esse tema a partir dos dados armazenados no arquivo CSV.