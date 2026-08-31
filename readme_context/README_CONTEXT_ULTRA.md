# PROJECT EVIDENCE CONTEXT
PROJECT=target
FILES=11377
GENERATED=2026-08-31T01:32:30.620489

## EVIDENCE_POLICY

This context contains repository evidence.
Signals are not guaranteed business features.
Do not infer unsupported functionality.
Prefer explicit files, dependencies and source evidence.
If evidence is insufficient, omit the claim.

## STACK
LANG=JSON,HTML,JavaScript,YAML,CSS
TECH=Leaflet[low],Node.js[medium]

## STRUCTURE
ROOTS=registro_organismo2_all(1041),registro_organismo2_detalle2(1040),remuneraciones_organismo2_all(1040),personas_organismo2_all(1039),rutUnico_organismo2(1038),registro_organismo2(1038),remuneracion_organismo2(1038),registro_organismo2_edad(1022),registro_organismo2_profesion(1022),registro_organismo2_sexo(1022),remuneracion_organismo(978),index(41),data(4),archivo_rutUnico.json(1),comunas.geojson(1),.gitattributes(1),archivo4.json(1),archivo.json(1),archivo3.json(1),archivo_remuneracionBruta2.json(1),regiones.js(1),comunas.js(1),archivo_remuneracionBruta.json(1),analisis_comunal.html(1),archivo2.json(1),script(1),.github(1)

## KEY_FILES
.github/workflows/readme.yml,index/config/municipal.js

## CAPABILITY_SIGNALS
Autenticación [confidence=low]
  auth [index/landing_transparencia.html:641]
Mapas / cartografía [confidence=medium]
  leaflet [analisis_comunal.html:663]
  mapa [analisis_comunal.html:417]
  mapa [index/inicio_out2.html:729]
  mapa [index/diferencia1.html:764]
  mapa [index/remuneracion_bruta2.html:700]
  mapa [index/inicio copy.html:758]
  mapa [index/inicio_in2.html:748]
  mapa [index/registro/registro1.html:1095]
Exportación [confidence=medium]
  csv [analisis_comunal.html:317]
  xlsx [analisis_comunal.html:1297]
  csv [index/registro_agrupado1.html:462]
  csv [index/inicio_out2.html:426]
  csv [index/diferencia1.html:462]
  csv [index/inicio_out1.html:462]
  export [index/landing_transparencia.html:1042]
  csv [index/inicio_registro1.html:361]
Carga de archivos [confidence=medium]
  document [analisis_comunal.html:858]
  document [registro_organismo2_profesion/AD023.json:510]
  document [registro_organismo2_profesion/AN003.json:510]
  document [registro_organismo2_all/AD023.json:2530]
  document [registro_organismo2_all/AN003.json:1214]
  file [index/registro_agrupado1.html:848]
  document [index/registro_agrupado1.html:698]
  file [index/inicio_out2.html:929]
Reportes / analítica [confidence=medium]
  estadistica [archivo.json:8943]
  estadistica [archivo3.json:9411]
  estadistica [archivo2.json:9390]
  estadistica [registro_organismo2_edad/AH007.json:3]
  estadistica [remuneracion_organismo/AH007.json:3]
  estadistica [script/organismoDiccionario.js:498]
  estadistica [rutUnico_organismo2/AH007.json:3]
  estadistica [registro_organismo2_profesion/AH007.json:3]

## DEPLOYMENT_FILES
.github/workflows/readme.yml

## README_RULES

Generate README.md only from repository evidence.
Do not invent features.
Do not invent technologies.
Do not invent endpoints.
Do not invent database tables.
Do not invent environment variables.
Do not invent commands.
Do not infer production architecture from filenames alone.
Treat capability signals as signals, not confirmed features.
Prefer explicit source evidence.
Omit unsupported sections.