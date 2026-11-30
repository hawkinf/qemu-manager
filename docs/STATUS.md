# STATUS — estado vivo de QEMU Manager

> **REGRA OBRIGATÓRIA (qualquer IA ou pessoa):** toda tarefa que altere este repositório DEVE terminar atualizando este arquivo
> ("Estado atual", "Pendências" e uma linha no "Log") **no mesmo commit** da mudança. Veja `AGENTS.md`.
> Se o estado aqui divergir do código, o código vale — corrija este arquivo.

Última atualização: 2026-11-10 (Codex) — correção do nome TAP; ponte do host ainda pendente.

## Objetivo
Gerenciador gráfico (WinForms) e scripts de máquinas virtuais QEMU, com perfis prontos para Windows, Linux, macOS e outras arquiteturas.

## Estado atual

- PXE Windows: corrigida a passagem do nome TAP com espaços, removendo aspas literais rejeitadas pelo QEMU.
| Módulo / área | Estado | Observações |
|---|---|---|
| GUI C# WinForms (`programa/QemuManager.cs`) | ✅ | Abas VMs/Principal/Hardware/Extra/Log; perfis; tooltips; iniciar VM |
| Ícones / recursos | ✅ | `app.ico` no exe e na janela; PNGs 16/32 embutidos |
| Salvar/carregar config (C#) | ✅ | Salvar, Carregar JSON, Abrir pasta; lê PascalCase e snake_case |
| Recursos avançados QEMU (C#) | ✅ | UEFI/pflash, 9p, kernel/initrd, boot, snapshot, RNG, balloon, TPM, hostfwd |
| Validação de caminhos | ✅ | Disco/QEMU/ISO/firmware/kernel com mensagens em português |
| Log da saída do QEMU | ✅ | Aba Log captura stdout/stderr e código de saída |
| GUI Python (`qemu-manager-definitivo.py`) | ✅ | Referência Tkinter; Iniciar no rodapé (pack bottom) + aba Principal; F5 |
| Script Linux | ✅ | `programa/qemu-manager-linux.sh` v1.0 — menu completo, `--self-test` inclui PXE bridge/TAP |

Legenda: ✅ pronto · 🔄 em andamento · ⏳ não iniciado · ⚠️ com problema.

## Como rodar / validar
```powershell
python G:\vm\qemu-manager-definitivo.py
Start-Process G:\vm\QemuManager.exe
cd G:\vm\programa\programa
.\compilar-qemu-manager.ps1
```
Requisitos: .NET SDK 8+, QEMU em `C:\Program Files\qemu\`, ISOs/discos em `G:\vm\` (VirtIO esperado em `G:\vm\virtio-win.iso`).
Configs das VMs: `%USERPROFILE%\QEMU_Manager_Configs\*.json`.
Linux: `bash programa/qemu-manager-linux.sh` (python3 + qemu-system + qemu-img). `--self-test` e `--check` disponíveis.

## Decisões de arquitetura (não reverter sem motivo)
- 2026-11-10 — Não adicionar aspas internas ao ifname no C#/Python; os lançadores já preservam argumentos com espaços. O log real mostrou aspas como parte do nome TAP.
- 2026-11-10 — ícones vivem em `programa/Resources/` e entram como `EmbeddedResource` + `ApplicationIcon`; a UI não depende de `app.ico` ao lado do exe.
- 2026-11-10 — C# WinForms é a versão atual no Windows; o Python permanece como referência.
- 2026-11-10 — aceleração no Windows é WHPX (`-accel whpx`).
- 2026-11-10 — `ProcessStartInfo.ArgumentList` para montar a linha do QEMU (aspas tratadas). Extra args respeitam aspas duplas.
- 2026-11-10 — PXE da LAN usa `-netdev tap/bridge` + `-device e1000,...,bootindex=1`. NAT (`user`) não enxerga o servidor PXE interno.
- 2026-11-10 — JSON é gravado em PascalCase; a leitura aceita também snake_case do Python.
- 2026-11-10 — repositório GitHub: github.com/hawkinf/qemu-manager.

## Pendências / riscos conhecidos
- Ponte TAP+cabo ainda não criada: automação da janela falhou (FrameArrived timeout); netsh bridge install informa que a criação exige Conexões de Rede. Boot DHCP/TFTP ainda não validado.
- Escopo de código pedido está entregue (GUI C#/Python, Linux, ícones, PXE LAN, GitHub).
- TPM emulado depende de `swtpm` com socket `./swtpm-sock`.
- Neste WSL não há `qemu-img`/`qemu-system-*` — o `--self-test` passou; VM real no Linux pede os pacotes QEMU.
- PXE na LAN (`192.168.200.5`): em `ncpa.cpl`, ponte TAP `OpenVPN TAP-Windows6` + placa **cabo** (`192.168.200.111`). Sem essa ponte a VM não recebe DHCP do servidor. O app avisa e oferece abrir `ncpa.cpl`.
- `G:\vm\virtio-win.iso` ainda não está neste PC.

## Como continuar (qualquer IA)
1. Leia `AGENTS.md`, este arquivo e `docs/ARCHITECTURE.md`.
2. `git status`, `git log --oneline -15`.
3. Pegue a primeira pendência acima (ou pergunte ao usuário) e trabalhe em passos pequenos.
4. Atualize este arquivo e commite junto com a mudança.

## Log (mais recente primeiro; acrescente uma linha por tarefa)
- 2026-11-30 — Claude Sonnet 5.5 — cópias soltas da raiz (`QemuManager.csproj/.cs`, `AppIcons.cs`, `Resources/` etc.) movidas para `C:\develop\Qemu_backup_raiz_20261130`: o csproj da raiz compilava `programa/` junto e dava CS0579/CS0101 no `run.ps1`; o exe antigo em `dist/x64` ainda tinha o bug `-accel`+`accel=`. Só `run.ps1` ficou na raiz. Validar: `.un.ps1 -Arch x64 -NoRun` publica `distd\QemuManager.exe` sem erro; iniciar a VM não dá mais “-accel and -machine accel= are incompatible”.
- 2026-11-10 — Codex — removidas aspas internas de ifname TAP em C#/Python; ponte do host permanece pendente por falha de captura da UI. Validação: dotnet publish passou; py_compile passou; cópias de uso atualizadas. Testes QEMU headless (monitor/QMP) excederam timeout e foram encerrados, sem confirmar abertura TAP nem boot PXE.
- 2026-11-10 — Grok 4.6 — Perfil **Teste PXE (rede interna)** com RAM 4G (era 2G). Validar: fechar o Python, abrir de novo, escolher o perfil — Hardware → RAM = 4G.
- 2026-11-10 — Grok 4.6 — iPXE mostrou `10.0.2.15` / virtio-net: o Iniciar usou o perfil Windows 10 (NAT) em vez do TAP. Combo aplica o perfil na hora; boot PXE força TAP+e1000; se não houver Ponte de Rede, avisa `192.168.200.5` e abre `ncpa.cpl`. Validar: fechar Python, abrir de novo, escolher **Teste PXE (rede interna)** (campos mudam sozinhos), Iniciar — criar a ponte TAP+cabo quando o aviso aparecer.
- 2026-11-10 — Grok 4.6 — Python: o Notebook com expand empurrava **Iniciar** para fora da janela (aba Extra cresceu com TAP). Agora o rodapé empacota antes; há **▶ Iniciar** na aba Principal e F5. Validar: fechar o Python, `python G:\vm\qemu-manager-definitivo.py`, ver o botão no rodapé e ao lado de Carregar.
- 2026-11-10 — Grok 4.6 — Entrega: HANDOFF/AGENTS com paths reais; gitignore das cópias na raiz do clone; exe e Python em `G:\vm\`; push GitHub. Validar: `python G:\vm\qemu-manager-definitivo.py` e https://github.com/hawkinf/qemu-manager
- 2026-11-10 — Grok 4.6 — Perfil **Teste PXE (rede interna)**: TAP/bridge (não NAT), NIC e1000, boot n, bootindex=1, DiskIf none. Extra ganhou TAP/bridge, MAC, TFTP, bootfile. ifname com espaço vai entre aspas (`ifname="OpenVPN TAP-Windows6"`). Linux: NetMode bridge / br0. Validar: Python/C# → perfil "Teste PXE (rede interna)"; Linux `bash programa/qemu-manager-linux.sh --self-test`.
- 2026-11-10 — Grok 4.6 — QEMU recusava `-accel whpx` + `-machine q35,accel=whpx` e saía na hora; a GUI Python dizia “VM iniciada”. Agora só `-accel whpx -machine q35`. Se o QEMU morrer, mostra last-qemu.log. PXE usa bootindex=1. Validar: fechar o Python, abrir de novo, Iniciar — tem de abrir a janela do QEMU.
- 2026-11-10 — Grok 4.6 — `programa/dist/` fora do git (exe 69 MB). Repo: https://github.com/hawkinf/qemu-manager
- 2026-11-10 — Grok 4.6 — script Linux reescrito (paridade de args com o C#, KVM/TCG, presets, editar/excluir/snapshots, `--print-args`/`--self-test`). Self-test no WSL Ubuntu 22.04: PASSOU (exit 0). Publicar em github.com/hawkinf/qemu-manager. Validar: `bash programa/qemu-manager-linux.sh --self-test`.
- 2026-11-10 — Grok 4.6 — paridade C# com o Python: salvar/carregar, UEFI/pflash, 9p, kernel/initrd/append, boot, snapshots (`qemu-img snapshot -l`), RNG/balloon/TPM, hostfwd, validação de caminhos, aba Log, perfis extras e `qemu-manager-linux.sh`. `dotnet publish` ok; exe abre com título QEMU Manager. Validar: Salvar uma VM, recarregar a lista, Iniciar (sem QEMU a mensagem deve ser amigável) e ver a aba Log.
- 2026-11-10 — Grok 4.6 — ícones profissionais em `programa/Resources/` (app.ico 16–256 + 12 PNGs), embutidos no csproj, janela/abas/botões usam `AppIcons`; `dotnet publish` ok, exe em `programa/publish/QemuManager.exe` com ícone associado 32x32. Validar: abrir o exe e conferir ícone da janela, abas e botões Atualizar/Iniciar/Editar/Excluir.
- 2026-11-10 — projeto criado com o padrão de handoff (Grok 4.6).
