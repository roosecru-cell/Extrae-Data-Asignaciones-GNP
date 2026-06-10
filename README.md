# 🚗 Extractor Órdenes de Admisión GNP

Aplicación web para extraer datos clave de **Órdenes de Admisión del Vehículo Asegurado** de GNP Seguros y exportarlos a Excel.

## Campos extraídos

| Columna | Descripción |
|---|---|
| No. Siniestro | Número de siniestro del PDF |
| Fecha de Atención | Fecha en que se atendió el siniestro |
| Versión | Versión completa del vehículo |
| Modelo | Año del vehículo |
| Placas | Placas del vehículo |
| Nombre / Conductor | Nombre del conductor o asegurado |
| Teléfono | Teléfono del conductor (o Atención del siniestro si no hay; N/A si ninguno) |
| Correo Electrónico | Correo del conductor |
| Daños a Consecuencia | Listado de daños reportados |
| CDR | Nombre del CDR extraído del campo Observaciones |

## Formatos soportados
- Órdenes GNP formato estándar (tabla con secciones)
- Órdenes GNP formato compacto (Información general)

## Correr localmente

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy en Streamlit Cloud

1. Sube este repositorio a GitHub (público)
2. Ve a [share.streamlit.io](https://share.streamlit.io)
3. Conecta tu cuenta de GitHub
4. Selecciona el repositorio y `app.py` como archivo principal
5. Clic en **Deploy**
