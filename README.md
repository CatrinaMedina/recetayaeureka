# RecetaYa - Eureka Server

Servidor de registro y descubrimiento de servicios basado en Spring Cloud Netflix Eureka.

## Funcionalidades

- Registro de microservicios.
- Descubrimiento de instancias.
- Monitoreo del estado de los servicios registrados.
- Integración con Spring Cloud LoadBalancer.

## Servicios registrados

- RECETAYAAPIGATEWAY
- RECETAYAUSUARIOS
- RECETAYARECETAS
- RECETAYAINVENTARIO
- RECETAYADISPENSACION

## Compilación

Desde el directorio recetayaeureka:

```bash
bash ../recetayaapigateway/mvnw clean package
docker build -t recetaya-eureka:ev3 .
```

La ejecución integrada se realiza mediante Docker Compose.

Dashboard: http://localhost:8761

## Verificación

Se comprobó el registro de los cinco servicios en el entorno Docker local.

Verificacion AWS
Los cuatro microservicios y Spring Gateway se registraron
correctamente en Eureka dentro de EC2 con estado UP.
