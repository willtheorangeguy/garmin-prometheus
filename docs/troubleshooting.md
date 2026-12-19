# Troubleshooting

## Set URL and token

Check that the program is named `WLPrometheus.prg` and the generated file is `WLPrometheus.SET`. Install the program first and disconnect before reconnecting for the settings. Use the [configuration script](getting-started.md) from the same release.

## Stale readings

Hold UP and open **Connection**. Check that the phone can reach the gateway’s `/health` endpoint over HTTPS with the same VPN settings. A healthy process can still lack data. Check the scope `prometheus` and the source metric `up`.

## Signature check failed

Download the release again and compare `Get-FileHash ./WLPrometheus.prg` in PowerShell with the SHA-256 entry for your profile’s download. Use the production program from the [correct folder](compatibility.md). Simulator test programs belong in the simulator.
