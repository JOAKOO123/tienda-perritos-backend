# Tienda Perritos - Backend

API REST desarrollada con Node.js y Express para la gestión de productos de una tienda de mascotas. Desplegada en AWS EKS con pipeline CI/CD automatizado.

## Tecnologías
- Node.js + Express
- MySQL (Amazon RDS)
- Docker
- Kubernetes (AWS EKS)
- GitHub Actions (CI/CD)

## Arquitectura
- **ECR:** Almacenamiento de imágenes Docker
- **EKS:** Orquestación de contenedores
- **RDS MySQL:** Base de datos relacional
- **HPA:** Autoscaling horizontal basado en CPU (umbral 50%)

## Endpoints
- `GET /api/productos` — Listar productos
- `GET /api/productos/:id` — Obtener producto
- `POST /api/productos` — Crear producto
- `PUT /api/productos/:id` — Actualizar producto
- `DELETE /api/productos/:id` — Eliminar producto
- `GET /api/health` — Estado del servicio

## Variables de entorno
Las credenciales se gestionan mediante Kubernetes Secrets:
- `DB_HOST` — Host de RDS
- `DB_USER` — Usuario de base de datos
- `DB_PASSWORD` — Contraseña
- `DB_NAME` — Nombre de la base de datos
- `DB_PORT` — Puerto MySQL (3306)

## CI/CD
El pipeline se activa automáticamente al hacer push a la rama `deploy`:
1. Build de imagen Docker
2. Push a Amazon ECR
3. Rollout en EKS

## Manifiestos Kubernetes
Los archivos se encuentran en la carpeta `k8s/`:
- `namespace.yaml` — Namespace tienda
- `backend-deployment.yaml` — Deployment del backend
- `backend-service.yaml` — Service ClusterIP interno
- `backend-hpa.yaml` — HorizontalPodAutoscaler
- `frontend-deployment.yaml` — Deployment del frontend
- `frontend-service.yaml` — Service LoadBalancer público

## Cómo usar
1. Configurar secrets AWS en GitHub
2. Hacer push a rama `deploy`
3. El pipeline despliega automáticamente en EKS