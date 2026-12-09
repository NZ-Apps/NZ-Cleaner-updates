# NZ-Cleaner — canal público de atualizações

Este repositório contém **somente** o manifesto de atualização e os instaladores
verificados do NZ-Cleaner. O código-fonte é privado.

## Como o app atualiza

1. O NZ-Cleaner consulta `latest.json` na branch `main` deste repositório no startup e a
   cada 24 horas.
2. Se a versão publicada for maior que a instalada, o app mostra um aviso.
3. Ao confirmar, baixa o instalador, confere o **SHA-256** e o tamanho, e executa o
   instalador Inno Setup em modo silencioso.
4. O app fecha e a nova versão abre atualizada.

O app **não envia dados do usuário**; a consulta é um `GET` anônimo com
`User-Agent: NZ-Cleaner/<versão>`.

## Manifesto

```json
{
  "schemaVersion": 1,
  "channel": "main",
  "version": "0.1.1",
  "publishedAt": "2026-12-10T12:00:00Z",
  "installerUrl": "https://github.com/NZ-Apps/NZ-Cleaner-updates/releases/download/v0.1.1/NZ-Cleaner-0.1.1-setup.exe",
  "sha256": "HEX64",
  "sizeBytes": 60000000,
  "minOs": "10.0.19045",
  "releaseNotesUrl": "https://github.com/NZ-Apps/NZ-Cleaner/releases/tag/v0.1.1",
  "mandatory": false
}
```

Contrato completo: [`latest.schema.json`](latest.schema.json).

## Verificação manual

```powershell
$m = Invoke-RestMethod https://raw.githubusercontent.com/NZ-Apps/NZ-Cleaner-updates/main/latest.json
Invoke-WebRequest $m.installerUrl -OutFile setup.exe
(Get-FileHash setup.exe -Algorithm SHA256).Hash.ToLower() -eq $m.sha256
```

Se o hash não bater, **não execute** o instalador.

## Avisos

- Releases deste canal são geradas a partir da branch `main` do repositório privado.
- O CDN do `raw.githubusercontent.com` pode levar alguns minutos para propagar um novo
  manifesto.
- Enquanto não houver assinatura de código, o Windows SmartScreen pode exibir um aviso.
  Baixe apenas deste repositório e confira o hash.
