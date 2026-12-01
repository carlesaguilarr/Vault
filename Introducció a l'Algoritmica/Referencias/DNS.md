Siglas de *Domain Name System* (Sistema de Nombres de Dominio): base de datos distribuida diseñada por **Paul Mockapetris (1983)** que traduce nombres de dominio legibles para las personas en direcciones IP (y viceversa en la resolución inversa) mediante el **puerto 53**.

- **Espacio de nombres jerárquico**: reemplaza el antiguo archivo plano `hosts` mediante un árbol de dominios (**gTLD, sTLD, ccTLD, SLD, subdominios**) delegados desde **ICANN** (y Red.es) formando identificadores únicos **FQDN**.
- **Consultas y servidores**: admite consultas **recursivas** e **iterativas**, servidas por servidores **primarios (*master*)**, **secundarios (*slave*)**, **caché (*hint*)** y **reenviadores (*forward*)** (software habitual: **BIND**).

*Aparece en:* [[3 Sistemas Operativos, Licencias y Arranque]], [[4 Redes de Ordenadores, TCP-IP y Servicios de Internet]].
