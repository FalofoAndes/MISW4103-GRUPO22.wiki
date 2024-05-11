# Pros y contras herramientas VRT Backstop - Resemble
## Backstop
Herramienta| Pros | Contras |
--|--|--|
Backstop |Cuenta con Puppeteer como herramienta integrada , facilitando la toma de Printscreen's de la aplicación a probar| Tiene un alto costo en la curva de aprendizaje, ya que va mas enfocado a equipos de desarrollo. 
|| Viene con un reporte ya predeterminado, intuitivo y fácil de entender, para cualquier usuario.|* Al escanear y comparar las páginas completas se ve afectado el rendimiento del HW al tener un alto consumo de recursos físicos. |
|| Tiene la ventaja de utilizar selectores CSS |

## Resemble

Herramienta| Pros | Contras |
--|--|--|
Resemble| Muy Personalizable: Permite la configuración de nivel de tolerancia en la comparación de imágenes, así mismo la exclusión de objetos al momento de la prueba | Alta riesgo de generar Falsos-Positivos: Por su algoritmo de análisis por Pixel, en las pruebas GUI, pueden existir muchas lateras de error, a sencillos y normales diferencias de Pixeles entre imágenes.|  
||Tiene la flexibilidad de crear reportes customizables en HTML, con el fin de dar información precisa a las diferencias encontradas entre las imágenes.| Al realizar comparación de imágenes en alto volumen, puede verse afectado el rendimiento del HW al impactar el alto consumo recursos físicos|
||Al ser de Cod abierto, cuenta con información suficiente para agilizar la curva de aprendizaje, también con el respaldo de una comunidad alimenta la documentación y el know-how de su experiencia. |* Al no venir con un template HTML standar, claro e intuitivo, el reporte de resultados puede ser tan flexible, como complejo, según lo que se requiera mostrar, estos se ve reflejado en un alto costo de tiempo invertido.|
