# Insumos del proyecto MIAPU
## ENAHO 2010–2025

Este repositorio reúne los insumos del proyecto de ampliación de desagregaciones de indicadores de la Encuesta Nacional de Hogares (ENAHO), desarrollado en el marco del Modelo Integral de Atención a la Persona Usuaria (MIAPU) del INEC de Costa Rica.

El trabajo comprendió la revisión de cuadros estadísticos, el procesamiento de microdatos en R, la preparación de bases homologadas y el desarrollo de visualizaciones en Power BI.

## Organización del repositorio

| Carpeta | Contenido |
|---|---|
| `Codigo_R/` | Códigos en R y R Markdown utilizados en el procesamiento y la homologación de los datos. |
| `Power_BI/` | Archivos de los tableros desarrollados en Power BI. |
| `Bases/` | Bases homologadas en Excel o CSV utilizadas como insumos de las visualizaciones. |

## Alcance del proyecto

La información corresponde al período 2010–2025.

Los productos incluyen cinco tableros con catorce páginas de indicadores, además de sus portadas:

- Tecnologías de información y comunicación.
- Vivienda.
- Coeficiente de Gini.
- Ingreso y hogares perceptores.
- Educación.

El aporte principal fue incorporar nuevas desagregaciones a indicadores existentes. En el componente de Gini se consolidaron las series anuales, conservando las desagregaciones disponibles.

## Uso de los archivos

1. Revisar los códigos de `Codigo_R/` e instalar los paquetes utilizados.
2. Ajustar las rutas de entrada y salida antes de ejecutar el procesamiento.
3. Consultar las bases homologadas disponibles en `Bases/`.
4. Abrir los archivos de `Power_BI/` con Power BI Desktop.
5. Ajustar las rutas de las fuentes de datos si se requiere actualizar los tableros.

Los microdatos originales deben obtenerse desde las fuentes oficiales del INEC.

## Revisión y mejoras pendientes

Las estimaciones contrastadas para años seleccionados coincidieron con los cuadros oficiales.

En la versión documentada del tablero de educación quedaron pendientes:

- Incorporar un aviso de información no disponible cuando el gráfico inferior quede vacío.
- Adaptar la consulta para presentar área de formación o institución de manera alternativa.

## Autor

**Julián Márquez Chavarría**  
Universidad de Costa Rica, Escuela de Estadística.

Proyecto desarrollado en el INEC, en el marco de MIAPU.
