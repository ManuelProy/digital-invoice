# Digital Invoice

Pipeline de OCR para extraer información de facturas a partir de capturas de imagen: detecta las cajas de texto, reconoce su contenido y devuelve las líneas de la factura y las fechas relevantes.

## Qué hace

- Detecta regiones de texto en la imagen de la factura (OpenCV).
- Reconoce el texto con Tesseract o Google Cloud Vision.
- Localiza el importe total y las líneas de detalle.
- Extrae fechas con expresiones regulares y las normaliza.
- Separa el análisis exploratorio de seguros en `experiments/`, fuera del pipeline principal.

## Notebooks

| Notebook | Contenido |
|---|---|
| [`notebooks/invoice-ocr.ipynb`](notebooks/invoice-ocr.ipynb) | Pipeline OCR completo: detección, reconocimiento y extracción |
| [`experiments/insurance-eda/`](experiments/insurance-eda/) | EDA y selección de variables sobre un dataset de seguros (independiente) |

## Instalación

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Tesseract es una dependencia del sistema:

```bash
sudo apt-get install -y tesseract-ocr tesseract-ocr-spa
```

Si usas Google Cloud Vision, configura `GOOGLE_APPLICATION_CREDENTIALS` fuera del repositorio.

## Uso

```bash
jupyter lab notebooks/invoice-ocr.ipynb
```

Coloca las imágenes en `data/` (ignorado por Git) y ajusta la ruta en la primera celda.

## Estructura

```
├── notebooks/invoice-ocr.ipynb
├── experiments/
│   ├── README.md
│   └── insurance-eda/          # EDA independiente + requisitos propios
├── .github/dependabot.yml
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Limitaciones

- La precisión depende de la calidad de la captura y del contraste.
- Las plantillas de factura cambian; las expresiones regulares hay que ajustarlas por proveedor.
- No hay tests automáticos ni evaluación con un conjunto etiquetado.
- El EDA de seguros no forma parte del pipeline: se conserva como experimento separado.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
