# Entrega final de la actividad

Nombre: Juan José Villamil

Grupo: Mañana

Fecha: 14/05/2026

## 1. Resumen del trabajo realizado

Describe brevemente qué hiciste durante la actividad.

Respuesta: Realicé la depuración técnica y optimización visual de la plataforma AgroSmart. El trabajo consistió en identificar y corregir errores de sintaxis en HTML y CSS que impedían la visualización correcta, sincronizar los selectores de JavaScript con el DOM para habilitar la funcionalidad del formulario y ajustar la lógica matemática para garantizar cálculos de producción precisos y dinámicos

## 2. Errores principales corregidos

Menciona al menos cinco errores que encontraste y corregiste.

1. Error de envío (HTML): Se corrigió el atributo type="buttom" por type="submit" en el botón de registro para permitir que el formulario procesara los datos
2. Sintaxis de diseño (CSS): Se corrigieron errores de escritura en propiedades clave como grid-template-columns, background-color y width, que impedían que el diseño fuera responsivo y tuviera color
3. Tipado de datos (JS): Se implementó la conversión de datos mediante Number() al capturar valores de los inputs, evitando que los números se concatenaran como texto al sumar la producción
4. Lógica de promedios (JS): Se cambió el cálculo de promedios de un valor estático (dividir por 6) a uno dinámico basado en la longitud real del arreglo de registros (registros.length)
5.Sincronización de IDs: Se unificaron los nombres de los IDs entre el HTML y los selectores de JavaScript (getElementById), resolviendo el problema de que el botón "no hacía nada" al presionarlo

## 3. Herramientas usadas

¿Qué herramientas de diagnóstico usaste?

Respuesta: Para el diagnóstico y corrección utilicé las Herramientas de Desarrollador de Google Chrome (específicamente la Consola para detectar errores de referencia en JS y el Inspector para probar cambios en el CSS en tiempo real) y el editor VS Code para la edición final del código fuente

## 4. Resultados de prueba

Después de ingresar los datos de la semana, escribe los resultados obtenidos.

| Indicador | Resultado obtenido |
|---|---:|
| Total de leche | 2.00 L  |
| Promedio diario de leche | 2.00 L |
| Total de maíz | 4.00 kg |
| Promedio diario de maíz | 4.00 kg |
| Total de lluvia | 4 mm |

## 5. Capturas requeridas

Pega o adjunta: 

- Captura de la página funcionando.
- Captura de la consola sin errores críticos.
- Captura de la tabla de registros.

## 6. Reflexión final

¿Cómo te ayuda la depuración inicial a crear mejores páginas web?

Respuesta: La depuración inicial es fundamental porque permite establecer una base de código limpia y funcional antes de escalar un proyecto. Ayuda a crear mejores páginas web al garantizar que la interfaz sea predecible para el usuario, que los datos se procesen con integridad matemática y que el diseño se adapte correctamente a diferentes dispositivos, evitando errores en cascada que son más difíciles de corregir en etapas avanzadas
