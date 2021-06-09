### Si estas aquí es por que ya instalaste el Hubot en tu local, escribiste algún script de prueba y lo quieres integrar a Slack.

1. Vas al menú principal de tu workspace en slack, selecciona administrar y luego gestionar aplicaciones.

2. En la vista de aplicaciones de slack, busca Hubot y haz click en él, de esta manera estas creando el Hubot.

3. En la vista de descripción del Hubot selecciona **"añadir a slack"**.

4. Bautiza a tu Hubot con un nombre copado y luego selecciona **"Añadir Integración con Hubot"**.

5. Un vez hayas integrado el Hubot, vas a ver lo siguiente: `HUBOT_SLACK_TOKEN=xoxb-TU_SLACK_TOKEN` guárdalo, lo vas a necesitar para más tarde, en esta vista puedes configurar tu Hubot para que tenga un look and feel distinto y demás opciones.

6. Volvés a tu slack y en el listado de apps (justo debajo de tus contactos) agrega el Hubot.

7. En la terminal escribe el siguiente comando en el directorio de tu Hubot. ￼`HUBOT_SLACK_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx ./bin/hubot --adapter slack`

Listo ya puedes testear! recuerda que cada vez que realices cambios debes bajar la terminar y volver a escribir el comando el punto 7.

Espero te sirva de ayuda.
