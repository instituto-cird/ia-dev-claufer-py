# Lab 1 · Decisión

## 1. Tabla de resultados
(pegar aquí el contenido de resultados/resumen.md)
| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 19612 | 168.3 | 0.0 |
| nube-chico | 20/20 | 0 | 15755 | 112.1 | 0.0 |
| nube-grande | 20/20 | 0 | 6345 | 89.4 | 0.0 |
(ia-dev-template) 


## 2. Gráfico
![Aciertos contra gasto](resultados/grafico.svg)
![alt text](image.png)


## 3. Casos importantes
- Reclamo R__:
id	texto	categoria_esperada
R01	Me cobraron dos veces la misma compra en Farmacia Central el 3 de noviembre, 185.000 Gs cada una. Solo hice una compra.	cobro_duplicado
R02	PedÃ­ la devoluciÃ³n de una compra cancelada hace 15 dÃ­as y todavÃ­a no me acreditaron el dinero.	reembolso_pendiente
R03	Aparecen tres compras en una tienda de Miami que yo no hice. Mi tarjeta estÃ¡ conmigo.	sospecha_fraude
R04	Â¿CuÃ¡l es el lÃ­mite diario para pagar con QR en comercios adheridos?	consulta
R05	La app me da error 500 cada vez que intento ver mis movimientos.	error_tecnico
R06	En el extracto figura dos veces el dÃ©bito de la cuota del gimnasio de este mes.	cobro_duplicado
R07	El comercio aceptÃ³ la devoluciÃ³n pero en mi cuenta no se ve el crÃ©dito desde hace tres semanas.	reembolso_pendiente
R08	RecibÃ­ un SMS pidiendo mi clave para 'desbloquear' la cuenta y despuÃ©s vi una transferencia que no reconozco.	sospecha_fraude
R09	Â¿CÃ³mo cambio el correo electrÃ³nico asociado a mi cuenta?	consulta
R10	Intento pagar con la tarjeta en la web y el botÃ³n de confirmar no responde, probÃ© en dos navegadores.	error_tecnico
R11	PaguÃ© el almuerzo en Restaurante El ParrÃ³n y se cobrÃ³ el monto dos veces, una a las 12:31 y otra a las 12:32.	cobro_duplicado
R12	DevolvÃ­ un producto defectuoso el 20 de octubre; el comercio dice que ya lo procesÃ³, pero no veo el dinero.	reembolso_pendiente
R13	Hay un cargo de 50 dÃ³lares de una suscripciÃ³n que nunca contratÃ©, desde un paÃ­s donde nunca estuve.	sospecha_fraude
R14	Â¿QuÃ© comisiÃ³n cobran por las transferencias a otros bancos?	consulta
R15	Desde la actualizaciÃ³n de ayer, la app se cierra sola al abrir la secciÃ³n de pagos.	error_tecnico
R16	El comercio me dijo que la devoluciÃ³n saliÃ³ hace 10 dÃ­as, pero en el extracto solo veo el cobro original.	reembolso_pendiente
R17	No reconozco un cobro de la estaciÃ³n de servicio, aunque quizÃ¡s lo hizo mi hijo con la tarjeta adicional. Â¿Pueden revisar?	sospecha_fraude
R18	El pago figura como rechazado en la app, pero el comercio dice que le llegÃ³ y en mi cuenta se descontÃ³.	error_tecnico
R19	Â¿Puedo pedir un reembolso si el comercio cerrÃ³ y no responde?	consulta
R20	Veo dos cargos iguales del supermercado, aunque ese dÃ­a hice dos compras parecidas. No estoy segura de si uno estÃ¡ repetido.	cobro_duplicado

## 4. Regla de ruteo de modelos
| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|Reclamos de volumen alto y sencillo|nube-grande|Porque se obtuvo 20/20,se utilizó la menor cantidad de Tokens y tiene la confianza alta en el 90% de los reclamos|||

## 5. Lo que el chequeo no verifica