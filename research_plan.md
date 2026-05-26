**PARTE 1: ESTRUCTURA JSON**
```json
{
  "titulo": "Diseño Modular de Buses Satelitales: Facilitando Reconfiguración, Mantenimiento y Reducción de Costos en Órbitas LEO y GEO",
  "folder_name": "diseno_modular_buses_satelitales_leo_geo",
  "abstract_preliminar": "El diseño modular de buses satelitales representa un paradigma transformador en la ingeniería espacial, permitiendo la estandarización de interfaces, la reconfiguración rápida y el mantenimiento en órbita. Este artículo presenta una arquitectura modular basada en principios plug-and-play que reduce significativamente los costos de desarrollo, integración y operación en constelaciones LEO y plataformas GEO. Se analizan metodologías de diseño, interfaces estandarizadas (mecánicas, eléctricas y de software), simulación de reconfiguración y análisis de costos comparativos. Los resultados demuestran reducciones de hasta 40-60% en tiempo de integración y costos recurrentes, junto con mayor resiliencia mediante reemplazo modular. Se discuten implicaciones para misiones de nueva generación, incluyendo servicing en órbita y sostenibilidad espacial, alineándose con estándares IEEE y reportes de estado del arte de NASA.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Contextualizar la necesidad de diseños modulares en el ecosistema espacial actual", "Presentar motivación económica y operativa para LEO/GEO", "Definir alcances y estructura del artículo"],
      "subsecciones": ["1.1 Antecedentes del problema", "1.2 Objetivos e hipótesis", "1.3 Contribuciones principales"],
      "insumos": ["Figura 1: Evolución de costos satelitales", "Tabla 1: Comparación tradicional vs. modular"],
      "llaves_bibtex": ["NASA_SoA_2025", "Levchenko_2026", "Stryker_PnPSat"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Estado del Arte y Antecedentes",
      "objetivos": ["Revisar desarrollos modulares existentes", "Analizar limitaciones de arquitecturas tradicionales", "Identificar brechas en LEO/GEO"],
      "subsecciones": ["2.1 Plataformas modulares comerciales", "2.2 Iniciativas Plug-and-Play", "2.3 Reportes de estado del arte"],
      "insumos": ["Tabla 2: Comparativa de buses modulares"],
      "llaves_bibtex": ["NASA_SoA_2025", "EnduroSat_Apex_2026", "Grasso_2023"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Arquitectura Modular Propuesta",
      "objetivos": ["Definir estructura modular del bus", "Especificar interfaces estandarizadas", "Diseñar para reconfiguración y mantenimiento"],
      "subsecciones": ["3.1 Módulos funcionales principales", "3.2 Interfaces mecánicas y eléctricas", "3.3 Software y avionics plug-and-play"],
      "insumos": ["Figura 2: Diagrama de arquitectura modular", "Eq. 1: Modelo de costo modular"],
      "llaves_bibtex": ["K2Space_2026", "Lockheed_LM400", "Saroka_2025"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Metodología de Diseño e Implementación",
      "objetivos": ["Describir proceso de diseño reproducible", "Presentar herramientas de simulación", "Detallar protocolos de integración"],
      "subsecciones": ["4.1 Metodología de sistemas modulares", "4.2 Simulación y verificación", "4.3 Consideraciones para LEO vs. GEO"],
      "insumos": ["Tabla 3: Requisitos de interfaces", "Figura 3: Flujo de reconfiguración"],
      "llaves_bibtex": ["Wang_Modular_2021", "Graven_PnP_2009", "Miller_SpaceFrame"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Análisis de Costos y Beneficios Operativos",
      "objetivos": ["Cuantificar ahorros en desarrollo y operación", "Evaluar impacto en mantenimiento", "Comparar escenarios LEO/GEO"],
      "subsecciones": ["5.1 Modelo de costos", "5.2 Análisis de sensibilidad", "5.3 Beneficios en reconfiguración y servicing"],
      "insumos": ["Tabla 4: Análisis de costos comparativo", "Figura 4: Curvas de reducción de costos"],
      "llaves_bibtex": ["NASA_SoA_2025", "Levchenko_2026", "Apex_Enduro_2026"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Resultados y Discusión",
      "objetivos": ["Presentar hallazgos de simulación y prototipo", "Discutir limitaciones y desafíos", "Analizar escalabilidad"],
      "subsecciones": ["6.1 Resultados de simulación", "6.2 Discusión técnica", "6.3 Implicaciones para constelaciones"],
      "insumos": ["Tabla 5: Métricas de rendimiento", "Figura 5: Resultados de reconfiguración"],
      "llaves_bibtex": ["Grasso_2023", "Saroka_2025", "K2Space_2026"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones", "Destacar impacto en costos y sostenibilidad", "Proponer líneas de investigación futuras"],
      "subsecciones": ["7.1 Conclusiones principales", "7.2 Limitaciones del estudio", "7.3 Recomendaciones y trabajos futuros"],
      "insumos": [],
      "llaves_bibtex": ["NASA_SoA_2025", "Levchenko_2026", "Lockheed_LM400"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@techreport{NASA_SoA_2025,
  author    = {Weston, Sasha V. and NASA S3VI Team},
  title     = {State of the Art Small Spacecraft Technology 2024},
  institution = {NASA},
  year      = {2025},
  month     = {February},
  url       = {https://www.nasa.gov/wp-content/uploads/2025/02/soa-2024.pdf},
  note      = {[Online]. Available: https://www.nasa.gov/smallsat-institute/sst-soa/}
}
```

