1- Login con numero de control como acceso (Falta mas diseño front)
![[{A4BEB566-9894-4683-970B-BB1FB4644A00}.png]]

Codigo:
![[{5344B910-B385-4932-A37C-64F12CE982F2}.png]]
![[{774645A3-1BD7-453B-8A55-BD858E1274C4}.png]]

BASE DE LAS PAGINAS:
CODIGO:
![[{37F63A05-423D-497E-81E7-03768A169EC0}.png]]
![[{C165EE2A-73BD-4BFB-96ED-18E8891474DB}.png]]
![[{3ABFA54B-E09E-4BB5-9907-622D9396DAD6}.png]]
![[{FCEBF5A8-7680-4FEA-A561-0FA0C94EF855}.png]]

3- PAGINA VOTACION (Falta agregar candidatos, funcion de voto como transaccion, mejorar diseño)
![[{BCD61BA4-33A1-472D-8FC7-8BFAADC40721}.png]]

CODIGO:
![[{904F1249-828C-4D3C-B442-E4B3401F4642}.png]]
![[{B1055C42-54D2-419E-816B-C6A23D7C5A9F}.png]]
![[{C5C58136-6677-4B87-B03D-FD7B96501D5C}.png]]

4- PAGINA RESULTADOS (Implementacion de candidatos, Interfaz dinamica para ver los votos en total en cada card de los canditatos, mejorar diseño):
![[{9B52FFA5-2A29-4D7F-BD7C-E23A40391E9A}.png]]
CODIGO:
![[{F3E8BE0C-719F-4D27-AC05-B2F86F7C3FC6}.png]]
![[{7651DFD6-3A04-44C2-B4D0-15C2C9087E60}.png]]
![[{8DC45290-B1C7-4A0E-A389-53B52B8DA9B4}.png]]
4- PAGINA TRANSACCIONES BLOCKCHAIN (Implementacion de Algorand, ver la transparencia en las transacciones, mejorar diseño)
![[{E46EC050-3132-498D-BC71-B60C259F0C8B}.png]]
CODIGO:
![[{46E5847E-D01D-4499-973D-BAE4FB580873}.png]]
![[{7D5FC6CD-1987-495A-92DA-9E451823BB1A}.png]]
![[{747FC771-95D3-41CB-BD5C-6274FB54BB68}.png]]

5- PAGINA PARA IMPORTAR CSV (Solo se visualiza para admin)
![[{D8E9F859-813F-4853-96F7-3D345B7368BF}.png]]

![[{2FF6BA23-72CE-4CD6-917C-4A1422F78998}.png]]

6- PAGINA PARA CAMBIAR DE ARCHIVO CSV
![[{45898568-2936-44A4-B301-BF9557F9046C}.png]]


En Models.py permitir desvincular candidato y anular la referencia tras registro on-chain
![[{DF210B2C-6C35-4B7D-BA4E-630B36CA69D8}.png]]

Se importa votaciones a VotacionCESA
![[{8E2AB256-EBB7-4C71-B6C4-88BE6317EAFC}.png]]

Reader de algorand para leer resultados en algorand
![[{9F56859A-554E-4CBD-8A2E-4BF9AD48709A}.png]]


Se importa el reader algorand en views.py

![[{FA6EAE22-E7E5-475D-ACDC-FF2E6710B15C}.png]]

Implementacion de algorand
![[{2594E4C1-FDA3-457B-ACCD-7F195ADFF179}.png]]

