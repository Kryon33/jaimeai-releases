JAIMEAI - Motor nativo inicial

Archivo: JAIMEMotor.dll
Arquitectura: Windows x64
Interfaz exportada: jaimeai_init, jaimeai_process, jaimeai_result, jaimeai_shutdown

IMPORTANTE: esta es una DLL de prueba de integracion. Exporta la interfaz
que espera JAIMEAI3.py y permite comprobar la carga desde Helios, pero
todavia NO realiza deteccion, seguimiento ni procesamiento de imagen.
jaimeai_process devuelve 0 y el wrapper conserva el frame original.

