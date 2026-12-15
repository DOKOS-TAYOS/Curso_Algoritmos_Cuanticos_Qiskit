# Curso de Algoritmos Cuánticos

Curso de algoritmos cuánticos con implementaciones prácticas en **Qiskit 2.5.x**, organizado por secciones y temas. Cada tema incluye teoría y código ejecutable en notebooks de Jupyter (Python).

## Contenido del curso

El material está estructurado en módulos progresivos, desde fundamentos hasta algoritmos avanzados:

| Sección | Temas | Descripción |
|---------|-------|-------------|
| **1. Introducción** | Qiskit | Fundamentos de programación en Qiskit: circuitos, puertas, mediciones y visualización |
| **2. Primeros algoritmos** | Teleportación, Errores, Deutsch-Jozsa | Protocolos básicos y corrección de errores cuánticos |
| **3. Algoritmos de estimación** | Hadamard Test, SWAP Test, QPE, HOLCUS | Técnicas para estimar amplitudes y fases |
| **4. Búsqueda** | Grover | Algoritmo de búsqueda en base de datos no estructurada |
| **5. Transformaciones** | QFT | Transformada Cuántica de Fourier |
| **6. Sistemas lineales** | LCU, HHL | Combinación lineal de unitarias y algoritmo HHL |
| **7. Factorización** | Shor | Algoritmo de Shor y variante 2n+3 qubits |

## Requisitos

Usa Python 3.12 como punto de partida. Aunque Qiskit 2.5.0 admite Python 3.10, las versiones fijadas de NumPy y SciPy requieren Python 3.12 o posterior. La disponibilidad de paquetes para versiones posteriores depende de la plataforma.

Necesitas Git y acceso a Internet para instalar las dependencias.

## Instalación

### Windows (PowerShell)

```powershell
git clone https://github.com/DOKOS-TAYOS/Curso_Algoritmos_Cuanticos_Qiskit.git
Set-Location Curso_Algoritmos_Cuanticos_Qiskit
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m ipykernel install --user --name qiskit-curso --display-name "Python (Qiskit curso)"
python -m notebook
```

### Linux o macOS (Bash)

```bash
git clone https://github.com/DOKOS-TAYOS/Curso_Algoritmos_Cuanticos_Qiskit.git
cd Curso_Algoritmos_Cuanticos_Qiskit
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name qiskit-curso --display-name "Python (Qiskit curso)"
python -m notebook
```

Si tu sistema usa otro nombre para Python 3.12, ajusta el comando de creación del entorno.

## Uso

En Jupyter, abre [1_introduction/qiskit_introduction.ipynb](1_introduction/qiskit_introduction.ipynb) y selecciona el kernel **Python (Qiskit curso)**. Ejecuta las celdas en orden y continúa con las carpetas numeradas. En sesiones posteriores, activa el entorno antes de iniciar Jupyter. Para cerrar el servidor, pulsa Ctrl+C en la terminal.

### Simulación local e IBM Runtime

Para experimentar sin cuenta ni hardware, utiliza simulación local con `qiskit-aer` o las primitivas locales compatibles de Qiskit. El tiempo y la memoria aumentan con el tamaño del circuito.

IBM Quantum Runtime permite ejecutar trabajos en servicios de IBM y requiere configurar el acceso correspondiente. Revisa las condiciones y posibles costes antes de enviar trabajos. Los ejemplos locales no necesitan credenciales ni enviar circuitos a IBM.

## Estructura del repositorio

Las carpetas numeradas agrupan los notebooks desde la introducción hasta los algoritmos de factorización. Las dependencias se encuentran en [requirements.txt](requirements.txt).

## Figuras / Assets

- **Diagramas docentes embebidos** (ilustraciones conceptuales, esquemas de algoritmos, etc. que no son salida directa de código): obras **originales** del autor del curso (Alejandro Mata Ali / DOKOS-TAYOS). No son escaneos de papers de terceros ni requieren permiso de reutilización AIP/arXiv.
- **Gráficas y circuitos generados por código** (Matplotlib, Qiskit drawer y visualizadores similares): se producen al ejecutar los notebooks; las librerías siguen bajo sus propias licencias.
- Detalle de atribución: [NOTICE](NOTICE).

## Recursos

- [Documentación oficial de Qiskit](https://www.ibm.com/quantum/qiskit)
- [Qiskit GitHub](https://github.com/Qiskit/qiskit)

## Licencia

El contenido del curso está bajo la licencia [MIT](LICENSE). **Qiskit** y el resto de dependencias de `requirements.txt` **no** se incluyen (vendorean) en este repositorio: se instalan por separado y se rigen por sus propias licencias. Ver también [NOTICE](NOTICE).
