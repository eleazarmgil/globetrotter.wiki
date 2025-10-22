# Globetrotter: Formulario de reserva de vuelos

Este sistema implementa un flujo de reserva completo en 4 pasos, manejando la lógica de estado, la validación y el cálculo de costos en un entorno React/Next.js.

## Arquitectura del Proyecto

El proyecto sigue una arquitectura modular basada en el patrón **Container/Presenter** y **Custom Hooks** para la gestión de estados:

| Carpeta | Descripción | Componentes Clave |
| :--- | :--- | :--- |
| `app/` | Contiene el *entry point* de la aplicación, el layout global y los estilos. | `page.tsx`, `layout.tsx`, `globals.css` |
| `hooks/` | **Lógica central de la aplicación.** Contiene el *hook* que gestiona todo el estado del flujo. | `useBookingFlow.ts` |
| `components/` | Contiene toda la jerarquía de la UI, separada por pasos y componentes comunes. | `stepContainer.tsx`, `stepNavigation.tsx`, `confirmationModal.tsx` |
| `types/` | Definiciones de tipos e interfaces de TypeScript para el estado y los datos del formulario. | `BookingState`, `BookingFormData`, `StepProps` |
| `utils/` | Funciones de ayuda como validación y cálculo de costos. | `validation.ts`, `calculateTotalCost.ts` |
| `services/` | Funcion asíncrona para la solicitud de datos de vuelo. | `flightService.ts` |

---

## 2. Flujo de Datos y Estado

Esta página documenta el corazón de la aplicación: el *hook* y los tipos de propiedades.

### `Data-Flow-and-State.md`

# Flujo de Datos y Estado (useBookingFlow)

## 🎣 useBookingFlow Hook

El archivo `hooks/useBookingFlow.ts` contiene el *hook* principal, responsable de manejar todo el estado del formulario (`BookingFormData`), la navegación entre pasos, la carga de datos iniciales y la lógica de confirmación.

**Estado que gestiona:**

* `state`: El estado completo, incluyendo el paso actual (`currentStep`) y los datos del formulario.
* `isLoading`: Bandera de estado de carga inicial.
* `error`: Almacena cualquier mensaje de error.
* `isConfirmed`: Indica si la reserva se ha finalizado con éxito.

### Interfaz de Retorno (`BookingFlowResult` / `StepProps`)

El *hook* devuelve un objeto completo que se propaga a todos los componentes de los pasos a través del tipo **`StepProps`** (definido en `stepProps.ts` como el `ReturnType` de `useBookingFlow`).

| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `state` | `BookingState` | Estado reactivo completo (incluye `currentStep` y `bookingFormData`). |
| `currentStep` | `number` | El paso actual en el flujo (1-4). |
| `bookingFormData` | `BookingFormData` | Datos del formulario de reserva. |
| `totalCost` | `number` | Costo total de la reserva (calculado con `useMemo`). |
| `canProceed` | `boolean` | Determina si el usuario puede avanzar al siguiente paso (basado en la validación del paso actual). |
| `updateFormData` | `(key, value) => void` | Función para actualizar cualquier campo de `bookingFormData`. |
| `nextStep` | `() => void` | Avanza al siguiente paso. |
| `prevStep` | `() => void` | Regresa al paso anterior. |
| `handleFinalize` | `() => void` | Ejecuta la lógica final de envío de la reserva (en el Paso 4). |
| `resetConfirmation` | `() => void` | Cierra el modal de confirmación y restablece el formulario. |

---

## 3. Componentes de UI y Estructura

Esta sección documenta los componentes genéricos que construyen el esqueleto del flujo.

# Componentes de Interfaz Reutilizables

Todos los componentes de la UI están estilizados con **Tailwind CSS** y utilizan `lucide-react` para los iconos.

## 🧱 Componentes Estructurales

### 1. StepContainer (`components/common/stepContainer.tsx`)

> **Descripción:** Proporciona un contenedor de diseño estandarizado para un solo paso de formulario. Incluye una sección de título, el contenido del paso y un área de pie de página dedicada a la navegación.

| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `title` | `string` | Título del paso actual. |
| `icon` | `ReactNode` | Icono opcional que se muestra junto al título. |
| `children` | `ReactNode` | El contenido principal del formulario. |
| `footer` | `ReactNode` | Contenido para el pie de página (típicamente `StepNavigation`). |

### 2. StepNavigation (`components/common/stepNavigation.tsx`)

> **Descripción:** Componente para manejar la navegación entre pasos, incluyendo botones 'Anterior', 'Siguiente' y 'Finalizar', con deshabilitación condicional.

| Propiedad | Tipo | Descripción | |
| :--- | :--- | :--- | :--- |
| `prevStep` | `() => void` | Handler para navegar al paso anterior (se oculta si no se proporciona). |
| `nextStep` | `() => void` | Handler para navegar al siguiente paso. |
| `handleSubmit` | `() => void` | Handler para la acción final (solo se usa en el último paso). |
| `canProceed` | `boolean` | Determina si el botón principal ('Siguiente'/'Finalizar') debe estar habilitado. |
| `isLastStep` | `boolean` | Si es verdadero, el botón 'Siguiente' cambia a 'Finalizar' y llama a `handleSubmit`. |

### 3. ConfirmationModal (`components/common/confirmationModal.tsx`)

> **Descripción:** Un componente modal reutilizable utilizado para mostrar un mensaje de confirmación o éxito.

| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `isOpen` | `boolean` | Controla la visibilidad del modal. |
| `onClose` | `() => void` | Función a llamar cuando el modal se cierra. |
| `title` | `string` | El título del mensaje de confirmación. |
| `message` | `string` | El mensaje principal de confirmación. |

## 📐 Componentes de Formulario (UI Primitives)

### 1. FormInputGroup (`components/common/formInputGroup.tsx`)

> **Descripción:** Wrapper que proporciona una estructura estándar para los *inputs*, incluyendo etiqueta, un contenedor para posicionamiento relativo (para iconos) y mensajes de validación.

### 2. FormElement (`components/common/formElement.tsx`)

> **Descripción:** Componente *wrapper* que inyecta un conjunto base de clases estandarizadas de Tailwind CSS en su elemento hijo (`<input>` o `<select>`) para asegurar un estilo consistente.

### 3. SimpleToggle (`components/common/simpleToggle.tsx`)

> **Descripción:** Un componente básico para un *switch* (checkbox estilizado) utilizado para habilitar o deshabilitar una opción simple.

### 4. ServiceToggleWithCount (`components/common/serviceToggleWithCount.tsx`)

> **Descripción:** Combina un *switch* para un servicio opcional con un campo de entrada numérico asociado que aparece cuando el servicio está habilitado.

### 5. TravelerCounter (`components/common/travelerCounter.tsx`)
> **Descripción:** Control dedicado para incrementar y decrementar la cantidad de pasajeros (travelerCount), aplicando límites mínimos (MIN_TRAVELERS) y máximos (MAX_TRAVELERS) definidos.