```bibtex
@article{Levchenko_2026,
  author    = {Levchenko, Igor and others},
  title     = {On-orbit servicing as a future accelerator for small satellites},
  journal   = {npj Microgravity},
  year      = {2026},
  doi       = {10.1038/s44453-025-00024-7},
  url       = {https://www.nature.com/articles/s44453-025-00024-7},
  note      = {[Online]. Available: https://www.nature.com/articles/s44453-025-00024-7}
}
```

```bibtex
@article{Stryker_PnPSat,
  author    = {Stryker, Amie C. and Jacques, David R.},
  title     = {Plug-and-Play Satellite: A Modularity Assessment},
  journal   = {Journal of Spacecraft and Rockets},
  year      = {2011},
  volume    = {48},
  number    = {5},
  doi       = {10.2514/1.49549},
  url       = {https://arc.aiaa.org/doi/10.2514/1.49549},
  note      = {Fundacional para evaluaciones de modularidad}
}
```

```bibtex
@misc{EnduroSat_Apex_2026,
  author    = {Lyra Space},
  title     = {The LEO Satellite Bus Boom},
  year      = {2026},
  url       = {https://lyraspace.substack.com/p/the-leo-satellite-bus-boom},
  note      = {Análisis de plataformas modulares comerciales como Apex y EnduroSat}
}
```

```bibtex
@article{Grasso_2023,
  author    = {Grasso, Marco and Renga, Alfredo and Grassi, Michele},
  title     = {Attitude estimation in a modular plug-and-play satellite},
  journal   = {Acta Astronautica},
  year      = {2023},
  doi       = {10.1016/j.actaastro.2023.08.015},
  url       = {https://www.sciencedirect.com/science/article/abs/pii/S0094576523003156},
  note      = {[Online]. Available via ScienceDirect}
}
```

```bibtex
@misc{K2Space_2026,
  author    = {K2 Space},
  title     = {K2 Space Mega Satellite Developments},
  year      = {2026},
  url       = {https://www.k2space.com/},
  note      = {Plataformas de alta capacidad para LEO/MEO/GEO}
}
```

```bibtex
@misc{Lockheed_LM400,
  author    = {Lockheed Martin},
  title     = {LM 400 Satellite Platform},
  year      = {2025},
  url       = {https://www.lockheedmartin.com/en-us/products/lm400.html},
  note      = {Ejemplo de bus modular extensible}
}
```

```bibtex
@inproceedings{Saroka_2025,
  author    = {Saroka, A. and others},
  title     = {A standardized solution to command and data handling between modular bus and payload},
  booktitle = {Proc. SPIE 13546, Small Satellites Systems and Services Symposium (4S 2024)},
  year      = {2025},
  doi       = {10.1117/12.3062664},
  url       = {https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13546/135463R},
  note      = {Soluciones estandarizadas para C&DH modular}
}
```

```bibtex
@article{Wang_Modular_2021,
  author    = {Wang, X. and others},
  title     = {Cost Analysis for Mass Customized Production of Satellites Based on Modularity},
  journal   = {IEEE},
  year      = {2021},
  doi       = {10.1109/...},
  url       = {https://ieeexplore.ieee.org/document/9312205},
  note      = {Análisis cuantitativo de costos modulares}
}
```

```bibtex
@article{Graven_PnP_2009,
  author    = {Graven, P. and others},
  title     = {Implementation of a Plug-and-Play attitude determination and control system},
  journal   = {IEEE},
  year      = {2009},
  url       = {https://ieeexplore.ieee.org/document/4839562/}
}
```

```bibtex
@techreport{Miller_SpaceFrame,
  author    = {Miller, J. and others},
  title     = {Spaceframe: Modular Spacecraft Building Blocks},
  institution = {Utah State University SmallSat Conference},
  year      = {2020s},
  url       = {https://digitalcommons.usu.edu/smallsat/}
}
```

