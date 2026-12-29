# Extracción automática de información de documentos PDF

[![CI](https://github.com/desarrolla2/viu_84_proyecto/actions/workflows/ci.yml/badge.svg)](https://github.com/desarrolla2/viu_84_proyecto/actions/workflows/ci.yml)

Lee un contrato en PDF y devuelve sus datos estructurados: el tipo de contrato, las partes y el inmueble o el vehículo.
Es mi trabajo de fin de grado de Ingeniería Informática en la Universidad Internacional de Valencia (2024).

La [memoria completa](https://github.com/desarrolla2/viu_84_memoria/blob/main/memoria.pdf) está en
[viu_84_memoria](https://github.com/desarrolla2/viu_84_memoria).

## Cómo funciona

1. El **Generator** convierte el PDF en texto con `pdftotext` y limpia el resultado.
2. El **Reader** averigua qué contrato es y extrae sus datos con la API de OpenAI.

Reconoce dos tipos de documento: el arrendamiento de vivienda y la compraventa de vehículos entre particulares. El
dominio no depende de Symfony ni de OpenAI, así que se puede añadir otro formato u otro tipo de contrato sin tocar lo
que ya hay.

## Uso

La instalación, con Docker, está en [INSTALL.md](INSTALL.md). Necesita una clave de la API de OpenAI. Después:

```bash
php bin/console app:run contrato.pdf
```

También hay una [API HTTP](src/Infrastructure/Controller/ApiController.php).

## Documentos de prueba

Los contratos de [`tests/data`](tests/data) parten de modelos públicos, y todos sus datos personales son inventados.

## Tecnología

PHP 8.2, Symfony 7, PHPUnit, PHPStan y Docker.

## Licencia

[MIT](LICENSE)
