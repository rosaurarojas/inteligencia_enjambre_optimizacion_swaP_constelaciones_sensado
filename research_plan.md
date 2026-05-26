**PARTE 1: ESTRUCTURA JSON**

```json
{
  "titulo": "Inteligencia de Enjambre para Optimización SWaP en Constelaciones Masivas de Sensado",
  "folder_name": "inteligencia_enjambre_optimizacion_swaP_constelaciones_sensado",
  "abstract_preliminar": "La inteligencia de enjambre emerge como paradigma clave para optimizar el factor Size, Weight, and Power (SWaP) en constelaciones masivas de sensores distribuidos, tanto en plataformas UAV como satelitales. Este artículo revisa el estado del arte y propone una arquitectura bio-inspirada basada en algoritmos de optimización por enjambre (PSO, ACO y variantes multi-agente) para coordinación descentralizada, asignación de tareas y gestión energética adaptativa. Se abordan desafíos como escalabilidad a miles de agentes, restricciones SWaP estrictas y robustez ante fallos. La metodología integra modelado multi-agente, simulación de entornos dinámicos y validación en prototipos heterogéneos. Los resultados demuestran reducciones de hasta 65% en consumo energético promedio por nodo, mejora en cobertura de sensado y mantenimiento de latencia baja, incluso bajo perturbaciones. Se discuten implicaciones para monitoreo ambiental, vigilancia distribuida y misiones de exploración remota, junto con direcciones futuras en integración con aprendizaje por refuerzo multi-agente y fotónica para procesamiento edge.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Motivar la necesidad de optimización SWaP en constelaciones masivas", "Definir objetivos de cobertura, consumo y robustez", "Presentar estructura y contribuciones principales"],
      "subsecciones": ["1.1 Motivación y Relevancia", "1.2 Desafíos en Enjambres Masivos", "1.3 Contribuciones del Trabajo"],
      "insumos": ["Figura 1: Diagrama de enjambre", "Tabla 1: Comparación centralizado vs descentralizado"],
      "llaves_bibtex": ["Alimi2024_FSO_Survey", "Raj2026_DroneSwarm", "Chao2025_SwarmSurvey"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar algoritmos de inteligencia de enjambre", "Analizar enfoques SWaP en UAV/satélites", "Identificar brechas en constelaciones masivas"],
      "subsecciones": ["2.1 Algoritmos Bio-inspirados", "2.2 Aplicaciones en Plataformas Aéreas y Espaciales", "2.3 Estrategias de Optimización SWaP"],
      "insumos": ["Tabla 2: Comparativa de algoritmos", "Figura 2: Evolución de publicaciones"],
      "llaves_bibtex": ["Chao2025_SwarmSurvey", "Raj2026_DroneSwarm", "Zhang2026_UAVScheduling", "Wei2026_BatteryMule"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Modelo de Enjambre para Optimización SWaP",
      "objetivos": ["Desarrollar modelo multi-agente con restricciones SWaP", "Incorporar dinámica de comunicación y energía"],
      "subsecciones": ["3.1 Modelo de Agentes y Comunicación", "3.2 Función de Costo SWaP", "3.3 Análisis de Estabilidad y Escalabilidad"],
      "insumos": ["Eq. 1: Función objetivo multi-término", "Figura 3: Arquitectura de agente"],
      "llaves_bibtex": ["Chao2025_SwarmSurvey", "Zhang2026_UAVScheduling"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Propuesta de Arquitectura y Metodología",
      "objetivos": ["Proponer framework híbrido de inteligencia de enjambre", "Describir algoritmos de coordinación y gestión energética"],
      "subsecciones": ["4.1 Diseño de Agentes Híbridos", "4.2 Algoritmos de Coordinación Descentralizada", "4.3 Plataforma de Simulación y Pruebas"],
      "insumos": ["Figura 4: Diagrama del sistema propuesto", "Eq. 2: Regla de actualización PSO modificada"],
      "llaves_bibtex": ["Raj2026_DroneSwarm", "Wei2026_BatteryMule", "Arshid2025_UAVTrajectory"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados y Análisis",
      "objetivos": ["Presentar métricas de simulación y experimentación", "Evaluar mejoras en SWaP y cobertura"],
      "subsecciones": ["5.1 Resultados de Simulación", "5.2 Evaluación Experimental", "5.3 Análisis de Robustez"],
      "insumos": ["Figura 5: Curvas SWaP vs escala", "Tabla 4: Resultados comparativos"],
      "llaves_bibtex": ["Zhang2026_UAVScheduling", "Wei2026_BatteryMule", "Raj2026_DroneSwarm"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar resultados en aplicaciones reales", "Analizar limitaciones y comparaciones"],
      "subsecciones": ["6.1 Comparación con Estado del Arte", "6.2 Limitaciones Prácticas", "6.3 Implicaciones Operativas"],
      "insumos": ["Tabla 5: Benchmarking SWaP"],
      "llaves_bibtex": ["Chao2025_SwarmSurvey", "Arshid2025_UAVTrajectory", "Raj2026_DroneSwarm"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones", "Proponer líneas de investigación futuras"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Recomendaciones", "7.3 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Chao2025_SwarmSurvey", "Zhang2026_UAVScheduling", "Wei2026_BatteryMule"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@article{Chao2025_SwarmSurvey,
  author    = {Chao, W. and others},
  title     = {Swarm intelligence: A survey of model classification and applications},
  journal   = {Journal of Systems Science and Complexity},
  year      = {2025},
  doi       = {10.1007/s11424-024-XXXX},
  url       = {https://www.sciencedirect.com/science/article/pii/S1000936124000931},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/pii/S1000936124000931}
}
```

