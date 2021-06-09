Si estas aquí es por que ya instalaste el hubot en tu local, escribiste algún script de prueba y lo quieres integrar a Slack.

Vas al menú principal de tu workspace en slack, selecciona administrar y luego gestionar aplicaciones.

En la vista de aplicaciones de slack, busca Hubot y haz click en el, de esta manera estas creando el hubot.

En la vista de descripción del Hubot selecciona "añadir a slack".

Bautiza a tu Hubot con un nombre copado y luego selecciona "Añadir Integración con Hubot".

Un vez hayas integrado el Hubot, va a ver lo siguiente: HUBOT_SLACK_TOKEN=xoxb-TU_SLACK_TOKEN guardalo vas a necesitar para más tarde, en esta vista puedes configurar tu hubot para que tengo una look and feel distinto y demás opciones.

Volvés a tu slack y en el listado de apps (justo debajo de tus contactos) agrega el hubot.

En la terminal escribe el siguiente comando en el directorio de tu hubot. ￼HUBOT_SLACK_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx ./bin/hubot --adapter slack

Listo ya puedes testear! recuerda que cada vez que realices cambios debes bajar la terminar y volver a escribir el comando el punto 7.

Espero te sirva de ayuda.
