# Generación de Token de Checkout

## Resumen

Para generar un token de checkout y crear la URL completa, necesitas:

1. Crear el payload con los datos del pago
2. Encriptar el payload usando `generateCheckoutToken()`
3. Construir la URL completa con el token

## URL Base

```
http://total-gateway-frontend-test-route-pry-total.apps.ocp-pruebas.syc.loc
```

## Código de Ejemplo

### 1. Generar el Token

```typescript
import { generateCheckoutToken } from '@/src/lib/utils/token-generator';
import { CheckoutTokenPayload } from '@/src/lib/types/checkout.types';

// Crear el payload con los datos del pago
const payload: CheckoutTokenPayload = {
  idParametro: 139,
  idCliente: 905,
  referencia: 'ORD-1234567890',
  idTransaccion: 'TXN-1234567890',
  descripcionPago: 'Pago de ejemplo',
  nombrePagador: 'Juan Pérez',
  tipoPagador: 'N', // 'N' = Natural, 'J' = Jurídica
  tipoIdentificacion: 'CC',
  identificacion: '1234567890',
  email: 'usuario@example.com',
  telefono: '3001234567',
  valorTotal: '50000', // Monto en COP (sin puntos ni comas)
  iva: '9500',
  codigoBanco: '',
  urlRetorno: 'https://tu-sitio.com/retorno',
  dispersion: [
    {
      palabraClave: 'RECAUDO_TRANSITO_BUCARAMANGA',
      referencia: 'REF-001',
      liquidacion: 'LIQ-001',
      entityCode: 'ENT001',
      serviceCode: 'SRV001',
      tipoValor: 'FIJO',
      valor: '50000',
      impuesto: '9500',
      descripcion: 'TRANSITO',
    },
  ],
  ipPagador: '192.168.1.1',
  userAgent: 'Mozilla/5.0...',
  informacionAdicional: [],
};

// Generar el token encriptado
const token = generateCheckoutToken(payload);
```

### 2. Construir la URL Completa

```typescript
const baseUrl = 'http://total-gateway-frontend-test-route-pry-total.apps.ocp-pruebas.syc.loc';
const checkoutUrl = `${baseUrl}/checkout?token=${token}`;

// Resultado:
// http://total-gateway-frontend-test-route-pry-total.apps.ocp-pruebas.syc.loc/checkout?token=ENCRYPTED_TOKEN_HERE
```

### 3. Función Completa

```typescript
import { generateCheckoutToken, generateCheckoutUrl } from '@/src/lib/utils/token-generator';
import { CheckoutTokenPayload } from '@/src/lib/types/checkout.types';

function crearUrlCheckout(payload: CheckoutTokenPayload): string {
  const baseUrl = 'http://total-gateway-frontend-test-route-pry-total.apps.ocp-pruebas.syc.loc';
  return generateCheckoutUrl(baseUrl, payload);
}

// Uso:
const url = crearUrlCheckout(payload);
// Enviar esta URL al cliente por email, SMS, etc.
```

## Generación Interna del Token

El token se genera usando **AES-256-GCM** (Galois/Counter Mode) con las siguientes características:

### Proceso de Encriptación

```typescript
// 1. Validar el payload con Zod
const validationResult = CheckoutTokenPayloadSchema.safeParse(payload);
if (!validationResult.success) {
  throw new Error('Invalid checkout payload');
}

// 2. Agregar timestamp interno
const payloadWithTimestamp = {
  ...validatedPayload,
  _timestamp: Date.now(), // Para validar expiración
};

// 3. Generar componentes criptográficos
const SALT_LENGTH = 32;
const IV_LENGTH = 12;
const AUTH_TAG_LENGTH = 16;
const salt = crypto.randomBytes(SALT_LENGTH); // 32 bytes aleatorios
const iv = crypto.randomBytes(IV_LENGTH); // 12 bytes (96 bits) para AES-GCM

// 4. Derivar clave de encriptación usando PBKDF2
const key = crypto.pbkdf2Sync(
  ENCRYPTION_SECRET, // Variable de entorno
  salt,
  100000, // 100,000 iteraciones
  32, // 32 bytes (256 bits)
  'sha256'
);

// 5. Encriptar con AES-256-GCM
const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
const plaintext = JSON.stringify(payloadWithTimestamp);
// Encriptar a string hexadecimal
let ciphertext = cipher.update(plaintext, 'utf8', 'hex');
ciphertext += cipher.final('hex');

// 6. Obtener tag de autenticación
const authTag = cipher.getAuthTag(); // 16 bytes

// 7. Combinar componentes: [salt(32) + iv(12) + authTag(16) + ciphertext]
// Convertir ciphertext de hex a Buffer antes de combinar
const combined = Buffer.concat([salt, iv, authTag, Buffer.from(ciphertext, 'hex')]);

// 8. Codificar en Base64 URL-safe
const token = combined.toString('base64url');

return token;
```

### Estructura del Token Encriptado

```
[32 bytes: Salt] + [12 bytes: IV] + [16 bytes: Auth Tag] + [N bytes: Ciphertext]
                                    ↓
                          Base64 URL-safe encoded
```

### Características de Seguridad

- **AES-256-GCM**: Encriptación autenticada (confidencialidad + integridad)
- **PBKDF2**: 100,000 iteraciones para derivar la clave (previene fuerza bruta)
- **Salt aleatorio**: Cada token tiene un salt único
- **IV aleatorio**: Vector de inicialización único por token
- **Auth Tag**: Verificación de integridad (previene manipulación)
- **Timestamp interno**: Validación de expiración (10 minutos)

## Configuración

### Variable de Entorno: ENCRYPTION_SECRET

La generación de tokens requiere la variable de entorno `ENCRYPTION_SECRET`:

**Para desarrollo/testing:**

```env
ENCRYPTION_SECRET=dev_secret_key_for_testing_only_do_not_use_in_production_change_me
```

**Para producción:**

```bash
# Generar una clave segura (mínimo 32 caracteres)
openssl rand -base64 32
```

⚠️ **IMPORTANTE**:

- La clave de desarrollo **NO debe usarse en producción**
- En producción, usa una clave aleatoria fuerte de al menos 32 caracteres
- Mantén la clave segura y nunca la expongas en el código o repositorios

## Notas Importantes

- ⚠️ **Solo ejecutar en el servidor**: `generateCheckoutToken()` requiere acceso a `ENCRYPTION_SECRET`
- ⏱️ **Expiración**: Los tokens expiran después de 10 minutos
- 🔒 **Seguridad**: El token es inmutable - no se puede modificar después de generarlo
- 📝 **Campos obligatorios**: Todos los campos del payload son requeridos excepto `informacionAdicional`

## Estructura Mínima del Payload

```typescript
{
  idParametro: number,
  idCliente: number,
  referencia: string,        // ID de la orden
  idTransaccion: string,
  descripcionPago: string,
  nombrePagador: string,
  tipoPagador: 'N' | 'J',
  tipoIdentificacion: string, // 'CC', 'CE', 'PP', 'NIT', etc.
  identificacion: string,
  email: string,
  telefono: string,
  valorTotal: string,        // Monto en COP (string numérico)
  iva: string,              // IVA en COP (string numérico)
  codigoBanco: string,      // Vacío inicialmente
  urlRetorno: string,       // URL de retorno después del pago
  dispersion: DispersionItem[],
  ipPagador: string,
  userAgent: string,
  informacionAdicional?: InformacionAdicionalItem[]
}
```
