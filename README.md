# 🔐 Medusa Authentication Security Lab

Projeto educacional para estudar segurança de autenticação em um laboratório virtual isolado com **Kali Linux**, **Medusa**, **Metasploitable 2**, **DVWA** e **Nmap**. O foco é compreender os riscos de força bruta e Password Spraying, registrar a superfície de exposição dos serviços e propor medidas defensivas.

> **Uso autorizado:** execute atividades somente em máquinas próprias, em uma rede de laboratório isolada e com autorização explícita. As imagens de terminal nesta pasta são **exemplos ilustrativos**, não capturas de uma execução real.


## Objetivos

- Entender, em nível conceitual, brute force e Password Spraying.
- Reconhecer serviços FTP e SMB expostos em um host de laboratório.
- Conhecer o Medusa e seu papel em auditorias de autenticação.
- Observar a segurança de formulários de login no DVWA.
- Identificar riscos e documentar recomendações de mitigação.
- Organizar evidências e resultados em um repositório de portfólio.

## Arquitetura

| VM / componente | Papel |
|---|---|
| Kali Linux | Estação de auditoria e análise |
| Metasploitable 2 | Alvo intencionalmente vulnerável para laboratório |
| DVWA | Aplicação web didática para estudar controles de autenticação |
| Medusa | Ferramenta modular de auditoria de autenticação |
| Nmap | Identificação de hosts, portas e serviços |
| VirtualBox | Virtualização das máquinas |

As VMs devem usar uma rede **Host-only** ou **Internal Network** isolada. Não exponha o Metasploitable à internet nem use a rede do laboratório para testar terceiros.

### Diagrama de rede

![Diagrama do laboratório isolado](evidencias/topologia.png)


## Preparação do ambiente

1. Instale o VirtualBox e importe as VMs Kali e Metasploitable 2.
2. Configure as duas VMs para a mesma rede isolada (Host-only/Internal Network). Evite adaptadores em bridge para o alvo vulnerável.
3. Inicialize as VMs e identifique os endereços de rede.
4. No Kali, use `ip addr` e `ip route` para consultar interfaces e rotas.
5. Teste a conectividade com `ping -c 4 IP_DO_ALVO`, substituindo pelo endereço do alvo do seu laboratório.
6. Instale/valide ferramentas apenas se necessário. Para Medusa: `medusa -h`. Se não estiver instalado, em sistemas Kali/apt: `sudo apt update` e `sudo apt install medusa`.

## Reconhecimento de serviços (descoberta, sem tentativa de login)

Substitua `IP_DO_ALVO` pelo endereço da VM Metasploitable **no seu laboratório isolado**.


### FTP

```bash
nmap -sV -p 21 IP_DO_ALVO
```

![Exemplo ilustrativo de identificação FTP com Nmap](evidencias/nmap-ftp.png)

### SMB

```bash
nmap -sV -p 139,445 IP_DO_ALVO
nmap -p 445 --script smb-protocols IP_DO_ALVO
```

![Exemplo ilustrativo de identificação SMB com Nmap](evidencias/nmap-smb.png)

Esses comandos ajudam a verificar se as portas estão acessíveis e a identificar informações de serviço/protocolo. Analise a saída real do seu ambiente e não copie os exemplos ilustrativos como evidência de execução.

## Conceitos de autenticação

### Brute force

Técnica que tenta muitas combinações de senha contra uma conta ou serviço. A defesa inclui senhas únicas e longas, limitação de tentativas, monitoramento e MFA quando suportado.

### Password Spraying

Técnica que testa uma ou poucas senhas comuns contra várias contas. Pode tentar evitar limites configurados por usuário. A defesa deve considerar limites por origem, detecção de padrões distribuídos, MFA e alertas de autenticação.

### FTP

FTP tradicional não protege credenciais e dados com criptografia. Avalie a necessidade do serviço, restrinja o acesso por rede, desative login anônimo se não for necessário e prefira alternativas seguras como SFTP ou FTPS.

### SMB

Restrinja compartilhamentos e permissões, desative SMBv1, mantenha o serviço atualizado e permita conexões apenas de redes e dispositivos necessários.

### DVWA / autenticação web

Use o DVWA apenas em laboratório. Observe respostas de login, gerenciamento de sessão, cookies, mensagens de erro, mecanismos de limitação e registros. Não automatize tentativas contra sites reais.

## Medusa: finalidade e uso responsável

Medusa é uma ferramenta modular de auditoria de autenticação que pode testar diversos protocolos. Neste projeto, sua finalidade é estudar a ferramenta, seus módulos e os riscos de autenticação fraca. Não inclua credenciais reais, não execute testes contra serviços fora do laboratório e mantenha qualquer exercício de autenticação automatizada em um ambiente deliberadamente criado para isso e com escopo documentado.

Consulte a ajuda local (`medusa -h`) e a documentação oficial antes de usar módulos. Registre versão da ferramenta, escopo, autorização, janela de teste e resultados sem expor segredos.


## Wordlists: cuidados

Wordlists são listas de candidatos a credenciais. Para demonstrar o conceito, use apenas strings fictícias e não as envie a serviços de autenticação. Evite armazenar senhas reais, dados pessoais ou credenciais vazadas no repositório.


## Indicadores para monitoramento

- Muitas autenticações falhas em sequência.
- Tentativas para vários usuários a partir de uma mesma origem.
- Padrões repetitivos ou cadência automatizada.
- Sucesso de login após uma série de falhas.
- Acessos em horários ou locais incomuns.

Consulte logs locais pertinentes e registre o que foi observado. A disponibilidade e o caminho dos logs variam conforme o serviço e a distribuição.


## Mitigações

Consulte [`docs/mitigacoes.md`](docs/mitigacoes.md) para controles sugeridos.


## Metodologia e registro

Consulte [`docs/metodologia.md`](docs/metodologia.md) para o roteiro de preparação, observação, registro e encerramento.


## Resultados (preencha após executar o laboratório)

| Item | Resultado real do seu laboratório |
|---|---|
| Data / horário | _Preencher_ |
| IP do Kali (interface do lab) | _Preencher_ |
| IP do alvo | _Preencher_ |
| FTP encontrado? | _Preencher_ |
| SMB encontrado? | _Preencher_ |
| DVWA acessível? | _Preencher_ |
| Observações | _Preencher_ |
| Controles recomendados | _Preencher_ |


## Aprendizados

Preencha com suas próprias conclusões: o que você identificou, quais riscos compreendeu, quais medidas mitigariam os problemas e quais dificuldades teve durante a configuração.


## Estrutura do repositório

```text
medusa-auth-security-lab/
├── README.md
├── .gitignore
├── docs/
│   ├── metodologia.md
│   └── mitigacoes.md
└── evidencias/
    ├── topologia.png
    ├── nmap-ftp.png
    └── nmap-smb.png
```

## Aviso

Este repositório é exclusivamente educacional. Testes de segurança devem ser realizados somente em ativos próprios, em ambiente isolado e com autorização explícita. Não use técnicas, scripts ou ferramentas para acessar sistemas, contas ou redes de terceiros.
