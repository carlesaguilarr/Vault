Conjunto de técnicas matemáticas destinadas a proteger la **confidencialidad, integridad, autenticidad y no repudio** de las comunicaciones digitales.

- **Cifrado simétrico vs. asimétrico**: el simétrico comparte una única clave (riesgo al transmitirla); el asimétrico usa una **clave pública** (para cifrar) y una **clave privada** secreta (para descifrar), base de SSL/[[Protocolo HTTP y HTTPS|HTTPS]].
- **Firma digital y certificados**: genera un resumen ***hash*** (MD5, SHA-1/SHA-2) del mensaje y lo cifra con la **clave privada** del remitente; el receptor lo verifica con la clave pública avalada por una **Autoridad Certificadora** (FNMT-CERES, FESTE, IPSCA, VeriSign; certificados B1/B2/B3).
- Su seguridad depende también de la generación criptográficamente imprevisible de claves ([[Algoritmos deterministas y no deterministas]]).

*Aparece en:* [[4 Redes de Ordenadores, TCP-IP y Servicios de Internet]], [[8 Técnicas para el Diseño de Algoritmos]].
