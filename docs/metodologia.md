# Metodologia do laboratório

Este documento registra um processo seguro e repetível para estudar autenticação, reconhecimento de serviços e controles defensivos.


## 1. Escopo e regras

- **Alvos permitidos:** somente as VMs Kali e Metasploitable 2 que você configurou.
- **Rede:** Host-only/Internal Network, isolada da rede externa.
- **Objetivo:** reconhecimento de serviços, análise de riscos e recomendações.
- **Fora do escopo:** sistemas públicos, redes de terceiros, credenciais reais ou testes sem autorização.
- **Evidências:** anote data, comandos de descoberta, saída real, observações e medidas de mitigação. Não publique segredos ou informações que possam identificar máquinas pessoais.


## 2. Preparação das VMs

1. Instale o VirtualBox.
2. Importe/instale Kali Linux e Metasploitable 2.
3. Configure uma rede isolada compartilhada entre ambas (Host-only ou Internal Network).
4. Não conecte o alvo vulnerável diretamente à internet.
5. Inicie as VMs e registre os IPs da rede de laboratório.

No Kali, consultar interfaces e rotas:

```bash
ip addr
ip route
```

Teste de conectividade ao alvo:

```bash
ping -c 4 IP_DO_ALVO
```

Use o IP da VM de destino no lugar do marcador.


## 3. Verificação de ferramenta

No Kali, confira se o Nmap está disponível:

```bash
nmap --version
```

Confira a instalação/ajuda do Medusa:

```bash
medusa -h
```

Se necessário, instale os pacotes a partir dos repositórios oficiais configurados no Kali:

```bash
sudo apt update
sudo apt install nmap medusa
```

A ajuda local e a documentação da versão instalada são a referência para opções e módulos. Este projeto não fornece comandos para automatizar tentativas de senha.


## 4. Reconhecimento de FTP

Verifique apenas a porta de FTP no alvo de laboratório:

```bash
nmap -sV -p 21 IP_DO_ALVO
```

Registre:
- Se a porta está aberta, fechada ou filtrada.
- Serviço/versão reportados, se houver.
- Observações sobre necessidade de FTP e exposição.
- Recomendação: desativar se desnecessário; se necessário, preferir transferência criptografada e restringir origem.

A imagem `evidencias/nmap-ftp.png` é um exemplo gráfico fictício. Substitua-a por uma captura real sua se desejar comprovar execução.


## 5. Reconhecimento de SMB

Verifique as portas SMB:

```bash
nmap -sV -p 139,445 IP_DO_ALVO
```

Consultar protocolos SMB reportados pelo serviço:
```bash
nmap -p 445 --script smb-protocols IP_DO_ALVO
```

Registre portas/estado, informações de protocolo retornadas, limitações do resultado e recomendações. A imagem `evidencias/nmap-smb.png` é ilustrativa, não uma evidência de execução.


## 6. Estudo do DVWA

- Hospede DVWA somente em laboratório.
- Acesse a interface no navegador pela URL local do seu ambiente.
- Observe o fluxo do formulário, mensagens de erro, cookies e comportamento da sessão.
- Documente quais controles estão presentes ou ausentes, de acordo com o cenário didático.
- Não realize automação de login em sites externos.


## 7. Estudo conceitual do Medusa e das wordlists

Medusa é uma ferramenta de auditoria de autenticação baseada em módulos. Leia a ajuda da versão instalada e a documentação para entender os módulos e os parâmetros. Descreva no relatório quais protocolos são suportados e quais riscos uma ferramenta de teste de credenciais representa.

Para a demonstração de wordlists, use somente exemplos fictícios armazenados localmente e não os envie para serviços. Nunca inclua senhas reais, dados vazados ou credenciais de terceiros no GitHub.


## 8. Observação de logs e detecção

Procure registros pertinentes ao serviço que estiver estudando. Em Linux, `journalctl` pode ajudar quando os serviços registram eventos no journal. Exemplo de consulta geral:

```bash
sudo journalctl -n 50
```

Registre sinais como falhas repetidas, tentativas contra diversos usuários, horários incomuns e sucesso após múltiplas falhas. Os nomes de serviços e fontes de log variam.


## 9. Registro dos resultados

Preencha no README:
- Data e hora do exercício.
- IPs do laboratório (evite publicar endereços da rede pessoal).
- Serviços identificados e estados das portas.
- Observações sobre FTP, SMB e DVWA.
- Controles recomendados.
- Limitações e dúvidas que surgiram.


## 10. Encerramento

Desligue as VMs e confirme que a máquina vulnerável não permaneceu exposta. Remova arquivos temporários contendo dados de teste. Revise as capturas antes de publicar para garantir que não exibam credenciais, tokens, IPs públicos ou informações pessoais.
