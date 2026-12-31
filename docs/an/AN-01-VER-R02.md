# AN-01-VER-R02 · Adopción del SDK y preparación de compilación aislada

Fecha 2026-12-31. Base AN-00-BL01, 7eaf26733f549a8b4bd81334cdda7d7e33126c23; KianCommons 9edb71664bfc333cd6aecca6f503d187e58b58ea. Rama build/an-01-ver-r02-sdk10 directamente desde BL01. La rama documental docs/an-00-an-01 y PR #1 quedan independientes y abiertos. Las nueve decisiones, doce contratos y ocho reservas del acta AN-00_RAT se mantienen. R01 (compilación aislada) sigue abierta. No se dispone de MSBuild ni de las DLL del juego en el ejecutor de esta auditoría.

## Cambio y pruebas

- global.json selecciona el SDK estable 10.0.405 sin avance automático a otra versión.
- build/ANR.CoreCompile.generated.targets se regeneró con el generador original de BL01 sobre el archivo de Roslyn 10.0.405 aportado por el titular. SHA-256 fuente a1c9c8bc54d3443e3a3a918e7384f2a8d4593534e096c5930d0cf96fb628b8f1. SHA-256 del nuevo override 3d8034400ba317d60f96752bae68b949c48829d77ba8eca0d913c509a85671e5 para sus bytes Git. Override original f62727dfc4838397b910bd66f57d80cd62f39e1d6c1f54f8979f814aee450e85. Dos regeneraciones coincidentes. Las 8090 posiciones de bytes son idénticas al original al sustituir exclusivamente la huella de la fuente. No se cambió el generador ni sus controles.
- Se comprobó el preflight original bajo CI=true. Cinco expectativas satisfechas: SDK 10 con nueva huella en Debug/Fixed/4.1.0.0 aceptado; SDK 10 con huella antigua rechazado; SDK 9 con nueva huella rechazado; modalidad Blocked rechazada; configuración Release rechazada.
- Los tres proyectos mantienen net35. No se migran paquetes, DLL, código funcional, submódulos ni identificadores del mod. No se suben archivos propietarios ni rutas privadas.
- La selección SDK por global.json está pendiente de comprobación efectiva con dotnet CLI en Windows. No se certifica compilación, reproducción binaria, restauración NuGet, resolución de referencias o funcionamiento del juego.

## Preparación para AN-01-VER-R03 (pendiente de autorización)

Usar un clon desechable de la rama técnica, distinto de cualquier instalación de Steam, repositorio de trabajo habitual y carpeta de Mods. Inicializar el submódulo con su commit fijado. No copiar configuraciones privadas ni el registro de versiones. Realizar las comprobaciones en un proceso PowerShell nuevo, sin privilegios administrativos, con Python 3.11 o superior y Git. Para la ejecución posterior, garantizar mediante permisos del entorno que no se pueda escribir en Mods, Workshop o destinos de distribución. Un proceso que carezca de aislamiento de escritura no satisface R01.

Desde el clon, comprobar el SDK efectivo, ambos commits y limpieza. La referencia del submódulo debe corresponder exactamente al gitlink, verificando también su repositorio propio. No basta con git rev-parse desde un directorio vacío. Confirmar que no haya configuración local heredada.

```powershell
git rev-parse HEAD
git submodule status --recursive
git -C AdaptiveRoads/KianCommons rev-parse --show-toplevel
git -C AdaptiveRoads/KianCommons rev-parse HEAD
git status --porcelain --ignore-submodules=none
Test-Path build/ANR.Local.props
dotnet --version
python --version
```

Debe obtenerse SDK 10.0.405, KC 9edb71664bfc333cd6aecca6f503d187e58b58ea, estado limpio y ANR.Local.props ausente. Contrastar el HEAD con la rama técnica publicada. Comprobar el hash del archivo real de Roslyn, no el hash de csc.dll. Copiar las cinco DLL del juego verificadas por el inventario a una carpeta privada de referencias fuera del árbol Git. Mantener las referencias instaladas y los destinos originales sin cambios.

Para la comprobación de propiedades, adaptar las dos rutas de ejemplo a carpetas privadas fuera del clon. La variable refs debe contener las cinco DLL de la misma instalación. La carpeta isolated debe existir, ser desechable y ajena al juego y a Steam. No ejecutar todavía restore ni build.

```powershell
$refs = 'D:\AN-LAB\references'
$isolated = 'D:\AN-LAB\sandbox'
$env:CI = 'true'
$project = 'AdaptiveRoads/AdaptiveRoads.csproj'
$options = @(
    '-p:Configuration=Debug'
    '-p:ANRVersionAllocationMode=Fixed'
    '-p:ANRCIVersion=4.1.0.0'
    '-p:ANRLocalDeployEnabled=false'
    '-p:ANRLocalZipEnabled=false'
    '-p:ANRArchiveEnabled=false'
    '-p:ContentID='
    "-p:ManagedDLLPath=$refs"
    "-p:SteamPath=$isolated"
    "-p:DeployDir=$isolated"
    "-p:ANRArchiveRoot=$isolated"
)
dotnet msbuild $project @options '-getProperty:NETCoreSdkVersion,TargetFramework,_ANRCI,_ANRManaged,_ANRLegacy,ANRVersionAllocationMode,ANRCIVersion,ANRLocalDeployEnabled,ANRLocalZipEnabled,ANRArchiveEnabled,ContentID,ManagedDLLPath,ANRCoreCompileSource,ANRCoreCompileSHA256'
```

Verificar todas las propiedades antes de pasar al ensayo. Deben ser verdaderos _ANRCI y _ANRManaged; _ANRLegacy debe estar vacío o inactivo; net35 debe permanecer intacto; el archivo CoreCompile que se resuelva debe ser el del SDK fijado y coincidir por SHA-256; los tres indicadores de distribución deben ser false. Revisar cualquier referencia resuelta fuera del conjunto previsto. Contrastar versión exacta del juego desde su menú principal.

Solo después de aprobar esas comprobaciones y de autorizar el ensayo, la invocación prevista es dotnet build con las mismas opciones, desde una copia limpia y con caché NuGet privada. No usar Release, Workshop, Clean, Rebuild ni asignaciones globales de Version/AssemblyVersion. Capturar los resultados fuera del repositorio. Para resolver R01 se requieren dos compilaciones limpias independientes, referencias resueltas, evidencia de captura, hashes de binarios y verificación de que no hubo escrituras sobre instalaciones. La propiedad Deterministic=false impide anticipar igualdad binaria.

Fin de R02. No se ejecutó la compilación ni se alteró el juego.
