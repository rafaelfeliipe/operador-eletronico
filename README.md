# Operador Eletrônico — Gerador LAPA 1.3.1 (Portal Restrito)

Portal web isolado do módulo **Operador Eletrônico (PRODESP / VHI / SGP)**, protegido por tela de login com criptografia **PBKDF2-HMAC-SHA256 + AES-256-CBC + HMAC-SHA256**.

## Como funciona
- Apenas a tela de login e o cofre criptografado (`vault.js`) são publicados neste repositório.
- O módulo completo e os modelos `.xlsx` são descriptografados exclusivamente na memória do navegador após informar usuário e senha válidos.
- Para atualizar o módulo ou alterar a senha de acesso, execute `atualizar-portal-operador.bat` na pasta privada do DeathCore RH e faça `git push` neste repositório.