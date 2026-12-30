# AN-00 · Acta de ratificación

30 de diciembre de 2026. AN-00 queda consolidada documentalmente con ocho reservas abiertas. Esta acta sustituye únicamente el estado pendiente de las nueve decisiones del corte original. La aclaración del titular confirma D06 a D09 en A.

| Decisión | Opción ratificada | Alcance |
|---|---|---|
| AN-D01 | B | Crear una variante independiente desde ANR 4.1.0.0. Identidad propia pendiente de definir. Mantener BL01 como referencia histórica. |
| AN-D02 | A | Mantener protección documental por SHA y manifiestos. |
| AN-D03 | A | Priorizar integridad de partidas y CRP antes de funciones nuevas, manteniendo inicialmente el formato histórico. |
| AN-D04 | A | Exigir estado de carga válido antes de aceptar guardados y restauración exclusiva de cada operación del editor. |
| AN-D05 | A | Mantener TM:PE obligatorio durante la estabilización y las integraciones opcionales condicionadas. |
| AN-D06 | A | Distinguir parches críticos por escena de integraciones opcionales. Impedir declarar disponibilidad si falla uno crítico. |
| AN-D07 | A | Usar solo material sintético o propio de confianza en futuras pruebas y diferir la distribución hasta aclarar scripts y terceros. |
| AN-D08 | A | Priorizar Windows, juego 1.21.2-f5, net35 y compilación aislada sin despliegue automático. |
| AN-D09 | A | Mantener AN y AIN separados y posponer su integración hasta estabilizar los contratos. |

La independencia se adopta desde esta acta. No hay nombre nuevo aprobado, migración de identificadores, publicación, cambio de rama predeterminada ni autorización para modificar TM:PE. Su revisión futura queda como posibilidad. AN-01 se autoriza para diagnóstico sin cambios funcionales ni despliegues.

## Contratos de conservación

Se transcriben los doce contratos de BL01 literalmente. Su conservación documental no constituye un resultado de prueba.

| ID | Flujo y evidencia | Comportamiento que se debe verificar |
|---|---|---|
| C01 | LifeCycle/UserMod.cs → ConflictGuard.cs → LifeCycle.cs | Una sola instancia admitida. Una versión rechazada no debe modificar redes. Desactivar y reactivar sin duplicar eventos. |
| C02 | Patches/LoadingWrapperPatch.cs → LifeCycle.cs 213–329 → KC/Patches/HarmonyUtil.cs | Distinguir precarga, partida y editor. Retirar parches al salir. Diferenciar omisión opcional de fallo obligatorio. |
| C03 | LifeCycle/SerializableDataExtension.cs 14–49 → Manager/NetworkExtensionManager.cs 64–155 | Conservar clave AdaptiveRoads, versión, orden de segmentos, extremos, nodos, carriles no vacíos y datos desde 3.8. Distinguir ausencia de datos de lectura inválida. |
| C04 | Data/NetworkExtensions/NetSegmentExt.cs 38–43 y Data/Flags/UserData.cs 79–80 | Conservar flags personalizados, valores nulos, vacíos y no vacíos, sin afectar flags ajenos. |
| C05 | LifeCycle/AssetDataExtension.cs 32–128 → Data/AssetData.cs 145–218 | Guardar y reabrir CRP, verificar las cinco elevaciones, restaurar estado de edición y respetar modo vanilla. |
| C06 | Manager/NetInfoExtension/Flags.cs 226–263 y Patches/Node | Validar tags vacíos, coincidencias parciales, Bend, Custom, Direct Connect y circulación LHT/RHT. |
| C07 | Manager/NetworkExtensionManager.cs 325–510 | Preservar actualizaciones selectivas de nodos y segmentos. Contrastar resultados incrementales con un recálculo de referencia. |
| C08 | Manager/TrackManager.cs y Data/NetworkExtensions/LaneTransition.cs | Mantener geometría, visibilidad y transiciones al variar distancia y orientación. Revisar alta y baja del gestor de renderizado. |
| C09 | LifeCycle/LifeCycle.cs 35–90, 233–329 y Manager/NetworkExtensionManager.cs | Validar carga anticipada o tardía de TM:PE, desconexión y segunda carga sin eventos duplicados. |
| C10 | NSInterface/ANImplementation.cs 82–124 | Verificar Network Skins, pipeta y Network Anarchy presente o ausente. El parche opcional comprueba la forma de los miembros antes de habilitarse. |
| C11 | Patches/RoadEditor, DTO y FbxUtil/FbxConverter.cs | Importar desde otra red, clonar y editar sin cambiar el original. Verificar ida y vuelta XML de Flags2. |
| C12 | CustomScript/ExpressionWrapper.cs 35–52 y ScriptCompiler.cs 28–63 | Identificar expresiones integradas antes de decidir una política de confianza. Preservar diagnóstico de incompatibilidad y evitar pérdidas silenciosas. |

## Continuidad

Las ocho reservas de Reservas.tsv permanecen abiertas con los criterios originales. BL01 sigue protegido por SHA y manifiestos, sin etiqueta Git. El archivo histórico AN-00_BL01.zip conserva también las propuestas anteriores a la ratificación. Para interpretar las decisiones prevalece la presente acta.
