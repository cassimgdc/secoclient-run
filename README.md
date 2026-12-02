# secoclient-run

Instalador Linux do cliente **SecoClient 7.0.12.1** (Huawei, 64 bits), usado pelo
[Ápeiron](#ápeiron) para ligar a **UniVPN** dentro do Debian do WSL, ao lado da VPN Cisco.

| Arquivo | SHA-256 |
| --- | --- |
| `secoclient-linux-64-7.0.12.1.run` | `35a4bf2cf32b3aea134892b827922c38179d0641f211ed3a5aaf0dcbd8e0d068` |

## Onde baixar

- Release **7.0.12.1** (endereço principal):
  `https://github.com/cassimgdc/secoclient-run/releases/download/7.0.12.1/secoclient-linux-64-7.0.12.1.run`
- Cópia no próprio repositório (reserva):
  `https://raw.githubusercontent.com/cassimgdc/secoclient-run/main/secoclient-linux-64-7.0.12.1.run`

Conferir no Windows (PowerShell):

```powershell
(Get-FileHash .\secoclient-linux-64-7.0.12.1.run -Algorithm SHA256).Hash
```

## Ápeiron

Quando o Ápeiron não acha o `.run` no computador (pasta do app, Downloads ou Área de Trabalho),
ele baixa deste repositório, confere o SHA-256 acima e só então instala. Se o arquivo não bater,
ele é descartado e o app pede para escolher o `.run` à mão.

O SecoClient é software da Huawei; este repositório só guarda o instalador original, sem alterações.
