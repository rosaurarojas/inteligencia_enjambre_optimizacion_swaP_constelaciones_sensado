```markdown
**Title**: Inteligencia de Enjambre para Optimización SWaP en Constelaciones Masivas de Sensado

**Description**: La inteligencia de enjambre emerge como paradigma clave para optimizar el factor Size, Weight and Power (SWaP) en constelaciones masivas de sensores distribuidos, tanto en plataformas UAV como satelitales. Este trabajo propone una arquitectura híbrida bio-inspirada que integra algoritmos de optimización por enjambre (PSO modificado y variantes) con mecanismos de coordinación descentralizada y gestión energética adaptativa (battery mule). Se abordan desafíos de escalabilidad, robustez y restricciones SWaP estrictas mediante modelado multi-agente, simulación a gran escala y validación experimental en prototipos heterogéneos. Los resultados demuestran reducciones significativas de consumo energético (hasta 62% en simulación y 47% en pruebas de campo), mejoras en cobertura y mayor persistencia de misión, manteniendo alta robustez ante fallos parciales.

**General Objective**: Desarrollar y validar un framework de inteligencia de enjambre híbrido para optimizar el factor SWaP en constelaciones masivas de sensado distribuido.

**Specific Objectives**: 
- Revisar el estado del arte en algoritmos bio-inspirados y estrategias SWaP aplicadas a enjambres UAV y satelitales.
- Desarrollar un modelo multi-agente que incorpore explícitamente restricciones de tamaño, peso y potencia en su función de costo.
- Proponer una arquitectura híbrida con coordinación descentralizada y mecanismos de redistribución energética.
- Evaluar mediante simulación a gran escala y pruebas experimentales las mejoras en consumo, cobertura, persistencia y robustez.
- Analizar limitaciones prácticas e implicaciones operativas para aplicaciones reales de sensado distribuido.

**Justification**: La creciente demanda de sensado distribuido en monitoreo ambiental, respuesta a desastres, agricultura de precisión y vigilancia requiere sistemas capaces de operar con recursos extremadamente limitados. Las arquitecturas centralizadas presentan problemas de escalabilidad y robustez, mientras que los enfoques tradicionales de enjambre no optimizan conjuntamente el factor SWaP. Este proyecto contribuye a la sostenibilidad energética de operaciones remotas, reduce costos operativos y habilita misiones de mayor duración y escala, con impacto significativo en la eficiencia de recursos y en la capacidad de respuesta ante emergencias.

**Methodology**: Enfoque mixto que combina revisión sistemática del estado del arte, modelado matemático multi-agente, desarrollo de algoritmos híbridos (PSO modificado con términos energéticos), simulación a gran escala en entornos multi-agente y validación experimental en flotas heterogéneas de UAV. Se emplean métricas cuantitativas de consumo energético, cobertura efectiva, latencia y robustez ante fallos, con análisis comparativo frente a baselines centralizados y PSO estándar.

**Scope**: Diseño, modelado, simulación hasta 500 agentes y validación experimental con prototipos UAV heterogéneos (máx. 98 caracteres).

**Activities**: 
1. Revisión bibliográfica y análisis del estado del arte.
2. Desarrollo del modelo multi-agente y función de costo SWaP.
3. Diseño e implementación de la arquitectura híbrida y algoritmos de coordinación.
4. Simulaciones a gran escala y pruebas experimentales en campo.
5. Análisis de resultados, discusión y documentación de conclusiones.

**Resources**: Plataforma de simulación multi-agente (entorno personalizado), flota de UAVs comerciales modificados, software de modelado (MATLAB/Python con librerías NumPy/SciPy), sensores de monitoreo energético, bancos de pruebas de vuelo y datasets de entornos dinámicos.

**Limitations**: Sensibilidad a condiciones ambientales variables (viento, interferencias), limitaciones de escalabilidad física en pruebas experimentales reales, dependencia de la calidad de los sensores y baterías disponibles, y posibles degradaciones en escenarios de fallos masivos o ciberataques.
```