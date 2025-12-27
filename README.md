# Config_PowerShell
Guía paso a paso para personalizar PowerShell, cubriendo la apariencia, el comportamiento al iniciar, los atajos y los conceptos básicos detrás del entorno de la terminal.
# PowerShell Personalizado — Banner, saludos y atajos

Un perfil de PowerShell que muestra:

- ASCII text y ASCII art al iniciar.
- Saludo dinámico según la hora.
- Información del sistema (fecha, procesos, versión).
- Atajos (hipervínculos) a apps y webs.
- Función para abrir enlaces y prompt personalizado.

-------------------

## Vista previa
Al abrir PowerShell verás:
- Un banner ASCII grande (en magenta).
- Una línea separadora.
- Un saludo según la hora del día.
- Fecha y hora actuales.
- Conteo de procesos en ejecución.
- Versión de PowerShell.
- Atajos clicables (si la terminal soporta OSC 8).
- Prompt con color verde.

<img width="1366" height="766" alt="PowerShell_moificado" src="https://github.com/user-attachments/assets/d7ddd086-d6fe-4107-b789-09417c0824be" />

-------------------

## Requisitos
- Windows con PowerShell (recomendado PowerShell 5.1 o PowerShell 7+).
- Descargar la Terminal y PowerShell en Microsoft Store
- Terminal que soporte secuencias OSC 8 para enlaces (Es por esto que se usa PowerShell).
- Permisos para ejecutar perfiles (posible cambio de `ExecutionPolicy`)[Es necesario mencionar
  que algunas computadoras ya tienen estos permisos activados].

-------------------

## Pasos
- Instala la terminal y PowerShell en Microsoft Store
- Se necesita entrar al PowerShell instalado en Microsoft Store.
- Una ves adentro irse a la configuración.
- Estando en la configuración pones PowerShell como perfil predeterminado.
- Ahi configuras la Aplicacion de terminal predeternuinada a Host de Consola de Windows.
- Para modificarlo a tu gusto en la parte inferior izquierda seleccionas PowerShell
  y bajas en el apartado de apariencia.
- Ya que termines guardas, vas a al PowerShell y pones $PROFILE.
- Buscas la dirección y modificas el archivo .ps1 (si no existe, crea un archivo con
  el siguiente nombre 'Microsoft.PowerShell_profile.ps1' y lo pones dentro de una carpeta llamada PowerShell.
- Ya creado ahi insertas el codigo que esta en el repositorio.
- Y con gusto propio puedes modificarlo a tu manera :) (Recuerda buscar paginas como Text to
  ASCII o Image to ASCII para el texto grande).
  
<img width="1366" height="766" alt="PowerShell - Visual Studio Code" src="https://github.com/user-attachments/assets/125424da-c472-4617-8507-b5f8cd247804" />

{Cabe aclarar que la función de Show-Greetings es una funcion con ayuda de la documentación
de PowerShell, donde pueden encontrar varios codigos por si les interesa}

-------------------

# Ayuda
Si necesitas alguna ayuda con el funcionamiento o el procedimiento de esta personalización 
puedes enviarme mensaje por Instagram o por mi Whatsapp :).

(Porfavor aclara que necesitas ayuda con eso)
