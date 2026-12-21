# Listar programas instalados no Windows (PowerShell)

Script em PowerShell que lista todos os programas instalados no Windows e salva o resultado em um arquivo de texto.

## O que ele faz

- Consulta os programas instalados via Windows Installer (MSI).
- Consulta as chaves de desinstalação do registro (`Uninstall`), incluindo programas 32 bits em sistemas 64 bits e instalações do usuário atual.
- Une as duas listas, remove duplicatas e exibe nome e versão em tabela.
- Salva a lista em `C:\InstalledPrograms.txt`.

## Como usar

1. Abra o **PowerShell** como administrador.
2. Execute o script:

```powershell
.\listar-programas.ps1
```

3. Confira a lista na tela ou no arquivo `C:\InstalledPrograms.txt`.
