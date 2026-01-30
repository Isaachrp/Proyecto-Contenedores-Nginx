# Portafolio Web Contenerizado con Docker

## Autor
- **Nombre:** Isaac Hakim Ríos Pacheco  
- **Carrera:** Ingeniería en Sistemas Computacionales  
- **Materia:** Contenedores con Docker  
- **Fecha:** 29/01/2026  

---

## Descripción del Proyecto

Este proyecto consiste en el desarrollo de un portafolio web personal desplegado en un entorno contenerizado utilizando Docker. El sistema simula un ambiente de producción real mediante el uso de múltiples contenedores NGINX que trabajan de forma independiente pero coordinada, permitiendo una correcta separación de responsabilidades.

El portafolio incluye un frontend con información personal y profesional, una API mock basada en archivos JSON que simula servicios REST, y un panel de administración que permite visualizar el estado del sistema y documentar el uso de comandos Docker. Cada servicio se ejecuta en su propio contenedor y se expone a través de diferentes puertos.

Este proyecto es útil para demostrar el dominio de conceptos fundamentales de Docker como la gestión de contenedores, el uso de volúmenes para persistencia de datos, el mapeo de puertos y la correcta documentación de una arquitectura contenerizada aplicada a un caso práctico.

---

## Arquitectura

El sistema está compuesto por tres contenedores NGINX que trabajan de forma independiente:

1. **portafolio-frontend (Puerto 8080):**  
   Contenedor encargado de servir el portafolio web principal, incluyendo las páginas HTML y los estilos CSS.

2. **portafolio-api (Puerto 8081):**  
   Contenedor que simula una API REST mediante archivos JSON accesibles directamente desde el navegador.

3. **portafolio-admin (Puerto 8082):**  
   Contenedor que aloja un panel de administración con información del sistema, enlaces a los servicios y documentación de comandos y logs.

Cada contenedor utiliza un volumen nombrado para asegurar la persistencia de los datos aun cuando los contenedores sean detenidos o eliminados.

---

## Tecnologías Utilizadas

- Docker  
- NGINX  
- HTML5  
- CSS3  
- JSON  

---

## Instalación y Ejecución

### Prerrequisitos
- Docker instalado  
- Puertos 8080, 8081 y 8082 disponibles  

---

### Paso 1: Crear volúmenes

```bash
docker volume create portafolio_web
docker volume create portafolio_api
docker volume create portafolio_logs
```

---

### Paso 2: Levantar contenedores

```bash
docker run -d -p 8080:80 --name portafolio-frontend -v portafolio_web:/usr/share/nginx/html nginx
docker run -d -p 8081:80 --name portafolio-api -v portafolio_api:/usr/share/nginx/html nginx
docker run -d -p 8082:80 --name portafolio-admin -v portafolio_logs:/usr/share/nginx/html nginx
```

---

### Paso 3: Poblar contenido

```bash
docker cp frontend/. portafolio-frontend:/usr/share/nginx/html
docker cp api/. portafolio-api:/usr/share/nginx/html
docker cp admin/. portafolio-admin:/usr/share/nginx/html
```

---

### Paso 4: Verificar funcionamiento

```bash
docker ps
curl http://localhost:8080/index.html
curl http://localhost:8081/proyectos.json
curl http://localhost:8082/dashboard.html
```

---

## Acceso a los Servicios

- **Frontend:** http://localhost:8080/index.html  
- **API:** http://localhost:8081  
- **Admin:** http://localhost:8082/dashboard.html  

---

## Pruebas de Persistencia

```bash
docker stop portafolio-frontend
docker rm portafolio-frontend
docker run -d -p 8080:80 --name portafolio-frontend -v portafolio_web:/usr/share/nginx/html nginx
curl http://localhost:8080/index.html
```

---

## Comandos Útiles

```bash
docker ps
docker logs portafolio-frontend
docker stop portafolio-frontend portafolio-api portafolio-admin
```

---

## Limpieza del Sistema

```bash
docker rm portafolio-frontend portafolio-api portafolio-admin
docker volume rm portafolio_web portafolio_api portafolio_logs
```

---

## Capturas de Pantalla

Las evidencias del proyecto se encuentran en la carpeta `evidencias/`.

---

## Problemas Encontrados y Soluciones

- Página por defecto de NGINX mostrada por volumen vacío.
- Error de ruta al eliminar archivos dentro del contenedor.

---

## Aprendizajes

Se reforzó el uso de Docker, NGINX, volúmenes y documentación técnica.

---

## Referencias

- Documentación oficial de Docker  
- Documentación oficial de NGINX  
