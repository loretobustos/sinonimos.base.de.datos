# sinonimos.base.de.datos

SINÓNIMOS
---------------------------------
1. Crear Usuario Corredora con privilegos de create view, create any view y drop view

2. Cargar la base de datos en Corredora

3. Crear Usuario Corredora_Respaldo con privilegos de create view, create any view y drop view

4. Conectar a Corredora_Respaldo

5.Desde el usurio Corredora_Respaldo
select * from corredora.empleado;
--No se puede acceder a la información de usuario1

6. Conectar a Sys con rol de Sysdba:
--sys otorgará privilegio de consulta al Usuario Corredora_Respaldo sobre la tabla empleado del Usuario Corredora

grant select on corredora.empleado to corredora_respaldo; 

Creación de sinónimos
------------------------
Un sinónimo en Oracle, es una representación local o pública de un objeto perteneciente a un esquema. 
Sirve para poder hacer referencia a aquel objeto sin tener que anteponer su esquema. 
Un sinónimo público puede ser visto por todos los usuarios, pero uno privado, 
sólo por el usuario que lo creó.

7. Creación de sinónimo público en el usuario sys y asignación de permiso al usuario corredora_respaldo
create public synonym tabla_comuna for corredora.comuna;
grant select on tabla_comuna to corredora_respaldo;

8. Desde el usuario corredora_respaldo ver la tabla comuna del usuario corredora con el sinónimo
select * from tabla_comuna;

9. Creación de sinónimo privado en el usuario sys
create synonym tabla_empleado for corredora.empleado;

10. asignación de permiso al usuario corredora_respaldo del sinónimo privado
grant select on tabla_empleado to corredora_respaldo;
OBS: No puede asignar un sinónimo privado

11. Sys es dueño del sinonimo privado
select * from tabla_empleado;

12. Dar privilegio de insercion, borrado y actualización de datos 
al sinónimo al usuario corredora_respaldo
grant insert, delete, update on tabla_comuna to corredora_respaldo;

13. En el usuario corredora_respaldo
insert into tabla_comuna values (500,'Machali');
update tabla_comuna set nombre_comuna='Dalcahue' where id_comuna=500; 
delete from tabla_comuna where id_comuna=500; 

En Corredora_respaldo

14. Crear una vista usando el sinónimo de tabla comuna 
create or replace view vista1 as
select count(*) as "Cantidad Comunas"
from tabla_comuna; 

select * from vista1; 


ÍNDICES
------------------------------
Características de un Índice
-----------------------------------
En términos generales, un índice:
Es una estructura u objeto opcional que se asocia con tablas y clústeres.
Es un objeto que se crea en un esquema de la base de datos.
Es un objeto independiente lógica y físicamente de los datos de la tabla con el está 
asociado.
Almacena el valor de la(s) columna(s) que lo conforma(n) junto con su identificador 
de fila (ROWID)
--Proporciona una ruta de acceso más rápida a los datos de la tabla
--Se utiliza principalmente para aumentar el rendimiento de la consulta
--Es el medio principal para reducir el I/O a disco cuando se usan correctamente

Tipos de Índices
-----------------------------------
Existe distintos tipos de índices, cada uno de ellos con características particulares. 
El uso correcto de ellos permite que una aplicación sea escalable y de buen rendimiento. 
Algunos de los más utilizados son:
B-Tree: es el tipo de índice por defecto. Óptimo para columnas de alta cardinalidad 
(alto grado de valores distintos)
Unique: es una forma de índice B-tree, que garantizan que no hay dos filas de una 
tabla con valores duplicados en la(s) columna(s) que lo conforman.
Function-Based: considerar para las columnas que tienen funciones SQL aplicadas a ellas. 
Esto se puede usar con un índice B-tree o Bitmap

Sintaxis
-----------------------------------

CREATE [UNIQUE] INDEX [esquema.]nombre_índice
ON nombre_table (columna[, columna]...)
[nombre_tablespace ];

esquema: nombre del esquema de base de datos en donde se creará el índice.
nombre_índice: es el nombre del índice que se desea crear.
nombre_tabla: es la tabla sobre la cual se creará en índice
columna: especifica las columnas que conformarán el índice.
nombre_tablespace: es el tablespace en donde se almacenará el índice. Si no se especifica, el índice será creado en el tablesapace por defecto del usuario.

En el usuario Corredora:

Ejemplo índice B-Tree:
15. Se crea un índice simple para concatenar los datos del empleado

select appaterno_emp||' '||apmaterno_emp||' '||nombre_emp
from empleado;

create index idx_empleado_nombre on 
empleado(appaterno_emp||' '||apmaterno_emp||' '||nombre_emp);


16. Se crea un índice compuesto para búsqueda por run y fecha de nacimiento
del empleado.

select numrut_emp, fecnac_emp
from empleado;

create index idx_emp_rut_fecnac 
on empleado(numrut_emp, fecnac_emp);


Ejemplo índice basado en función:
17. Se crea un índice basado en función y operacion matemática para el calculo de la 
edad de los empleados

select appaterno_emp||' '||apmaterno_emp||' '||nombre_emp as "Empleado",
trunc((to_date('20/08/2024')- fecnac_emp)/365)as "Edad"
from empleado;

create index idx_emp_edad 
on empleado(trunc((to_date('20/08/2024')- fecnac_emp)/365));

18.Se crea un índice basado en funciones y operacion matemática para el calculo 
total de pago por propiedad.

select nro_propiedad, direccion_propiedad, 
trunc(valor_arriendo+valor_gasto_comun) as "Total"
from propiedad;

create index idx_propiedad_suma 
on propiedad(trunc(valor_arriendo+valor_gasto_comun));

Ejemplo índice Unique:
19.Se crea un índice único a la comuna nombre de la taba comuna  

create unique index idx_comuna_uniq_nom ON comuna(nombre_comuna);

insert into comuna values(seq_com.NEXTVAL,'Las Condes');

Borrar Indices
-----------------
DROP INDEX  [esquema.]nombre_índice

20.
drop index idx_emp_edad;





 
