# Mitigações contra ataques de autenticação

Este guia resume medidas defensivas para reduzir o risco de brute force, Password Spraying e exposição de serviços.


## 1. Política de credenciais

- Exigir senhas longas, únicas e difíceis de adivinhar.
- Evitar senhas baseadas em nome da empresa, datas, padrões e palavras comuns.
- Incentivar gerenciadores de senhas.
- Não reutilizar credenciais entre serviços.
- Armazenar senhas usando algoritmos de hash apropriados para senhas, com salt individual (por exemplo, Argon2id, bcrypt ou scrypt), e nunca em texto puro.

## 2. MFA

Ative autenticação multifator sempre que suportada, especialmente para contas administrativas, acesso remoto, VPN, e-mail e sistemas críticos. Prefira métodos resistentes a phishing quando disponíveis.

## 3. Limitação e detecção de tentativas

- Limite tentativas e aplique atrasos progressivos.
- Combine controles por conta, origem e contexto para não depender de um único limite.
- Evite bloqueio rígido facilmente abusável para causar indisponibilidade.
- Gere alertas para falhas em volume, tentativa contra várias contas e sucesso após falhas.
- Correlacione logs e monitore padrões distribuídos.

## 4. FTP

- Desative FTP se não houver necessidade operacional.
- FTP tradicional transmite credenciais e conteúdo sem proteção criptográfica.
- Prefira SFTP (sobre SSH) ou FTPS configurado corretamente.
- Desative acesso anônimo, salvo necessidade cuidadosamente controlada.
- Restringir por firewall, origem e permissões mínimas.
- Mantenha software atualizado e monitore logs.

## 5. SMB

- Desative SMBv1 e mantenha versões modernas configuradas.
- Restrinja TCP 445 e, quando aplicável, TCP 139 a redes/dispositivos autorizados.
- Audite compartilhamentos e permissões; aplique privilégio mínimo.
- Remova contas desnecessárias e revise acessos regularmente.
- Exija autenticação adequada e monitore eventos de login e acesso a compartilhamentos.
- Não exponha SMB diretamente à internet.

## 6. Aplicações web / DVWA

- Use DVWA apenas em ambiente isolado.
- Adote proteção contra CSRF, gerenciamento seguro de sessão e cookies (HttpOnly, Secure quando HTTPS, SameSite apropriado).
- Evite mensagens de erro que revelem se o usuário existe.
- Implemente limitação de requisições e detecção de automação.
- Use HTTPS e valide corretamente entradas e fluxos de autenticação.
- Atualize dependências e componentes.

## 7. Monitoramento e resposta

Registre autenticações bem-sucedidas e falhas, origem, horário, serviço e contexto, respeitando privacidade e retenção. Investigue:
- Picos de falha de login.
- Tentativas contra várias contas.
- Origem ou horários anômalos.
- Login bem-sucedido após muitas falhas.

Procedimento inicial de resposta: validar o alerta, identificar contas/serviços envolvidos, revogar sessões quando necessário, trocar credenciais comprometidas, restringir origem, preservar logs e registrar ações.


## 8. Checklist defensivo

- [ ] MFA habilitado para contas críticas.
- [ ] Senhas únicas e fortes; armazenamento com hash adequado.
- [ ] Rate limiting / atraso progressivo configurado.
- [ ] Alertas de falhas repetidas e spraying.
- [ ] FTP desativado ou substituído por alternativa criptografada.
- [ ] SMBv1 desativado.
- [ ] SMB limitado a redes autorizadas.
- [ ] Compartilhamentos revisados e privilégio mínimo.
- [ ] DVWA isolado e removido após o estudo, se não for mais necessário.
- [ ] Logs revisados e informações sensíveis removidas antes de publicar.
