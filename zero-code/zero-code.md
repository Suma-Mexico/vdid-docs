# Documentación del Proyecto: Zero Code

## 1. Introducción

El proyecto proporciona una URL Única a los clientes para integrar un flujo completo de registro, verificación de identidad y captura de datos de manera rápida, con mínima implementación técnica.

La solución consiste en proporcionar a cada cliente una URL única administrada por SUMA, la cual se integra directamente en su plataforma para generar sesiones individuales de onboarding.

Con esta URL, el cliente puede iniciar un proceso que incluye:

- Verificación de documentos de identidad
- Prueba de vida
- Captura de datos mediante un formulario modular, con carga de documentos adicionales
- Integración con validaciones automáticas internas

El objetivo principal es facilitar una integración ligera, segura y escalable, sin necesidad de que el cliente implemente lógicas internas ni desarrollos complejos.

## 2. Generación de la URL Única

Para generar la URL única de cada cliente, se requiere la siguiente información:

### 2.1. Datos solicitados al cliente

- Número estimado de solicitudes diarias  
  - Ejemplo: 8 solicitudes por día  
  - Este dato nos permite dimensionar la capacidad, validar límites de uso y establecer controles de consumo.

- Host autorizado donde se integrará la URL única  
  - Ejemplo: localhost, midominio.com, app.cliente.com  
  - Este host será registrado y utilizado como una capa adicional de validación para la creación de sesiones de onboarding.

### 2.2. Función del host y validaciones

Los hosts registrados permiten:

- Validar qué plataformas están autorizadas para generar sesiones de onboarding
- Bloquear solicitudes que provengan de dominios no registrados
- Garantizar el funcionamiento correcto de la URL
- Asegurar que los datos enviados corresponden a un cliente autorizado

## 3. Integración de la URL Única en la Plataforma del Cliente

La integración debe realizarse exclusivamente en un entorno web debido a que necesitamos recibir el host de origen (`window.location.hostname`), el cual forma parte esencial del proceso para validar y generar la sesión de onboarding.

### 3.1. Parámetro obligatorio: domain

La URL única generada por SUMA siempre debe complementarse con el parámetro:

```bash
&domain=${window.location.hostname}
```

Este parámetro permite identificar el dominio desde el cual se está iniciando el proceso. Sin él, el sistema rechazará la generación de la sesión.

### 3.2. Ejemplo de implementación con botón

```html
<button
id="btn_start_process"
onclick="window.open(`${unique_url}&domain=${window.location.hostname}`,'_blank')">
  <span>Inicia el proceso - inline</span>
</button>
```

### 3.3. Ejemplo con etiqueta `<a>`

```html
<a
  id="btn_start_process"
  target="_blank"
  rel="noopener noreferrer"
  onclick="this.href=`${unique_url}&domain=${window.location.hostname}`"
>
  <span>Inicia el proceso - inline</span>
</a>

```

### 3.4. Ejemplo mediante script

```html
<a target="_blank" rel="noopener noreferrer" id="btn_start_process">
    <span>Inicia el proceso - script</span>
</a>
<script>
  const url = "unique_url";
  const domain = window.location.hostname;
  const fullUrl = `${url}&domain=${domain}`;
  document.getElementById("btn_start_process").href = fullUrl;
</script>

```

### 3.5. Información adicional

- El parámetro domain es indispensable.
- Si no coincide con un dominio registrado, el sistema bloqueará la petición y la sesión de onboarding no se generará.

## 4. Flujo Completo del Onboarding

El flujo del proceso de onboarding se divide en tres etapas principales:

### 4.1. Etapa 1: Formulario preliminar

Esta primera pantalla presenta varias opciones para continuar el proceso. Su objetivo es ofrecer flexibilidad al usuario antes de entrar a la verificación formal.

El formulario incluye:

#### 4.1.1. Código QR

- Permite al usuario escanear desde un dispositivo móvil.
- Útil cuando el proceso de captura de documentos.

#### 4.1.2. Input para correo electrónico

- Permite enviar la URL de onboarding al correo del usuario.
- Alternativa útil para continuar el proceso más tarde o desde otro dispositivo.

#### 4.1.3. Captcha

- Valida que el usuario sea una persona real.
- Obligatorio para avanzar a la siguiente etapa.
- Garantiza la integridad del proceso y evita automatizaciones no autorizadas.

#### 4.1.4. Botón de continuación

- Permite continuar directamente desde el dispositivo actual.
- Requiere haber completado el captcha.
- No es obligatorio usar el QR ni el correo.

> [!NOTE]
>
> Todas las opciones son opcionales; el usuario puede ignorarlas mientras apruebe el captcha.

### 4.2. Etapa 2: Verificación de identidad

Una vez superada la validación preliminar, inicia el proceso formal de verificación:

- Captura de documento de identidad
- Prueba de vida (Liveness)
- Validaciones automáticas según permisos activos del cliente

Estas verificaciones dependen de los permisos otorgados a cada cuenta.

Si un cliente solo cuenta con validaciones de documento, el flujo se ajustará a ello; si también tiene biometría, se incluirán automáticamente.

### 4.3. Etapa 3: Formulario modular

Tras completar la verificación, se accede al formulario modular para ingreso de datos del usuario:

**Campos básicos**

- RFC (campo habilitado por defecto)

**Carga de documentos**

El formulario puede incluir campos para subir archivos como:

- Comprobante de domicilio
- Acta de nacimiento
- Comprobantes de estudios
- Documentación adicional (según cliente)

Cada archivo se valida y almacena para su uso en el proceso.

> [!IMPORTANT]
>
> **Personalización**
>
> Este formulario es modificable, siempre y cuando el cliente especifique:
> 
> - Campos necesarios
> - Documentos obligatorios
> - Reglas de negocio específicas


## 5. Finalización del proceso

Una vez completados todos los campos y archivos, el proceso se marca como terminado y la información queda disponible para consulta y validaciones internas.

### Consideraciones importantes

#### 5.1. Dominio obligatorio

El dominio enviado en el parámetro domain debe coincidir con un host autorizado previamente por SUMA.

#### 5.2. Bloqueo automático

Si el dominio no coincide, la creación de la sesión será bloqueada inmediatamente.

#### 5.3. Navegación web obligatoria

El proceso debe iniciarse desde un entorno web para poder obtener correctamente:

`window.location.hostname`

#### 5.4. Seguridad

- Cada URL es única por cliente
- Validación estricta de origen
- Sesiones individuales por usuario
- Manejo seguro de información y documentos

## 6. Conclusión

El proyecto ofrece una integración rápida, segura y de bajo esfuerzo para los clientes que requieren procesos de identificación y captura de datos.

Mediante la simple inclusión de una URL única más el parámetro obligatorio domain, los clientes pueden iniciar un flujo completo y automatizado que abarca desde validación preliminar, identificación oficial, biometría y módulos de captura de información.

La solución es altamente personalizable y permite adaptarse al flujo requerido por cada cliente, garantizando al mismo tiempo seguridad, validaciones robustas y compatibilidad web.