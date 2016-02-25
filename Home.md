Caso de uso Gestion de cliente

usuario: vendedor

objetivo: registrar el perfil de un nuevo cliente

precondicion:


Camino principal: 

1. el usuario ingresa a opcion registrar nuevo cliente
2. el sistema despliega interfaz con campos a completar:

tipodoc
num_doc
nombre
apellido
calle
nro
codpostal
telefono
email

3. el usuario captura los datos del paso 2, siendo ellos optativos el campo telefono y email.
4. el sistema valida que el documento ingresado no se encuentre dado de alta previamente ybusca el ultimo identificador de cliente utilizado e incrementando uno pide confirmar el alta
5. el usuario confirma
6. la ficha del nuevo cliente es registrada con el identificador calculado en paso 4 y un mensaje de confirmacion 
es retornado al usuario.
7. fin


Camino alternativo: la persona ya se encuentra registrada






postcondicion:


