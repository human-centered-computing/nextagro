[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAgro

**Estado: solo planificación y estructura inicial del repositorio. No se afirma que exista implementación, despliegue, hallazgos de investigación ni contratación. La Universidad de Harran es la primera sede piloto prevista, sujeta a aprobación institucional y ética; se empezará con datos sintéticos y, posteriormente, se invitará voluntariamente a agricultores.**

## Propósito
Plataforma universidad–agricultor centrada en las personas: el conocimiento académico y la evidencia de campo autorizada respaldan la producción práctica y beneficios medibles. La Universidad de Harran es el primer piloto previsto, sujeto a autorización institucional; los agricultores serán los siguientes usuarios externos.

## Apartados y alcance
Panel universitario (lugares de investigación, casos de asesoría revisados, conjuntos de datos con consentimiento, experimentos y evaluación de resultados); panel del agricultor (Granja, Suelo, Agua, Clima, Visión, Energía, Asesor, Soporte, Mercado y Rendimiento); investigación y experiencia accesible y multilingüe en móvil o sin conexión.

## Preguntas de debate e investigación
- ¿Ayudan recomendaciones explicables y revisadas por la universidad a mejorar la producción y reducir el consumo evitable de agua, energía e insumos frente a la práctica actual?
- ¿Cómo ofrecer apoyo equitativo a agricultores con o sin sensores mediante texto, voz, baja conectividad y derivación a personas?
- ¿Cómo trazar recomendaciones, fuentes oficiales de requisitos de ayudas y resultados sin arrebatar al agricultor el control de los datos ni tergiversar la causalidad?

## Límites y responsabilidades
Gestiona el contexto agrícola (explotación o parcela, cultivo y temporada, tareas, asesoría, casos de soporte y resultados) y consume las API de NextIoT, NextEnergy, NextVision, NextGeo y NextWater en vez de recrearlas. NextAI solo asesora. El análisis de suelo confirmado por laboratorio no equivale a estimaciones de sensores. No se dosifican automáticamente pesticidas ni fertilizantes, no se garantizan ayudas, no se presentan solicitudes ni se comparten datos sin autorización. Registros de universidad y agricultores separados; la investigación requiere datos expresamente permitidos, posibilidad de retirada y divulgación mínima.

## Primer hito propuesto
Invernadero sintético del campus de Harran y caso de un agricultor, con paneles autorizados por rol. Mostrar observaciones de suelo, agua, energía e imagen con su procedencia; generar una consulta mediante NextVoice, revisión experta y recomendación comprensible, seguimiento y evaluación en NextResult; enlaces de soporte fechados y con revisión humana. Sin dispositivos activos, datos reales ni solicitudes de ayudas.

## Evaluación y aceptación propuestas
Impedir que agricultores y universidad accedan mutuamente a datos restringidos. Completar un caso simulado hasta el cierre con revisión independiente; asociar a las recomendaciones pruebas y confianza, y a las ayudas fuentes oficiales fechadas. Comparar tiempo hasta respuesta útil, kg/m², m³ de agua/kg, kWh/kg y costes netos de insumos con línea base e incertidumbre. Vigilar accesibilidad, falsas alarmas, desigualdades y carga.

## Dependencias de diseño (no integración en tiempo de ejecución)
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextOrg](https://github.com/human-centered-computing/nextorg) · [NextVoice](https://github.com/human-centered-computing/nextvoice) · [NextApproval](https://github.com/human-centered-computing/nextapproval) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextReport](https://github.com/human-centered-computing/nextreport) · [NextResult](https://github.com/human-centered-computing/nextresult) · [NextArticle](https://github.com/human-centered-computing/nextarticle) · [NextEthics](https://github.com/human-centered-computing/nextethics)

## Trabajos relacionados y referencias
- Repositorio independiente del producto: [NextAgro](https://github.com/human-centered-computing/nextagro)
- Análisis canónico: [NAGRO-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextAgro/ANALYSIS.md)
- Debate de investigación: [NextAgora / NextAgro](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-agro)
- Especificación del marco: [NextAgro](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextAgro)

Los enlaces canónicos de la rama principal estarán disponibles cuando se revisen y fusionen las solicitudes coordinadas de cambios de documentación.

**Referencias de origen (consultadas el 2026-12-06; candidatas, no versiones aprobadas):**
- [FAO WaPOR agricultural productivity](https://www.fao.org/land-water/resources/tools/databases/wapor/en)
- [FAO Crop Water Requirements](https://www.fao.org/land-water/land/land-governance-and-planning/land-resources-planning-toolbox/detail/crop-water-and-irrigation-requirements-program-of-fao-%28cropwat%29/en)
- [Türkiye Ministry of Agriculture rural development portal](https://kirsalkalkinma.tarimorman.gov.tr/)

Antes de implementar, se deben registrar la persona responsable del mantenimiento y una persona revisora independiente. Preparado con ayuda de IA; las preguntas de investigación y los objetivos de aceptación son propuestas, no resultados.

Licencia de software predeterminada de HCC: AGPL-3.0. Los modelos, conjuntos de datos y recursos importados pueden tener otras licencias y permisos. No se han copiado código ni datos de terceros.
