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

## Funciones de Encriptación y Desencriptación (Node.js)

### Implementación Completa

```javascript
const crypto = require('crypto');

// Constantes de configuración
const ALGORITHM = 'aes-256-gcm';
const KEY_LENGTH = 32; // 256 bits
const IV_LENGTH = 12; // 96 bits
const AUTH_TAG_LENGTH = 16; // 128 bits
const SALT_LENGTH = 32;
const PBKDF2_ITERATIONS = 100000;

/**
 * Deriva una clave criptográfica usando PBKDF2
 */
function deriveKey(secret, salt) {
  return crypto.pbkdf2Sync(secret, salt, PBKDF2_ITERATIONS, KEY_LENGTH, 'sha256');
}

/**
 * Encripta un objeto usando AES-256-GCM
 * @param {object} data - Objeto a encriptar
 * @param {string} encryptionSecret - Clave secreta de encriptación
 * @returns {string} Token encriptado en Base64 URL-safe
 */
function encrypt(data, encryptionSecret) {
  // Validar que la clave tenga al menos 32 caracteres
  if (!encryptionSecret || encryptionSecret.length < 32) {
    throw new Error('ENCRYPTION_SECRET must be at least 32 characters');
  }

  // Agregar timestamp interno para validación de expiración
  const payload = {
    ...data,
    _timestamp: Date.now(),
  };

  const plaintext = JSON.stringify(payload);

  // Generar salt e IV aleatorios
  const salt = crypto.randomBytes(SALT_LENGTH);
  const iv = crypto.randomBytes(IV_LENGTH);

  // Derivar clave de encriptación
  const key = deriveKey(encryptionSecret, salt);

  // Crear cipher con AES-256-GCM
  const cipher = crypto.createCipheriv(ALGORITHM, key, iv);

  // Encriptar a string hexadecimal
  let ciphertext = cipher.update(plaintext, 'utf8', 'hex');
  ciphertext += cipher.final('hex');

  // Obtener tag de autenticación
  const authTag = cipher.getAuthTag();

  // Combinar componentes: [salt(32) + iv(12) + authTag(16) + ciphertext]
  const combined = Buffer.concat([salt, iv, authTag, Buffer.from(ciphertext, 'hex')]);

  // Codificar en Base64 URL-safe
  return combined.toString('base64url');
}

/**
 * Desencripta un token y retorna el objeto original
 * @param {string} encryptedToken - Token encriptado en Base64 URL-safe
 * @param {string} encryptionSecret - Clave secreta de encriptación
 * @returns {object} Objeto desencriptado (sin el timestamp interno)
 */
function decrypt(encryptedToken, encryptionSecret) {
  // Validar que la clave tenga al menos 32 caracteres
  if (!encryptionSecret || encryptionSecret.length < 32) {
    throw new Error('ENCRYPTION_SECRET must be at least 32 characters');
  }

  try {
    // Decodificar de Base64 URL-safe
    const combined = Buffer.from(encryptedToken, 'base64url');

    // Extraer componentes (sin validar longitud mínima, igual que la implementación real)
    const salt = combined.subarray(0, SALT_LENGTH);
    const iv = combined.subarray(SALT_LENGTH, SALT_LENGTH + IV_LENGTH);
    const authTag = combined.subarray(
      SALT_LENGTH + IV_LENGTH,
      SALT_LENGTH + IV_LENGTH + AUTH_TAG_LENGTH
    );
    const ciphertext = combined.subarray(SALT_LENGTH + IV_LENGTH + AUTH_TAG_LENGTH);

    // Derivar la misma clave usando el salt extraído
    const key = deriveKey(encryptionSecret, salt);

    // Crear decipher
    const decipher = crypto.createDecipheriv(ALGORITHM, key, iv);
    decipher.setAuthTag(authTag);

    // Desencriptar
    let plaintext = decipher.update(ciphertext, undefined, 'utf8');
    plaintext += decipher.final('utf8');

    // Parsear JSON
    const payload = JSON.parse(plaintext);

    // Remover timestamp interno del objeto retornado
    const { _timestamp, ...data } = payload;

    return data;
  } catch (error) {
    // Retornar error genérico (no exponer vectores de ataque)
    throw new Error('Invalid or corrupted token');
  }
}

/**
 * Desencripta un token con validación de expiración
 * @param {string} encryptedToken - Token encriptado en Base64 URL-safe
 * @param {string} encryptionSecret - Clave secreta de encriptación
 * @param {number} maxAgeMs - Tiempo máximo de validez en milisegundos (default: 10 minutos)
 * @returns {object} Objeto desencriptado (sin el timestamp interno)
 */
function decryptWithExpiration(encryptedToken, encryptionSecret, maxAgeMs = 10 * 60 * 1000) {
  // Validar que la clave tenga al menos 32 caracteres
  if (!encryptionSecret || encryptionSecret.length < 32) {
    throw new Error('ENCRYPTION_SECRET must be at least 32 characters');
  }

  try {
    // Decodificar de Base64 URL-safe
    const combined = Buffer.from(encryptedToken, 'base64url');

    // Validar longitud mínima
    const minLength = SALT_LENGTH + IV_LENGTH + AUTH_TAG_LENGTH;
    if (combined.length < minLength) {
      throw new Error(`Token too short: expected at least ${minLength} bytes`);
    }

    // Extraer componentes
    const salt = combined.subarray(0, SALT_LENGTH);
    const iv = combined.subarray(SALT_LENGTH, SALT_LENGTH + IV_LENGTH);
    const authTag = combined.subarray(
      SALT_LENGTH + IV_LENGTH,
      SALT_LENGTH + IV_LENGTH + AUTH_TAG_LENGTH
    );
    const ciphertext = combined.subarray(SALT_LENGTH + IV_LENGTH + AUTH_TAG_LENGTH);

    // Derivar la misma clave usando el salt extraído
    const key = deriveKey(encryptionSecret, salt);

    // Crear decipher
    const decipher = crypto.createDecipheriv(ALGORITHM, key, iv);
    decipher.setAuthTag(authTag);

    // Desencriptar
    let plaintext = decipher.update(ciphertext, undefined, 'utf8');
    plaintext += decipher.final('utf8');

    // Parsear JSON
    const payload = JSON.parse(plaintext);

    // Validar que el timestamp exista
    if (!payload._timestamp || typeof payload._timestamp !== 'number') {
      throw new Error('Token missing timestamp');
    }

    // Validar expiración
    const age = Date.now() - payload._timestamp;
    if (age > maxAgeMs) {
      throw new Error('Token expired');
    }

    if (age < 0) {
      // Token del futuro - posible manipulación del reloj
      throw new Error('Token timestamp invalid');
    }

    // Remover timestamp interno del objeto retornado
    const { _timestamp, ...data } = payload;

    return data;
  } catch (error) {
    // Verificar si es un error de expiración (seguro de exponer)
    if (error instanceof Error) {
      if (error.message === 'Token expired') {
        throw new Error('Token has expired. Please generate a new payment link.');
      }
      if (error.message === 'Token timestamp invalid') {
        throw new Error('Token validation failed.');
      }
    }

    // Error genérico para otros fallos
    throw new Error('Invalid or corrupted token');
  }
}

// Exportar funciones
module.exports = {
  encrypt,
  decrypt,
  decryptWithExpiration,
};
```

