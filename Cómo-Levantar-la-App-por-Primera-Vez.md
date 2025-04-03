## Requisitos

- **Node.js**
- **Docker**


## Pasos
1. **Instalar dependencias (back y front)**
   ```bash
   npm run install:all

2. **Levantar la base weaviate y weaviate-console(GUI)**
   ```bash
   docker-compose up -d

3. **Crear embeddings y cargar la base**
   ```bash
   cd server && npm run load

4. **Iniciar la aplicación**
   ```bash
   cd .. && npm start

5. **Localhost**
Si todo salio bien ya deberias tener el chat corriendo en
   ```bash
   http://localhost:3000/
