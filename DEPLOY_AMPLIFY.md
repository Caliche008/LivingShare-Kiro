# LivingShare — rama de endurecimiento y Hosting

Amplify Hosting aloja Next.js (SSR, artefacto .next). Firebase Auth/Firestore/Storage y Functions de Stripe siguen siendo externos; no se migran ni se aprovisionan en AWS. Configura las seis variables públicas NEXT_PUBLIC_FIREBASE_* usando un proyecto Firebase de prueba y mantén NEXT_PUBLIC_FUNCTIONS_ENABLED=false hasta validar el backend. Las claves secretas de Stripe se mantienen exclusivamente en Secret Manager de Functions.

## Seguridad y compatibilidad

- Crear cuenta sólo asigna resident. No se permite reasignar propietario desde el cliente. Sólo el propietario modifica la lista de gestores.
- El reparto escribe residentIds en el documento de factura en el mismo batch; los participantes sólo pueden leer facturas a las que fueron asignados. Facturas antiguas sin este campo quedan restringidas a gestores hasta un backfill revisado desde Admin SDK. No se ha migrado ningún dato existente.
- Las facturas repartidas no pueden editarse desde el cliente. Las participaciones se consultan por residente; los gestores no leen pagos privados de otros usuarios directamente.
- Los adjuntos nuevos se guardan por ruta privada y se descargan con SDK autenticado (configurar CORS de Storage únicamente para el origen aprobado). Los adjuntos históricos con enlaces bearer requieren revocación de tokens y migración controlada; no se exponen en la nueva interfaz. Los gestores de la propiedad son los únicos autorizados para comprobantes.
- La moneda permanece MXN (formato del MVP histórico); la elección de COP o conversión requiere confirmación y migración de importes. Se rechaza moneda distinta, importe inválido y versión de reparto obsoleta. No habilitar pagos reales hasta validar concurrencia de webhooks, conciliación y reembolsos.

## Validación y publicación

Desde Node 22: npm ci; npm test -- --runInBand; npm run build. En functions: npm install; npm test -- --runInBand; npm run build. Ejecuta emuladores Auth, Firestore y Storage: probar aislamiento entre dos propiedades, un participante y un no participante; probar que una cuenta nueva no escale roles y que un gestor no pueda modificar importe después del reparto. Prueba el checkout con Stripe en modo test, moneda y versiones inválidas; usar datos sintéticos.

En Amplify Hosting conecta únicamente esta rama a un ambiente de prueba, selecciona Node 22 y el build spec. Antes de conectar revisa costes/auto-build; no se ha desplegado ni aplicado ninguna regla a Firebase. No publicar datos reales hasta que pruebas y revisión de migración sean satisfactorias.
