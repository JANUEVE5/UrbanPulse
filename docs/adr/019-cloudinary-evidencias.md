# ADR-019: Imágenes de incidencias en Cloudinary

## Estado

Accepted

## Contexto

El equipo ha elegido Cloudinary para las fotografías de RF05. El esquema actual admite referencias de adjuntos y el flujo de subida está pendiente. La ciudadanía debe poder enviar el aviso aunque falle la foto. El alcance de esta entrega son imágenes. [Documento de diseño DD-001](../diseno-operacion-municipal.md)

## Opciones consideradas

1. Mantener S3/MinIO según ADR-003. Permite probar localmente un almacén compatible, con la entrega de imágenes a cargo del equipo.
2. Usar Cloudinary para almacenar y entregar imágenes con acceso controlado. Las pruebas de extremo a extremo requieren un entorno del proveedor.

## Decisión

Utilizar Cloudinary para las imágenes y conservar en PostgreSQL su referencia, metadatos y vínculo con el reporte. La API autoriza cada lectura y gestiona las credenciales de servidor. Esta elección sustituye el ADR-003.

## Consecuencias

+ El proveedor gestiona los binarios y el equipo puede servir imágenes desde la aplicación sin persistir archivos en los procesos.
+ La incidencia y la carga de la foto se pueden confirmar por separado.
- Hay que controlar cuotas, privacidad y recuperación de cargas interrumpidas, y verificar la configuración de acceso en un entorno real.
