# 001 - Falha na montagem automática de volume NTFS

## Visão Geral

Durante uma manutenção em um servidor Linux, um volume NTFS deixou de ser montado automaticamente após a inicialização do sistema.

Embora o sistema operacional inicializasse normalmente, aplicações e usuários que dependiam desse volume não conseguiam acessar os arquivos esperados.

O objetivo desta investigação foi identificar a causa da falha, validar as hipóteses levantadas e restaurar a montagem automática do volume com segurança.

## Ambiente

- Sistema Operacional: Ubuntu Linux
- Sistema de Arquivos: NTFS
- Mecanismo de montagem: `/etc/fstab`

## Sintomas

- O servidor inicializava normalmente.
- O volume NTFS não era montado automaticamente.
- O diretório de montagem permanecia vazio.
- Aplicações e usuários não conseguiam acessar os arquivos armazenados no volume.
- Não havia mensagens críticas aparentes durante a inicialização do sistema.

## Investigação

A investigação começou pela validação das hipóteses mais prováveis.

A possibilidade de falha física no disco foi considerada inicialmente, mas descartada após confirmar que o dispositivo era reconhecido normalmente pelo sistema.

Em seguida, a investigação concentrou-se na verificação do sistema de arquivos e da configuração de montagem automática.

Durante a análise do `/etc/fstab`, do UUID do volume e dos pontos de montagem, foi realizado um teste utilizando:

```bash
mount -a
```

O comando montou o volume com sucesso, indicando que o disco e o sistema de arquivos estavam íntegros.

Com essa evidência, a análise passou a concentrar-se na configuração persistente de montagem.

## Causa

A entrada correspondente ao volume no arquivo `/etc/fstab` continha um UUID incorreto, impedindo a montagem automática durante a inicialização do sistema.

## Solução

A configuração do `/etc/fstab` foi corrigida com o UUID correto do volume.

Após a alteração, a montagem foi validada com:

```bash
mount -a
```

Por fim, o servidor foi reiniciado para confirmar que o volume era montado automaticamente durante o boot.

## Lições Aprendidas

- Não assumir que o problema está no disco sem antes reunir evidências.
- Validar a configuração do `/etc/fstab` antes de investigar falhas mais complexas.
- Utilizar `mount -a` para validar a configuração antes de reiniciar o servidor.
- Confirmar o UUID dos volumes sempre que houver alterações relacionadas a discos ou partições.