### Ejemplo de Uso

```javascript
const { encrypt, decrypt, decryptWithExpiration } = require('./encryption');

// Configurar la clave de encriptación
const ENCRYPTION_SECRET =
  process.env.ENCRYPTION_SECRET ||
  'dev_secret_key_for_testing_only_do_not_use_in_production_change_me';

// Datos del pago
const payload = {
  idParametro: 139,
  idCliente: 905,
  referencia: 'ORD-1234567890',
  idTransaccion: 'TXN-1234567890',
  descripcionPago: 'Pago de ejemplo',
  nombrePagador: 'Juan Pérez',
  tipoPagador: 'N',
  tipoIdentificacion: 'CC',
  identificacion: '1234567890',
  email: 'usuario@example.com',
  telefono: '3001234567',
  valorTotal: '50000',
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

// Generar token
const token = encrypt(payload, ENCRYPTION_SECRET);
console.log('Token generado:', token);

// Construir URL completa
const baseUrl = 'http://total-gateway-frontend-test-route-pry-total.apps.ocp-pruebas.syc.loc';
const checkoutUrl = `${baseUrl}/checkout?token=${token}`;
console.log('URL de checkout:', checkoutUrl);

// Desencriptar token (sin validación de expiración)
try {
  const decrypted = decrypt(token, ENCRYPTION_SECRET);
  console.log('Datos desencriptados:', decrypted);
} catch (error) {
  console.error('Error al desencriptar:', error.message);
}

// Desencriptar token (con validación de expiración - 10 minutos)
try {
  const decrypted = decryptWithExpiration(token, ENCRYPTION_SECRET, 10 * 60 * 1000);
  console.log('Datos desencriptados:', decrypted);
} catch (error) {
  console.error('Error al desencriptar:', error.message);
}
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
