# Write-ups OWASP Juice Shop

Exploitation de vulnérabilités sur [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), une application volontairement vulnérable, dans un cadre pédagogique (Epitech). Chaque write-up détaille la méthodologie, les preuves et le classement OWASP Top 10.

| Write-up | Vulnérabilité | OWASP Top 10 (2021) |
|---|---|---|
| [Payback Time](ImproperInputValidation-3-PaybackTime.md) | Faille de logique métier | A04 – Insecure Design |
| [Upload Size](ImproperInputValidation-3-UploadSize.md) | Contournement de la taille d'envoi | A05 – Security Misconfiguration |
| [Upload Type](ImproperInputValidation-3-UploadType.md) | Contournement du type de fichier | A03 – Injection |
| [Poison Null Byte](ImproperInputValidation-4-PoisonNullByte.md) | Contournement du filtre d'extension | A03 – Injection |
| [Login Amy](SensitiveDataExposure-4-LoginAmy.md) | Exposition de données sensibles | A02 (cryptographie et données sensibles) |

> Ces techniques ne doivent être utilisées que sur des systèmes pour lesquels vous avez une autorisation.