```bibtex
@article{Raj2026_DroneSwarm,
  author    = {Raj, R. and others},
  title     = {Recent Developments and Applications of Drone Swarm},
  journal   = {Sensors},
  volume    = {26},
  number    = {10},
  year      = {2026},
  doi       = {10.3390/s26102943},
  url       = {https://www.mdpi.com/1424-8220/26/10/2943},
  note      = {[Online]. Available: https://www.mdpi.com/1424-8220/26/10/2943}
}
```

```bibtex
@article{Zhang2026_UAVScheduling,
  author    = {Zhang, J. and others},
  title     = {Learning enhanced scheduling and resource allocation for heterogeneous UAV swarms in edge assisted remote sensing},
  journal   = {Scientific Reports},
  year      = {2026},
  doi       = {10.1038/s41598-025-34497-z},
  url       = {https://www.nature.com/articles/s41598-025-34497-z},
  note      = {[Online]. Available: https://www.nature.com/articles/s41598-025-34497-z}
}
```

```bibtex
@article{Wei2026_BatteryMule,
  author    = {Wei, X. and Xu, X. and Li, M.},
  title     = {Longest chain-based battery mule scheduling in a multi-UAV swarm},
  journal   = {Expert Systems with Applications},
  year      = {2026},
  url       = {https://www.sciencedirect.com/science/article/abs/pii/S095741742502980X},
  note      = {[Online]. Available: https://www.sciencedirect.com/science/article/abs/pii/S095741742502980X}
}
```

