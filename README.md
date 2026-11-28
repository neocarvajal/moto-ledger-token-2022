# MotoLedger

**Fidelización de clientes con Solana y Token-2022, integrada en la gestión de concesionarios y motocicletas.**

<p align="center">
  <img src="assets/moto-ledger-token-2022.png" alt="Dashboard de MotoLedger" width="100%">
</p>

MotoLedger demuestra un programa de recompensas on-chain para concesionarios: cada negocio configura su propio mint Token-2022, los clientes reciben puntos por compras verificadas y pueden utilizarlos para canjear servicios. La emisión y la quema se ejecutan en Solana; la aplicación coordina las cuentas y las firmas del concesionario y del comprador.

> **Red:** Solana Devnet  
> **Programa:** [64dHKqRTBciEidqLJqCvTWEGWkR1QqyYDZgomMt9AWCj](https://explorer.solana.com/address/64dHKqRTBciEidqLJqCvTWEGWkR1QqyYDZgomMt9AWCj?cluster=devnet)  
> **Aplicación:** [moto-ledger-token-2022.vercel.app](https://moto-ledger-token-2022.vercel.app/)

## Fidelización con Token-2022

Cada concesionario configura un programa independiente de fidelización y su propio mint Token-2022.

- **Puntos no transferibles:** mint con 0 decimales y extensión `NonTransferable`.
- **Recompensa por compra:** el owner define una cantidad fija de puntos por venta.
- **Emisión controlada:** solo una venta válida puede generar su recibo `PuntosVenta`; la PDA derivada de la venta evita emitir la recompensa dos veces.
- **Wallet del comprador:** se vincula después de una primera compra y requiere la firma del comprador y la autorización del owner.
- **Canje con quema:** el comprador firma para autorizar el burn de puntos; el programa valida las cuentas y registra un recibo `CanjeServicio`.
- **Catálogo por concesionario:** los servicios tienen un coste en puntos y pueden administrarse desde el dashboard.

El mint utiliza Metadata Pointer y Token Metadata. La autoridad de emisión es la PDA `autoridad_fidelidad` del programa, no una clave privada exportable. La cuenta de tokens del comprador pertenece al programa Token-2022.

### Ciclo de recompensas

```text
Configuración del concesionario
          |
          v
Crear mint Token-2022 y configurar puntos por venta
          |
          v
Primera venta ----> Vincular wallet del comprador
          |                    |
          +--------------------+
                     |
                     v
             Siguiente compra
                     |
                     v
          Emitir puntos (MintTo)
                     |
                     v
          Consultar saldo Token-2022
                     |
                     v
          Seleccionar servicio
                     |
                     v
          Firma del comprador + owner
                     |
                     v
             Quemar puntos (Burn)
                     |
                     v
           Recibo on-chain del canje
```

La primera venta habilita la vinculación de la wallet, pero si el comprador todavía no está vinculado no recibe puntos por esa operación. Las recompensas se emiten en ventas posteriores que cumplan las condiciones.

### Flujo de prueba de extremo a extremo

Para probar la fidelización en Devnet necesitas la wallet owner del concesionario, una segunda wallet para el comprador y SOL de Devnet para las comisiones.

> [!IMPORTANT]
> Mantén la wallet owner conectada al dashboard durante toda la prueba. Abre los enlaces QR del comprador en otro dispositivo, navegador o ventana privada. No reemplaces la sesión del dashboard por la wallet del comprador. La wallet compradora no necesita tener concesionarios ni registros propios.

1. **Abrir la aplicación y seleccionar el concesionario.** Conecta la wallet owner que administra el concesionario. Selecciona el concesionario que utilizarás durante la prueba.
2. **Preparar los datos de venta.** Configura la garantía del concesionario, registra o precarga al menos dos motos y registra o precarga un cliente. Cada moto solo puede venderse una vez.
3. **Configurar fidelización.** Abre **Fidelización**, carga la metadata y crea el mint Token-2022. Define los puntos que se otorgarán por cada venta y confirma la configuración on-chain.
4. **Primera venta.** En **Ventas**, selecciona la primera moto y el cliente. Confirma la venta con la wallet owner. Esta compra habilita la vinculación de wallet; todavía no se emiten puntos si el comprador no estaba vinculado.
5. **Vincular la wallet del comprador.** En **Clientes**, selecciona el mismo cliente y genera el QR. El comprador lo abre en su dispositivo o ventana aparte, conecta su wallet y firma. El owner completa su autorización desde el dashboard. El QR es de un solo uso y expira a los cinco minutos.
6. **Segunda venta y emisión de puntos.** Regresa a **Ventas**, selecciona la segunda moto y el mismo cliente. Si la wallet está vinculada y el programa está activo, la aplicación prepara una transacción atómica que crea la ATA Token-2022 si hace falta, registra la venta y ejecuta `otorgar_puntos`. La cantidad se toma de `ProgramaFidelidad.puntos_por_venta`.
7. **Consultar el saldo.** En **Clientes**, selecciona al comprador. La ficha consulta `WalletCliente`, deriva su ATA Token-2022 y lee el saldo desde RPC.
8. **Precargar servicios.** Abre **Fidelización / Canje**, selecciona el concesionario y utiliza **Precargar servicios** para inicializar el catálogo predeterminado. Aprueba la transacción con la wallet owner. Se realiza una vez por concesionario.
9. **Canjear puntos.** En **Fidelización / Canje**, selecciona el cliente, una de sus motos vendidas, el servicio y el kilometraje actual. Las motos aún disponibles en inventario no son elegibles. El owner inicia el canje y genera un QR; el comprador lo abre y firma con su wallet vinculada. El owner completa su autorización. La transacción valida las cuentas, el servicio, la garantía y el saldo; después quema los puntos y crea el recibo on-chain `CanjeServicio`.

### Catálogo inicial de servicios

Al precargar el catálogo se crean estos servicios:

| Servicio | Coste |
| --- | ---: |
| Ajuste de frenos | 60 puntos |
| Cambio de aceite | 80 puntos |
| Revisión general | 120 puntos |
| Mantenimiento preventivo | 150 puntos |

El catálogo se administra por concesionario. Los servicios pueden actualizarse o desactivarse desde la aplicación.

### Videos demostrativos

**Vinculación de la wallet del cliente**

[![Vinculación de la wallet del cliente](https://img.youtube.com/vi/51ciyN25H2g/hqdefault.jpg)](https://youtu.be/51ciyN25H2g)

**Canje de servicio y quema de puntos**

[![Canje de servicio y quema de puntos](https://img.youtube.com/vi/SMV7OkRrnyk/hqdefault.jpg)](https://youtu.be/SMV7OkRrnyk)

## Diseño on-chain

### Instrucciones principales

| Instrucción | Función |
| --- | --- |
| `configurar_programa_fidelidad` | Registra el mint y los puntos por venta; valida Token-2022, decimales, extensión y autoridad. |
| `actualizar_puntos_fidelidad` | Cambia la recompensa fija por venta. |
| `vincular_wallet_cliente` | Vincula la wallet del comprador después de una compra; requiere owner y comprador. |
| `desvincular_wallet_cliente` | Elimina el vínculo sin borrar la identidad ni el historial. |
| `otorgar_puntos` | Emite puntos mediante CPI a Token-2022 y crea `PuntosVenta`. |
| `inicializar_catalogo_servicios` | Crea el catálogo inicial de servicios. |
| `actualizar_servicio_catalogo` | Modifica los datos o la disponibilidad de un servicio. |
| `canjear_servicio` | Valida el canje, quema puntos mediante Token-2022 y crea `CanjeServicio`. |

### Cuentas y responsabilidades

- `ProgramaFidelidad`: concesionario, mint y cantidad de puntos por venta.
- `WalletCliente`: relación entre cliente y wallet vinculada.
- `PuntosVenta`: recibo único de emisión asociado a una venta.
- `CatalogoServicios`: catálogo y costes de canje.
- `CanjeServicio`: recibo de la quema y datos del servicio canjeado.
- `AsociacionCliente`: relación de una identidad de cliente con un concesionario.

**Autoridades:**
- **Owner:** administra el programa y autoriza las operaciones del concesionario.
- **PDA `autoridad_fidelidad`:** firma el CPI de emisión `MintTo`.
- **Wallet del comprador:** firma para autorizar la quema de sus puntos.
- **Token-2022:** aplica las reglas del mint y de las cuentas de tokens, incluida la no transferibilidad.

### Validaciones importantes

El programa valida on-chain que el mint sea el configurado para el concesionario, pertenezca a Token-2022, tenga cero decimales y utilice la PDA de fidelización como mint authority. También comprueba la relación entre owner, concesionario, cliente, wallet, venta y moto. Una PDA `PuntosVenta` por venta impide duplicar la recompensa. Para canjear, valida la venta, la moto, la garantía, el servicio activo y el saldo; el comprador autoriza el burn.

La emisión y el canje son operaciones atómicas: si una instrucción o CPI falla, Solana revierte los cambios de esa transacción. El saldo real se consulta en la cuenta Token-2022; no se mantiene un saldo paralelo en el navegador.

**Limitaciones:** esta versión no implementa `PermanentDelegate`, recuperación administrativa de tokens ni reversión de recompensas por anulación de ventas. Los puntos no son transferibles y el canje requiere la firma del comprador. No incluye NFT.

## Evidencias en Devnet

| Operación | Transacción |
| --- | --- |
| Creación del mint MOTO KINGS REWARDS (MKTR) | [Ver en Solana Explorer](https://explorer.solana.com/tx/5ei9biit2dMYH1V7ioArvzmpwGxhbejKBVp5Bat55J39Wx8D3L7N3rgsT5hrgaQcpzaWPvFS8Cc3fkeG6cA6v2GC?cluster=devnet) |
| Emisión de puntos por compra | [Ver en Solana Explorer](https://explorer.solana.com/tx/4Y1uR8ZXdJwrZ3b1fYN65iesr8eprwt2wpFYj1somCT2Vhg4JZD9jQdyCw41WvDp4EVcVBuy1AbX7fZh98eD3o3o?cluster=devnet) |
| Canje y quema de 80 puntos | [Ver en Solana Explorer](https://explorer.solana.com/tx/4cCo4S2jY71W3Kegfpa1knVyV6rhQh2L3rLhVkDVwEKeEGU9hVe7DYT3Mec8gg4puWfrbJqBV24kwAjvHoWCHh82?cluster=devnet) |

## Funcionalidades complementarias

La fidelización se integra con los módulos operativos del concesionario:

- **Configuración:** registro y selección de concesionarios y política de garantía.
- **Inventario:** registro y precarga de motocicletas.
- **Clientes:** registro, asociación al concesionario y vinculación de wallets.
- **Ventas:** registro de compras y activación de recompensas.
- **Servicios:** historial de trabajos y datos de posventa.

La garantía es independiente de los puntos: su vencimiento no elimina el saldo Token-2022. Cada moto dispone de una PDA `KilometrajeMoto` compartida por Inventario, Servicios y Canje; el programa rechaza lecturas nuevas inferiores al último kilometraje registrado. La política de garantía se aplica a las motos nuevas y no modifica retroactivamente las garantías existentes.

### Datos de demostración

Los módulos de Inventario y Clientes permiten precargar grupos de demostración. Hay cuatro grupos de tres motos y cuatro grupos de tres clientes; la asignación evita repetir grupos entre concesionarios de una misma wallet owner. Las precargas se registran en Devnet y pueden reintentarse sin duplicar las unidades ya creadas.

La identidad Cliente es global para la wallet owner y la cédula, mientras que la asociación con un concesionario es independiente. Para asociar una identidad existente a otro concesionario, realiza el proceso manual desde ese concesionario.

## Probar la aplicación

La [aplicación desplegada](https://moto-ledger-token-2022.vercel.app/) ya tiene configurados sus servicios externos. Para probarla no necesitas clonar el repositorio ni configurar Redis o Pinata.

Necesitas:
- Wallet compatible con Solana, como Solflare o Phantom.
- Wallet owner y wallet de comprador.
- SOL de Devnet para las comisiones.

Usa la misma wallet owner con la que se creó el concesionario de demostración. Si conectas otra wallet sin concesionarios propios, el selector estará vacío. El comprador utiliza su wallet desde el enlace QR y no necesita cambiar la sesión del dashboard.

## Desarrollo local

### Requisitos

- Node.js 24 o superior y npm.
- Wallet Solana y SOL de Devnet.
- Upstash Redis para sesiones QR.
- Pinata/IPFS para metadata e imágenes del mint.

### Variables de entorno

Crea `.env.local` en la raíz:

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
UPSTASH_REDIS_REST_URL=https://<tu-base-de-datos>.upstash.io
UPSTASH_REDIS_REST_TOKEN=<tu-token-rest>
PINATA_JWT=<tu-jwt-de-pinata>
NEXT_PUBLIC_GATEWAY_URL=https://<tu-gateway>.mypinata.cloud
```

- **Upstash Redis:** crea una base Redis y configura un token REST con permisos limitados a las claves `moto-ledger:wallet-link:*`. Redis solo gestiona sesiones QR temporales (cinco minutos); no almacena los registros del negocio.
- **Pinata:** configura un JWT con permisos de carga y un gateway público. `PINATA_JWT` es secreto y nunca debe exponerse como variable `NEXT_PUBLIC_*`. El gateway debe ser el origen, sin añadir `/ipfs/` ni un CID.

Para probar QR desde un teléfono, expón el servidor mediante una URL HTTPS pública y asigna esa URL a `NEXT_PUBLIC_APP_URL`.

### Instalar y ejecutar

```bash
git clone https://github.com/neocarvajal/moto-ledger-token-2022.git
cd moto-ledger-token-2022
npm install
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) y selecciona Solana Devnet.

## Stack y comandos

| Capa | Tecnología |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript |
| Estilos | Tailwind CSS v4 |
| Blockchain | Solana Devnet |
| Cliente Solana | `@solana/kit` |
| Token | `@solana-program/token-2022` |
| Cliente Anchor | Codama |
| Sesiones QR | Upstash Redis |
| Metadata | Pinata / IPFS |

```bash
npm run dev
npm run build
npm run typecheck
npm run lint
npm run test
npm run test:devnet
npm run ci
```

Las pruebas Devnet existentes son de solo lectura: verifican que el programa y la PDA del registro global puedan consultarse y decodificarse. No crean mints, ventas ni recompensas.

Para ejecutarlas:

```bash
MOTO_LEDGER_DEVNET_RPC_URL=https://api.devnet.solana.com npm run test:devnet
```

En PowerShell:

```powershell
$env:MOTO_LEDGER_DEVNET_RPC_URL="https://api.devnet.solana.com"
npm run test:devnet
```

## Seguridad

- Nunca subas claves privadas, frases semilla, keypairs JSON ni tokens de Upstash o Pinata.
- Los QR usan tokens aleatorios temporales y no contienen el nombre ni la cédula del cliente.
- El QR coordina el proceso, pero no firma por el usuario: cada wallet debe aprobar su propia firma.
- La red y el programa son la fuente de verdad para emisión, saldo y canje.

## Licencia

Consulta los términos de uso y la licencia del repositorio antes de reutilizar o distribuir el código.
