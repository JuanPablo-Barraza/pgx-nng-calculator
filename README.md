# pgx-nng-calculator

**Autores:** Juan Pablo Gesem Barraza Arellano, José Ángel Fonseca Alva y Dulce Guadalupe Garnica Guzman. Alumnos de Maestría en Bioinformática, UNIR México. Noviembre de 2026.

Calculadora del *Number Needed to Genotype* (NNG) a partir de una tabla de contingencia 2x2, en el contexto de un estudio de seguridad de farmacovigilancia.

## Propósito

Estimar a cuántos pacientes hay que genotipar para evitar una reacción adversa de mecanismo farmacogenético, y explicar cómo se interpreta el resultado.

## Objetivos

- Describir la tabla 2x2 con la notación de Walker.
- Calcular los riesgos, la diferencia de riesgos, el NNT y el NNG en R.
- Interpretar el NNG en un plan de gestión de riesgos.

## Estructura

| Carpeta | Contenido |
|---|---|
| `analysis/` | Documento Quarto con la explicación y el código |
| `data/` | Datos de ejemplo, su descripción y el diccionario de datos |
| `results/` | Reporte generado en HTML (descargar el archivo y abrirlo en un navegador) |

Cada carpeta tiene su propio archivo `README.md`.

## Instrucciones de uso

1. Instalar R y RStudio (incluye Quarto).
2. Clonar el repositorio:

   ```bash
   git clone https://github.com/JuanPablo-Barraza/pgx-nng-calculator.git
   ```

3. Abrir `pgx-nng-calculator.Rproj` en RStudio.
4. Abrir `analysis/nng_calculator.qmd`, cambiar los cuatro conteos del primer bloque de código y pulsar **Render**.

## Equipo

| Integrante | Usuario de GitHub | Aportación |
|---|---|---|
| Juan Pablo Gesem Barraza Arellano | [JuanPablo-Barraza](https://github.com/JuanPablo-Barraza) | Responsable del repositorio: análisis, diccionario de datos y datos de ejemplo |
| José Ángel Fonseca Alva | [AngelGor-2075](https://github.com/AngelGor-2075) | Guía para abrir el reporte |
| Dulce Guadalupe Garnica Guzman | [garnicad10-max](https://github.com/garnicad10-max) | Descripción de los datos |

Las aportaciones se incorporaron mediante solicitudes de cambios (*pull requests*).

## Licencia

MIT. Ver el archivo `LICENSE`.

## Referencia principal

Tonk ECM, et al. Assessment of pharmacogenetic tests. *Pharmacogenomics J*. 2017;17(4):386-92. doi:[10.1038/tpj.2016.34](https://doi.org/10.1038/tpj.2016.34)
