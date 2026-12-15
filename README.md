# Acessar partições ext4 no Windows usando WSL2

Este manual explica como anexar uma partição ext4 a uma distribuição Ubuntu no WSL2, acessar os arquivos pelo Linux ou pelo Explorador de Arquivos e configurar o anexo automático no logon do Windows.

> **Atenção:** faça backup antes de gravar. A partição será montada em leitura e gravação. Não a monte simultaneamente no WSL e em outro sistema operacional, e não use ferramentas do Windows que tentem escrever no ext4. Este procedimento não formata nem apaga arquivos.

## Pré-requisitos

- Windows 11 ou uma versão compatível do Windows 10 com WSL2 e suporte a `wsl --mount`.
- Uma distribuição Linux WSL2, como Ubuntu.
- Uma partição ext4 em um disco físico de dados. Não use o disco de inicialização do Windows.
- Permissão de administrador para anexar o disco e criar uma tarefa agendada.
- O disco não pode estar sendo usado pelo Windows ou por outro sistema operacional.

O Windows não identifica ext4 como um sistema de arquivos nativo. A coluna de sistema de arquivos pode aparecer vazia ou como desconhecida; confirme o formato pelo Linux antes de montar.

## 1. Preparar o WSL2

Se ainda não tiver uma distribuição instalada, abra o PowerShell e execute:

```powershell
wsl --install -d Ubuntu
```

Reinicie se o Windows solicitar e conclua a configuração inicial do Ubuntu. Confira as distribuições e suas versões:

```powershell
wsl --list --verbose
```

Se Ubuntu estiver na versão 1, converta-a para WSL2:

```powershell
wsl --set-version Ubuntu 2
```

## 2. Identificar o disco e a partição

No PowerShell, liste os discos físicos:

```powershell
Get-Disk | Format-Table Number,FriendlyName,PartitionStyle,OperationalStatus,IsOffline,Size
```

Liste as partições e associe-as ao número do disco:

```powershell
Get-Partition | Format-Table DiskNumber,PartitionNumber,DriveLetter,Type,Size
```

Anote o número do disco e o número da partição que deseja acessar. Os exemplos abaixo usam o disco `1` e a partição `1`; substitua-os pelos números corretos do seu computador. Não deduza o formato da partição apenas pelo que o Windows mostra.

## 3. Anexar e montar a partição

Abra o PowerShell **como administrador** e execute, usando os números identificados:

```powershell
wsl --mount \\.\PHYSICALDRIVE1 --partition 1 --type ext4
```

Sem a opção `--bare`, o WSL anexa o disco e monta a partição automaticamente. O caminho padrão segue o formato:

```text
/mnt/wsl/PHYSICALDRIVE<número-do-disco>p<número-da-partição>
```

Por exemplo, para o disco `1`, partição `1`:

```text
/mnt/wsl/PHYSICALDRIVE1p1
```

## 4. Acessar e verificar os arquivos

No terminal do Ubuntu, confirme que a partição aparece como ext4 e está montada:

```bash
lsblk -f
findmnt /mnt/wsl/PHYSICALDRIVE1p1
ls -la /mnt/wsl/PHYSICALDRIVE1p1
```

Substitua o caminho de exemplo pelos números reais. Se `lsblk` mostrar o dispositivo, mas a pasta que você abriu estiver vazia, verifique `findmnt`: talvez esteja olhando para uma pasta que não é o ponto de montagem.

No Explorador de Arquivos, use:

```text
\\wsl.localhost\Ubuntu\mnt\wsl\PHYSICALDRIVE1p1
```

Substitua `Ubuntu` pelo nome da sua distribuição e ajuste os números do disco e da partição. Também é possível navegar até esse caminho pelo painel **Linux** do Explorador.

## 5. Montar automaticamente ao entrar no Windows

Para um disco fixo, uma tarefa agendada pode anexá-lo ao WSL no logon. Execute o bloco abaixo em um PowerShell aberto **como administrador pela mesma conta que usa o Ubuntu**. Ajuste o disco e a partição antes de executar:

```powershell
$account = "$env:USERDOMAIN\$env:USERNAME"
$action = New-ScheduledTaskAction `
  -Execute "$env:WINDIR\System32\wsl.exe" `
  -Argument '--mount \\.\PHYSICALDRIVE1 --partition 1 --type ext4'
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $account
$principal = New-ScheduledTaskPrincipal `
  -UserId $account -LogonType Interactive -RunLevel Highest
$settings = New-ScheduledTaskSettingsSet `
  -StartWhenAvailable -MultipleInstances IgnoreNew `
  -ExecutionTimeLimit (New-TimeSpan -Minutes 5)

Register-ScheduledTask `
  -TaskName 'Mount ext4 disk in WSL' `
  -Action $action `
  -Trigger $trigger `
  -Principal $principal `
  -Settings $settings `
  -Description 'Attach the data disk and mount its ext4 partition in WSL.'
```

Essa tarefa executa no logon da conta configurada, não antes de qualquer usuário entrar no Windows. Depois do próximo logon, confirme no Ubuntu com `lsblk -f` e `findmnt`. O ponto de montagem automático continuará no formato `/mnt/wsl/PHYSICALDRIVE<n>p<n>`.

## Desmontar com segurança

Feche arquivos e programas que estejam usando a partição. No Ubuntu, sincronize as gravações pendentes:

```bash
sync
```

Em seguida, no PowerShell **como administrador**, desanexe o disco inteiro do WSL:

```powershell
wsl --unmount \\.\PHYSICALDRIVE1
```

Substitua `1` pelo número do disco. A tarefa agendada poderá anexá-lo novamente no próximo logon.

## Solução de problemas

- **Erro de elevação:** execute `wsl --mount` em um PowerShell como administrador.
- **Partição não aparece como ext4:** confira com `lsblk -f` depois de anexar. Não formate nem inicialize o disco para tentar corrigir a identificação.
- **Pasta vazia:** confirme o ponto de montagem com `findmnt` e use o caminho `/mnt/wsl/PHYSICALDRIVE<n>p<n>`. O nome de dispositivo Linux, como `/dev/sdX`, pode mudar entre inicializações.
- **Disco em uso ou indisponível:** feche aplicativos que o acessam e verifique se o Windows ou outro sistema não montou a partição. Não force operações de limpeza, formatação ou inicialização.
- **Permissão negada em arquivos:** o ext4 preserva proprietários e permissões Linux. Use a conta ou permissões adequadas; evite alterações recursivas de proprietário ou modo sem entender o impacto.

Para conferir a tarefa agendada:

```powershell
Get-ScheduledTask -TaskName 'Mount ext4 disk in WSL'
Get-ScheduledTaskInfo -TaskName 'Mount ext4 disk in WSL'
```
