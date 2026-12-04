# Postman — GatoFlix Admin do Catálogo

Collection e environment sincronizados com o Postman (formato YAML v3) para testar localmente a API **Admin do Catálogo GatoFlix**.

## Estrutura

```text
postman/
├── collections/
│   └── GatoFlix — Admin do Catálogo/
│       ├── Categories/
│       ├── Genres/
│       ├── Cast Members/
│       ├── Videos/
│       └── Docs/
├── environments/
│   └── GatoFlix — Local (Development).environment.yaml
└── README.md
```

## Como usar localmente

1. No Postman, sincronize/importe o workspace local e selecione o environment **GatoFlix — Local (Development)** no canto superior direito.
2. Suba o MySQL e o RabbitMQ e inicie a aplicação em `admin-do-catalogo-gatoflix`:
   ```bash
   cd ../admin-do-catalogo-gatoflix
   docker compose up -d
   AMQP_ENABLED=true ./gradlew :infrastructure:bootRun --args='--spring.profiles.active=development'
   ```
3. Ordem recomendada de execução (os scripts salvam os IDs automaticamente no environment):
   - **Categories → Create Category** (salva `{{category_id}}`)
   - **Genres → Create Genre (without categories)** ou **Create Genre (with categories)** (salva `{{genre_id}}`)
   - **Cast Members → Create Cast Member (Actor/Director)** (salva `{{cast_member_id}}`)
   - **Videos → Create Video (partial JSON)** ou **Create Video (with medias)** (salva `{{video_id}}`)
   - **Videos → Upload Media (VIDEO / BANNER / THUMBNAIL)** — selecione um arquivo em `media_file` para testar o upload (o upload de `VIDEO` dispara o evento `video.created` no RabbitMQ em `http://localhost:15672`).
   - **Videos → Get Media (BANNER / THUMBNAIL / VIDEO)** — imagens retornam com `Content-Disposition: inline`, podendo ser visualizadas diretamente na aba **Preview** do Postman ou no navegador.
4. **Docs → OpenAPI JSON** consulta `http://localhost:8080/api/v3/api-docs` (Swagger UI em `http://localhost:8080/api/swagger-ui.html`).
