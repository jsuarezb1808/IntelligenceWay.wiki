# 1. Actualización de backlog y arquitectura -> Camilo Ortegon
# 2. Evidencia de ceremonias -> Camilo Ortegón
# 3. Plan de Negocios -> Daniel Garcia 12:00 PM
# 4. Prototipos Funcionales/Semi -> Daniel Cruz y Jhesid 12:00 PM
# 5. Diseño de casos de prueba funcionales -> Jhesid 
# 6. Checklist calidad de software -> Daniel Cruz
## Análisis estático de codigo
### SonarQube:
Decidimos utilizar esta herramienta para el análisis estático de código ya que es una de las populares, ofrece análisis completo y detallado, además de tener una comunidad bastante activa. También ofrece compatibilidad con varios lenguajes lo cual nos será útil y también ofrece una fácil integración
## Estándares de Nombramiento

Estructura del Proyecto
Backend (Django)
Framework: Django
Lenguaje: Python
Estructura de Archivos
Carpeta Principal: IntelligenceWay/


Carpeta de Aplicación: route/

Plantillas (Templates)

base.html
index.html

Frontend (React)
Framework: React
Lenguaje: JavaScript
Estructura de Archivos
Carpeta Pública: public/

index.html
robots.txt

Carpeta de Código Fuente: src/


Configuración y Dependencias
Backend (Django)
Archivo de Configuración: IntelligenceWay/settings.py


Dependencias: requirements.txt

django
djangorestframework
Bootstrap

Frontend (React)
Archivo de Configuración: package.json


Estándares de Codificación
Backend (Django)
Lenguaje: Python
Estructura: Modular, siguiendo la estructura estándar de Django con configuración centralizada en settings.py.
Frontend (React)
Lenguaje: JavaScript
Estructura: Modular, siguiendo la estructura estándar de Create React App con componentes y estilos separados.