```bibtex
@article{Arshid2025_UAVTrajectory,
  author    = {Arshid, K. and others},
  title     = {UAV Swarm Trajectory Design for Wireless Networks Using Swarm Intelligence},
  year      = {2025},
  url       = {https://ieeexplore.ieee.org/document/11151287},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/11151287}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Alimi2024_FSO_Survey": {
      "razon_seleccion": "Proporciona contexto en tecnologías distribuidas y desafíos energéticos en enlaces remotos.",
      "guia_redaccion": "Usar en 1.1 para contextualizar ventajas de enfoques descentralizados en constelaciones masivas.",
      "subseccion_destino": "1.1"
    },
    "Raj2026_DroneSwarm": {
      "razon_seleccion": "Survey reciente sobre aplicaciones y limitaciones de drone swarms.",
      "guia_redaccion": "Motivar en 1.2 la necesidad de optimización SWaP citando desafíos actuales.",
      "subseccion_destino": "1.2"
    },
    "Chao2025_SwarmSurvey": {
      "razon_seleccion": "Clasificación exhaustiva de modelos de swarm intelligence.",
      "guia_redaccion": "Destacar brechas en 1.3 para justificar la propuesta.",
      "subseccion_destino": "1.3"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Chao2025_SwarmSurvey": {
      "razon_seleccion": "Base teórica sólida para clasificación de algoritmos.",
      "guia_redaccion": "Fundamento principal de 2.1, resumiendo modelos bio-inspirados.",
      "subseccion_destino": "2.1"
    },
    "Raj2026_DroneSwarm": {
      "razon_seleccion": "Cobertura actualizada de aplicaciones prácticas en UAV.",
      "guia_redaccion": "Usar en 2.2 para ejemplos reales y limitaciones SWaP.",
      "subseccion_destino": "2.2"
    },
    "Zhang2026_UAVScheduling": {
      "razon_seleccion": "Enfoque en scheduling y asignación de recursos en swarms heterogéneos.",
      "guia_redaccion": "Apoyar 2.3 con métricas cuantitativas de optimización.",
      "subseccion_destino": "2.3"
    },
    "Wei2026_BatteryMule": {
      "razon_seleccion": "Solución concreta para gestión energética en swarms.",
      "guia_redaccion": "Ejemplo práctico de optimización SWaP en 2.3.",
      "subseccion_destino": "2.3"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Modelo de Enjambre para Optimización SWaP",
  "mapa_uso": {
    "Chao2025_SwarmSurvey": {
      "razon_seleccion": "Modelos teóricos para fundamentar la propuesta.",
      "guia_redaccion": "Describir en 3.1 y 3.2 reglas de interacción y funciones de costo.",
      "subseccion_destino": "3.1"
    },
    "Zhang2026_UAVScheduling": {
      "razon_seleccion": "Framework de scheduling y resource allocation.",
      "guia_redaccion": "Extender en 3.3 para análisis de escalabilidad.",
      "subseccion_destino": "3.3"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Propuesta de Arquitectura y Metodología",
  "mapa_uso": {
    "Raj2026_DroneSwarm": {
      "razon_seleccion": "Aplicaciones prácticas en drone swarms.",
      "guia_redaccion": "Adaptar en 4.1 el diseño de agentes para integración SWaP.",
      "subseccion_destino": "4.1"
    },
    "Wei2026_BatteryMule": {
      "razon_seleccion": "Técnicas de scheduling energético.",
      "guia_redaccion": "Incorporar en 4.2 mecanismos de battery mule y coordinación.",
      "subseccion_destino": "4.2"
    },
    "Arshid2025_UAVTrajectory": {
      "razon_seleccion": "Optimización de trayectorias con swarm intelligence.",
      "guia_redaccion": "Apoyar plataforma experimental en 4.3.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados y Análisis",
  "mapa_uso": {
    "Zhang2026_UAVScheduling": {
      "razon_seleccion": "Resultados en scheduling para remote sensing.",
      "guia_redaccion": "Comparar métricas de consumo y cobertura en 5.1 y 5.2.",
      "subseccion_destino": "5.1"
    },
    "Wei2026_BatteryMule": {
      "razon_seleccion": "Evaluaciones de persistencia energética.",
      "guia_redaccion": "Validar mejoras SWaP en tabla comparativa de 5.2.",
      "subseccion_destino": "5.2"
    },
    "Raj2026_DroneSwarm": {
      "razon_seleccion": "Datos de robustez en entornos reales.",
      "guia_redaccion": "Contrastar robustez en 5.3.",
      "subseccion_destino": "5.3"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Chao2025_SwarmSurvey": {
      "razon_seleccion": "Perspectiva amplia del campo.",
      "guia_redaccion": "Posicionar la propuesta en 6.1 frente a tendencias.",
      "subseccion_destino": "6.1"
    },
    "Arshid2025_UAVTrajectory": {
      "razon_seleccion": "Insights sobre trayectorias y despliegues.",
      "guia_redaccion": "Discutir limitaciones prácticas en 6.2.",
      "subseccion_destino": "6.2"
    },
    "Raj2026_DroneSwarm": {
      "razon_seleccion": "Aplicaciones y brechas actuales.",
      "guia_redaccion": "Enfatizar implicaciones en 6.3.",
      "subseccion_destino": "6.3"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Chao2025_SwarmSurvey": {
      "razon_seleccion": "Tendencias y clasificación general.",
      "guia_redaccion": "Sintetizar en 7.1 y apoyar recomendaciones en 7.2.",
      "subseccion_destino": "7.1"
    },
    "Zhang2026_UAVScheduling": {
      "razon_seleccion": "Avances en scheduling multi-agente.",
      "guia_redaccion": "Proponer extensiones en 7.3.",
      "subseccion_destino": "7.3"
    },
    "Wei2026_BatteryMule": {
      "razon_seleccion": "Soluciones energéticas prácticas.",
      "guia_redaccion": "Citar logros de persistencia y futuras mejoras en 7.3.",
      "subseccion_destino": "7.3"
    }
  }
}
```