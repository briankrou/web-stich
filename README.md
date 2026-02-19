web-stich/
├── app/                  # Vistas (React Components)
├── components/           # Componentes reutilizables
├── lib/                  # Lógica de negocio y servicios
├── prisma/               # Esquemas de base de datos
└── public/               # Archivos estáticos
```

## Tecnologías Utilizadas
- **Next.js**: Framework de React para producción.
- **MySQL**: Base de datos relacional.
- **Prisma**: ORM para la interacción con la base de datos.
- **TypeScript**: Tipado estático para JavaScript.
- **Tailwind CSS**: Framework de estilos.

## Instalación
1. Clona el repositorio:
   ```bash
   git clone <repository-url>
   cd web-stich
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Configura las variables de entorno:
   ```bash
   cp .env.example .env
   ```
   Edita el archivo `.env` con tus credenciales de MySQL.

4. Ejecuta el servidor de desarrollo:
   ```bash
   npm run dev
   