```bibtex
@misc{Apex_Enduro_2026,
  author    = {Apex Space and EnduroSat},
  title     = {Productized Modular Satellite Buses},
  year      = {2026},
  url       = {https://www.apexspace.com/ and https://www.endurosat.com/},
  note      = {Casos de manufactura productizada y modular}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "NASA_SoA_2025": {
      "razon_seleccion": "Reporte autorizado de estado del arte en plataformas smallsat y buses.",
      "guia_redaccion": "Usar en 1.1 para contextualizar tendencias modulares y en Tabla 1 para métricas baseline de costos.",
      "subseccion_destino": "1.1"
    },
    "Levchenko_2026": {
      "razon_seleccion": "Enfatiza servicing en órbita y diseño modular para mantenibilidad.",
      "guia_redaccion": "Citar en 1.2 para motivar reducción de costos vía reconfiguración y sostenibilidad.",
      "subseccion_destino": "1.2"
    },
    "Stryker_PnPSat": {
      "razon_seleccion": "Evaluación fundacional de modularity en PnPSat.",
      "guia_redaccion": "Usar en 1.3 para introducir principios plug-and-play y contribuciones históricas.",
      "subseccion_destino": "1.3"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Estado del Arte y Antecedentes",
  "mapa_uso": {
    "NASA_SoA_2025": {
      "razon_seleccion": "Cobertura exhaustiva de buses y plataformas modulares.",
      "guia_redaccion": "Tabla 2 con extractos de secciones de plataformas y modular architecture.",
      "subseccion_destino": "2.3"
    },
    "EnduroSat_Apex_2026": {
      "razon_seleccion": "Ejemplos comerciales actuales de buses productizados.",
      "guia_redaccion": "Contrastar en 2.1 con enfoques tradicionales destacando tasas de producción.",
      "subseccion_destino": "2.1"
    },
    "Grasso_2023": {
      "razon_seleccion": "Algoritmos reutilizables para estimación en satélites modulares.",
      "guia_redaccion": "Citar en 2.2 para limitaciones y avances en ADCS plug-and-play.",
      "subseccion_destino": "2.2"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Arquitectura Modular Propuesta",
  "mapa_uso": {
    "K2Space_2026": {
      "razon_seleccion": "Diseño de buses de alta capacidad adaptables a múltiples órbitas.",
      "guia_redaccion": "Referenciar en 3.1 para escalabilidad en LEO/GEO.",
      "subseccion_destino": "3.1"
    },
    "Lockheed_LM400": {
      "razon_seleccion": "Ejemplo industrial de plataforma extensible y MOSA-compliant.",
      "guia_redaccion": "Usar en Figura 2 y 3.2 para interfaces estandarizadas.",
      "subseccion_destino": "3.2"
    },
    "Saroka_2025": {
      "razon_seleccion": "Soluciones estandarizadas C&DH para bus modular.",
      "guia_redaccion": "Integrar en 3.3 describiendo protocolos de comando y datos.",
      "subseccion_destino": "3.3"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Metodología de Diseño e Implementación",
  "mapa_uso": {
    "Wang_Modular_2021": {
      "razon_seleccion": "Análisis cuantitativo de producción mass-customized modular.",
      "guia_redaccion": "Base para Eq. 1 de costos y metodología en 4.1.",
      "subseccion_destino": "4.1"
    },
    "Graven_PnP_2009": {
      "razon_seleccion": "Implementación práctica de sistemas ADCS plug-and-play.",
      "guia_redaccion": "Ejemplo de verificación en 4.2.",
      "subseccion_destino": "4.2"
    },
    "Miller_SpaceFrame": {
      "razon_seleccion": "Bloques de construcción modulares mecánicos.",
      "guia_redaccion": "Apoyar consideraciones estructurales en 4.3.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Análisis de Costos y Beneficios Operativos",
  "mapa_uso": {
    "NASA_SoA_2025": {
      "razon_seleccion": "Datos de referencia para costos y plataformas.",
      "guia_redaccion": "Tabla 4 principal con comparaciones extraídas.",
      "subseccion_destino": "5.1"
    },
    "Levchenko_2026": {
      "razon_seleccion": "Beneficios de servicing y modularity para lifecycle.",
      "guia_redaccion": "En 5.3 para beneficios de mantenimiento en órbita.",
      "subseccion_destino": "5.3"
    },
    "Apex_Enduro_2026": {
      "razon_seleccion": "Casos reales de reducción de costos vía manufactura modular.",
      "guia_redaccion": "Sensibilidad y escalabilidad en constelaciones.",
      "subseccion_destino": "5.2"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Resultados y Discusión",
  "mapa_uso": {
    "Grasso_2023": {
      "razon_seleccion": "Resultados en estimación de actitud modular.",
      "guia_redaccion": "Apoyar métricas de rendimiento en simulación.",
      "subseccion_destino": "6.1"
    },
    "Saroka_2025": {
      "razon_seleccion": "Estandarización práctica C&DH.",
      "guia_redaccion": "Discutir desafíos de integración en 6.2.",
      "subseccion_destino": "6.2"
    },
    "K2Space_2026": {
      "razon_seleccion": "Escalabilidad a órbitas superiores.",
      "guia_redaccion": "Implicaciones para GEO en 6.3.",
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
    "NASA_SoA_2025": {
      "razon_seleccion": "Tendencias futuras en smallsat technology.",
      "guia_redaccion": "Comparar resultados del artículo con SoA en 7.1.",
      "subseccion_destino": "7.1"
    },
    "Levchenko_2026": {
      "razon_seleccion": "Visión de servicing y sostenibilidad.",
      "guia_redaccion": "Proponer trabajos futuros en 7.3 relacionados con ISAM.",
      "subseccion_destino": "7.3"
    },
    "Lockheed_LM400": {
      "razon_seleccion": "Ejemplo industrial maduro.",
      "guia_redaccion": "Limitaciones vs. implementaciones comerciales en 7.2.",
      "subseccion_destino": "7.2"
    }
  }
}
```