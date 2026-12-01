Programas ligeros (*boot loaders* como **GRUB/GRUB2**, LILO o NTLDR) encargados de ejecutar la secuencia de arranque (*booting*) tras la BIOS/UEFI para preparar el entorno y cargar el [[Sistema operativo|sistema operativo]] (incluyendo arranques duales).

- **MBR (*Master Boot Record*)**: situado en el sector 0 (512 bytes); incluye el **IPL (*stage 1*)** de 446 bytes y la **tabla de particiones** de 64 bytes (máximo 4 particiones primarias y discos de 2 TB). GRUB añade un *stage 1.5* (21 sectores) y un *stage 2* de configuración.
- **GPT (*GUID Partition Table*)**: alternativa moderna sobre **UEFI** que elimina el límite de 2 TB, admite hasta 128 particiones en Windows y guarda copias redundantes para recuperación.

*Aparece en:* [[3 Sistemas Operativos, Licencias y Arranque]].
