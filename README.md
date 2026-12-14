# 🌱 Informática y Protección Medioambiental
![Tema](https://img.shields.io/badge/tema-protecci%C3%B3n%20mediambiental-brightgreen)
![Ciclo](https://img.shields.io/badge/ciclo-ASIR-blue)
![Uso](https://img.shields.io/badge/uso-educativo-orange)


![Centro de datos y servidores](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&q=80)

---

## 📑 Índice

1. [Introducción](#1-introducción)
2. [¿Qué es la contaminación ambiental?](#2-qué-es-la-contaminación-ambiental)
3. [Residuos informáticos (RAEE)](#3-residuos-informáticos-raee)
4. [Obsolescencia programada](#4-obsolescencia-programada)
5. [Informática ecológica (Green IT)](#5-informática-ecológica-green-it)
6. [Buenas prácticas en el puesto y en el CPD](#6-buenas-prácticas-en-el-puesto-y-en-el-cpd)
7. [Caso práctico: reducir la huella ambiental en un departamento TI](#7-caso-práctico-reducir-la-huella-ambiental-en-un-departamento-ti)
8. [Referencias y enlaces útiles](#8-referencias-y-enlaces-útiles)
9. [Uso de herramientas de IA](#9-uso-de-herramientas-de-ia)

---

## 1. Introducción

El desarrollo y el uso masivo de equipos informáticos, redes, centros de datos y servicios en la nube han transformado nuestra forma de trabajar y comunicarnos, pero también tienen una huella ambiental real. Fabricar hardware requiere materias primas, energía y agua; mantener infraestructuras activas consume electricidad; y desechar equipos obsoletos genera residuos complejos.

Desde el perfil de **Administración de Sistemas Informáticos en Red (ASIR)**, el impacto ambiental no depende solo de reciclar un monitor al final de su vida útil, sino también de cómo se dimensionan los servidores, se gestiona la energía, se alarga la vida de los equipos y se planifican las renovaciones tecnológicas.

```mermaid
flowchart TD
    A[Tecnologías de la Información] --> B[Extracción de materias primas y fabricación]
    A --> C[Consumo eléctrico en uso y CPD]
    A --> D[Generación de residuos RAEE]
    B --> E[Huella ambiental]
    C --> E
    D --> E
    E --> F[Estrategia Green IT y economía circular]
```

---

## 2. ¿Qué es la contaminación ambiental?

Se entiende por **contaminación ambiental** la introducción o presencia en el entorno (aire, agua, suelo o entorno acústico/lumínico) de sustancias, energía o formas de alteración perjudiciales para los ecosistemas, la biodiversidad y la salud humana.

En el sector tecnológico, esta contaminación aparece en distintas etapas:

- **Extracción y procesado de materiales:** minería de metales y minerales (como cobre, aluminio, litio, cobalto o tierras raras), que puede alterar suelos, acuíferos y entornos locales.
- **Generación eléctrica:** el funcionamiento continuo de ordenadores, switches, routers, sistemas de refrigeración y centros de proceso de datos (CPD) demanda electricidad que, según el mix energético, conlleva emisiones de gases de efecto invernadero.
- **Gestión inadecuada de residuos:** el abandono o tratamiento incorrecto de aparatos eléctricos y electrónicos puede liberar sustancias peligrosas al suelo y al agua.

---

## 3. Residuos informáticos (RAEE)

Los **Residuos de Aparatos Eléctricos y Electrónicos (RAEE)** son todos aquellos equipos que funcionan con corriente eléctrica o campos electromagnéticos (y sus componentes, consumibles y subconjuntos) que pasan a ser residuos cuando se desechan.

### 3.1 Ejemplos habituales en informática

- Ordenadores de sobremesa, portátiles, monitores, tablets y smartphones.
- Impresoras, escáneres, proyectores y periféricos.
- Equipos de red y servidor: *switches*, *routers*, puntos de acceso, servidores en rack, SAIs y baterías.
- Cables, cargadores, unidades de almacenamiento y placas electrónicas.

### 3.2 Riesgos y gestión responsable

| Aspecto | Riesgo si se gestionan mal | Buena práctica |
|---|---|---|
| **Sustancias peligrosas** | Metales pesados, retardantes de llama o componentes de baterías pueden contaminar suelo y agua | Entregar siempre en puntos limpios o gestores autorizados de RAEE |
| **Datos sensibles** | Fuga de información corporativa o personal en discos y memorias | Borrado seguro o destrucción física certificada del almacenamiento antes de desechar |
| **Reutilización** | Descartar equipos aún válidos por falta de mantenimiento o actualización | Reacondicionar, donar o reutilizar piezas compatibles cuando sea seguro y viable |

![Residuos electrónicos y componentes informáticos](https://images.unsplash.com/photo-1550009158-9ebf69173e03?auto=format&fit=crop&w=1200&q=80)

---

## 4. Obsolescencia programada

La **obsolescencia programada** consiste en diseñar, fabricar o limitar un producto (a nivel de hardware, software o consumibles) para que quede obsoleto, deje de funcionar o pierda rendimiento o soporte antes de lo que sería técnicamente posible.

### 4.1 Tipos frecuentes en el entorno tecnológico

- **Obsolescencia funcional o de hardware:** componentes difíciles o imposibles de reparar, sustituir o ampliar (baterías pegadas, memoria soldada sin opción de ampliación, falta de repuestos).
- **Obsolescencia de software:** sistemas operativos, drivers o aplicaciones que exigen más recursos sin aportar mejoras necesarias para la tarea, o que dejan de recibir actualizaciones de seguridad pese a que el hardware sigue funcionando.
- **Obsolescencia percibida o comercial:** cambios estéticos o tendencias de mercado que impulsan a cambiar de equipo sin necesidad real.

### 4.2 Cómo combatirla desde la administración de sistemas

- Mantener equipos bien refrigerados y limpios para prolongar su vida útil.
- Apostar por sistemas operativos y software ligeros o con soporte a largo plazo (LTS) cuando encaje con el servicio.
- Evaluar la ampliación de memoria RAM o el cambio a SSD antes de dar de baja un equipo.
- Planificar compras priorizando durabilidad, reparabilidad y disponibilidad de repuestos.

![Placa base y componentes de hardware](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1200&q=80)

---

## 5. Informática ecológica (Green IT)

La **informática ecológica** o **Green IT** es el conjunto de estrategias, técnicas y hábitos orientados a diseñar, fabricar, operar y desechar sistemas informáticos minimizando su impacto ambiental y maximizando su eficiencia energética y material.

```mermaid
flowchart LR
    A[Comprar con criterio] --> B[Usar y optimizar energía]
    B --> C[Mantener y prolongar vida útil]
    C --> D[Reutilizar o reciclar en RAEE]
    D --> A
```

Pilares principales de **Green IT**:

1. **Eficiencia energética:** reducir el consumo eléctrico sin perder disponibilidad ni rendimiento.
2. **Virtualización y consolidación:** aprovechar mejor el hardware físico ejecutando varias máquinas virtuales o contenedores en menos servidores en lugar de tener máquinas infrautilizadas.
3. **Economía circular:** reducir residuos, reutilizar equipos y reciclar materiales valiosos.
4. **Compra verde:** valorar criterios de eficiencia energética, certificaciones ambientales, durabilidad y gestión responsable del ciclo de vida.

---

## 6. Buenas prácticas en el puesto y en el CPD

### 6.1 En el puesto de trabajo

- Activar modos de suspensión o apagado automático tras periodos de inactividad.
- Ajustar el brillo de las pantallas a un nivel adecuado y apagar monitores al ausentarse si no se usan.
- Apagar equipos y regletas al finalizar la jornada cuando no deban permanecer encendidos.
- Imprimir solo cuando sea necesario y configurar impresión a doble cara y en blanco y negro por defecto.

### 6.2 En salas técnicas y CPD

- **Orden del cableado y flujo de aire:** evitar obstrucciones en los flujos de aire frío y caliente para que la climatización no trabaje de más.
- **Ajuste de temperatura:** evitar consignas excesivamente bajas si el fabricante del hardware admite rangos superiores seguros.
- **Limpieza y control de carga:** retirar equipos en desuso que consumen energía sin prestar servicio y revisar el estado de baterías y SAIs.

---

## 7. Caso práctico: reducir la huella ambiental en un departamento TI

**Situación inicial:** una pyme cuenta con varios ordenadores de sobremesa antiguos que van lentos, torres de oficina que quedan encendidas toda la noche sin tareas programadas y un pequeño armario de red con equipos antiguos de bajo uso.

| Medida propuesta | Impacto ambiental esperado | Ventaja adicional para el departamento |
|---|---|---|
| Sustituir discos mecánicos antiguos por SSD y ampliar RAM en equipos válidos | Reduce el consumo del equipo y evita fabricar/desechar ordenadores completos a corto plazo | Mejora el rendimiento percibido por los usuarios |
| Configurar suspensión/apagado nocturno y políticas de energía | Disminuye el consumo eléctrico fuera de horario laboral | Menor factura eléctrica y menor desgaste térmico |
| Consolidar servicios en menos máquinas virtuales y retirar hardware en desuso | Reduce consumo eléctrico y calor disipado | Infraestructura más limpia, ordenada y fácil de mantener |
| Canalizar y entregar equipos averiados/obsoletos en puntos RAEE autorizados | Evita contaminación y recupera materiales | Cumplimiento normativo y trazabilidad de residuos |

![Energía e infraestructuras tecnológicas](https://images.unsplash.com/photo-1509391366360-2e959784a276?auto=format&fit=crop&w=1200&q=80)

---

## 8. Referencias y enlaces útiles

- [Ministerio para la Transición Ecológica y el Reto Demográfico (MITECO) – Residuos de aparatos eléctricos y electrónicos (RAEE)](https://www.miteco.gob.es/)
- [Real Decreto 110/2015, sobre residuos de aparatos eléctricos y electrónicos (BOE)](https://www.boe.es/buscar/act.php?id=BOE-A-2015-1762)
- [Instituto Nacional de Seguridad y Salud en el Trabajo (INSST)](https://www.insst.es/)
- [Agencia Europea de Medio Ambiente (EEA)](https://www.eea.europa.eu/)

---

## 9. Uso de herramientas de IA

Para redactar y estructurar este documento se ha utilizado inteligencia artificial como apoyo de organización y borrador, contrastando y reelaborando posteriormente los contenidos con fuentes oficiales y criterios del ciclo ASIR.

