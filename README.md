# Base robótica omnidireccional de Printabot

Esta plataforma combina un chasis diseñado para mecanizado CNC con soportes de servos impresos en 3D. Sus cuatro ruedas Mecanum de 60 mm permiten avanzar, desplazarse lateralmente y girar sobre el sitio. Por ejemplo, la base puede acercarse de lado a una mesa sin cambiar la orientación del frontal.

<p align="center">
  <img src="docs/base.png" width="640" alt="Vista de Fusion del chasis montado con las cuatro ruedas Mecanum y la tapa superior">
</p>

## Cómo funciona

Cada servo acciona una rueda. Los rodillos inclinados a 45° hacen que cada rueda aporte una fuerza longitudinal y otra lateral. Al invertir el sentido de giro de una pareja de ruedas en diagonal, las fuerzas longitudinales se compensan y las laterales se suman. Así se consigue el desplazamiento de lado.

La tapa superior se desmonta con cuatro tornillos para acceder al interior. Los soportes de TPU sujetan los servos al chasis y tienen alojamientos hexagonales para que las tuercas no giren durante el montaje.

<p align="center">
  <img src="docs/soportes.png" width="460" alt="Cuatro soportes de servo en Fusion con los alojamientos hexagonales para las tuercas">
</p>

## Archivos de diseño

| Archivo | Contenido |
| --- | --- |
| [Conjunto completo · STEP v30](CAD/Robotic_base_CNC_v30.step) | Abre este modelo en Fusion u otro programa CAD para explorar el montaje y consultar medidas. |
| [Soportes de servo · Fusion F3D](CAD/Servo_holders_for_TPU_printing_5-40.f3d) | Revisión posterior para impresión en TPU con alojamientos de 5,40 mm entre caras. |

La vista general procede de una revisión de Fusion posterior a la v30. El STEP conserva los soportes originales. Para probar el ajuste de las tuercas, imprime primero un soporte del archivo F3D y comprueba que las tuercas entren a presión y queden inmovilizadas antes de imprimir los cuatro.