auth_backends.py esté registrado en la blockchain si [settings.REQUIRE_BLOCKCHAIN_REGISTRATION = True](vscode-file://vscode-app/c:/Users/jessu/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)).
![[{B70A2A94-D7FF-4309-BB5B-940801CD103E}.png]]

Creaccion de archivo blockchain
![[{558B8370-E48A-4CE9-BA8C-F34F46081980}.png]]

Registro de voto en blockchain con hash
![[{E0D5786C-F3FB-411E-9B6F-C95980AFC612}.png]]

Numero de control = username
![[{A4E561BB-1F63-4CF5-95FC-701A4D76C5C5}.png]]

Implementacion de Algorand para el smart contract
![[{E6A6B4C7-D4E2-48DB-9810-23B280372295}.png]]![[{DC095599-6CF7-46AB-AE01-E5ADFEF15BFA}.png]]
Algorand con sandbox
![[{C21E7639-9570-4D95-8B9E-EE3B0D8A9348}.png]]
address cotidianamente :4001
![[{5D7C7160-F604-431E-9462-66286224B4EE}.png]]
![[{08F35996-3085-416F-9837-D15832006D50}.png]]
![[{A2CC16D9-BD6A-407B-882A-45B41EA3EF79}.png]]
![[{96B10B7E-6DDC-4BE7-BADA-481515D865F7}.png]]

CREACION DE PAGINAS PARA CREAR USUARIO, VOTANTE Y PLANILLAS
![[{0585E6B3-5491-41C1-8977-CC7F21FBA0C2}.png]]
![[{8D2ACFFE-92BD-4E66-91D2-F140AA13918B}.png]]
![[{6200ED1B-FD0D-4768-9DB5-07005851B53C}.png]]
![[{DAB77831-95CF-447B-8634-0B1CE7C969C1}.png]]
![[{398F36B3-D6DA-48D4-AD12-0C151FA0731A}.png]]
![[{67F0F0B1-5337-45DF-BF91-C01833FF8674}.png]]
![[{47945734-458B-4940-8455-ACE29777E930}.png]]

INTERFACES ADMIN
CREAR USUARIO
![[{66B04AA6-F10D-4E49-AA73-2CE369673423}.png]]
CODIGO:
![[{C209E362-A224-4CA6-843B-BF09C0B3844E}.png]]

CREAR VOTANTE:
![[{45982F5D-E0B9-4990-BC83-BB4EFC467B59}.png]]
CODIGO:
![[{D93CE5D4-9C62-4ACB-8117-24234BC90FD5}.png]]

CREAR PLANILLA
![[{ED12BA09-CE85-489D-AE25-852D6C3146E6}.png]]
CODIGO:
![[{5C58B341-3E7C-46BB-A1BB-283C823AC795}.png]]
![[{4729634B-4227-4882-824A-369130BEED0C}.png]]
![[{248DF434-AB51-4A86-AF33-A0F565E1C168}.png]]

VISTA FINAL DEL PROYECTO CON DJANGO Y ALGORAND:

LOGIN:
![[{51753B50-1F71-48EA-A6FB-ED855C31D907}.png]]

VOTAR:
![[{1E6219CD-A9A5-4035-8299-A915CE85A198}.png]]
![[{6C5E4678-E826-4055-A4DB-79216465E6E8}.png]]
![[{4B27841C-1F9A-49DD-9C93-DE7460FF133C}.png]]

BLOCKCHAIN CON LAS TRANSACCIONES
![[{09058E75-953A-4FF6-8F64-15723EDAC634}.png]]

PETICIONES EN EL RUNSERVER
![[{1AEA446B-E591-4839-A19B-F4162CCAFC03}.png]]
![[{987D3D27-3BD2-4C30-8610-13493836AA3B}.png]]



INFORMACION TOTALMENTE DINAMICA, UN VOTO POR USUARIO POR CANDIDATURAS, TRANSPARENTE EN RESULTADOS, VOTO TOTALMENTE ANONIMO.

1. Objetivo

- Plataforma web para gestionar votaciones electrónicas con interfaz administrativa y de usuario.
- Garantizar transparencia del proceso electoral mediante registros auditable en blockchain y preservar el anonimato del votante.

2. Implementación de Algorand

- Cada voto se registra mediante una transacción en Algorand que incluye solo el payload (por ejemplo: election_id, candidate_id) en el campo "note" o en una estructura equivalente; no se almacenan datos personales del votante en la transacción.
- Integración realiza el envío de transacciones hacia la red (o simula el envío si no está disponible el entorno de Algorand); también se intenta recuperar recuentos desde un Indexer cuando está accesible.
- El proyecto mantiene registros locales (OnChainRecord) con txid/metadata para auditoría y conciliación con la cadena.

3. Transparencia y anonimato

- Transparencia: todas las transacciones relevantes (txid y payload) son recuperables y verificables públicamente; la aplicación muestra un explorador y estadísticas basadas en datos on‑chain o en registros auditables.
- Anonimato: las transacciones on‑chain no contienen identificadores personales del votante; la aplicación asocia internamente el acto de votar a un usuario en la base de datos, pero la evidencia pública solo muestra el voto agregado (no la identidad).

4. Funcionalidades principales del sitio web

- Autenticación de usuarios y verificación de votantes.
- Interfaz para listar candidaturas, ver detalles y confirmar voto mediante un modal interactivo.
- APIs para emitir votos y consultar estados (votos por candidato, total, registros blockchain).
- Páginas para resultados agregados (gráficas/barras) y un explorador básico de transacciones registradas por la aplicación.
- Paneles administrativos para crear usuarios, registrar votantes y gestionar planillas.

5. Flujo operativo (resumen)

- Votante autenticado elige una planilla → petición POST a la API de voto → registro interno en BD (auditable) → envío de transacción a Algorand (nota con payload) → OnChainRecord con txid guardado → resultados se actualizan desde Indexer o registros locales.

6. Configuración y despliegue (nota breve)

- Variables de conexión a Algorand y credenciales se configuran en el archivo de settings / variables de entorno.
- En entornos de pruebas la integración puede simular transacciones; en producción debe habilitarse Indexer y cuenta de envío correctamente configurada.

7. Beneficios y consideraciones

- Beneficios: mayor trazabilidad y posibilidad de auditoría pública, reducción de manipulación centralizada de resultados.
- Consideraciones: la auditoría completa requiere acceso a Indexer o reconciliación periódica entre registros locales y la cadena; la protección de claves y la correcta configuración de la cuenta que envía transacciones son críticas para seguridad.