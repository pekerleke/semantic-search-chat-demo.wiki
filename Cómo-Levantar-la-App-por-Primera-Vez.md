## Requisitos

- **Node.js**
- **Docker**
- **OpenAI api key**


## Pasos
1. **Crear .env y setear api key** > 
   Se debe reemplazar `tu-api-key` por una api key valida de openAI en un archivo `.env` dentro de la carpeta `/server`
   ```bash
   OPENAI_API_KEY=tu-api-key
   WEAVIATE_HOST=http://localhost:8090

2. **Instalar dependencias (back y front)**
   ```bash
   npm run install:all

3. **Levantar la base weaviate y weaviate-console(GUI)**
   ```bash
   docker-compose up -d

4. **Levantar servidor, cliente y seed de la base de datos la primera vez**
   ```bash
   npm run start

6. **Localhost**
Si todo salio bien ya deberias tener el chat corriendo en
   ```bash
   http://localhost:3000/
