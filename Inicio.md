# ✈️ Globetrotter: Sistema de Reserva Multi-Paso

Este sistema implementa un flujo de reserva completo en 4 pasos, manejando la lógica de estado, la validación y el cálculo de costos en un entorno React/Next.js.

## 🏛️ Arquitectura del Proyecto

El proyecto sigue una arquitectura modular basada en el patrón **Container/Presenter** y **Custom Hooks** para la gestión de estados:

| Carpeta | Descripción | Componentes Clave |
| :--- | :--- | :--- |
| `app/` | Contiene el *entry point* de la aplicación, el layout global y los estilos. | `page.tsx`, `layout.tsx`, `globals.css` |
| `hooks/` | **Lógica central de la aplicación.** Contiene el *hook* que gestiona todo el estado del flujo. | `useBookingFlow.ts` |
| `components/` | Contiene toda la jerarquía de la UI, separada por pasos y componentes comunes. | `stepContainer.tsx`, `stepNavigation.tsx`, `confirmationModal.tsx` |
| `types/` | Definiciones de tipos e interfaces de TypeScript para el estado y los datos del formulario. | `BookingState`, `BookingFormData`, `StepProps` |
| `utils/` | Funciones de ayuda como validación y cálculo de costos. | `validation.ts`, `calculateTotalCost.ts` |
