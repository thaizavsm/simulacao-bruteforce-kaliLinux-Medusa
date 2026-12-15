# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux
 
Projeto acadêmico desenvolvido como parte de um bootcamp de Cibersegurança, com o objetivo de estudar, em ambiente controlado, técnicas de auditoria de autenticação (força bruta e password spraying) e discutir vulnerabilidades, riscos e medidas de mitigação.
 
> ⚠️ **Aviso de finalidade acadêmica**
> Este repositório documenta experimentos realizados **exclusivamente em laboratório virtual próprio**, isolado da internet, utilizando máquinas intencionalmente vulneráveis (Metasploitable 2 e DVWA) rodando em VirtualBox sob controle e autorização da autora. Nenhuma atividade foi direcionada a sistemas, redes, contas ou serviços de terceiros. O conteúdo tem propósito **educacional**: compreender mecanismos de autenticação, identificar fragilidades e estudar prevenção. **Não utilize as técnicas aqui descritas contra sistemas sem autorização explícita** — isso é crime previsto na Lei nº 12.737/2012 (Lei Carolina Dieckmann) e no Marco Civil da Internet (Lei nº 12.965/2014).
 
---
 
## Sumário
 
- [Objetivos](#objetivos)
- [Ferramentas e Tecnologias](#ferramentas-e-tecnologias)
- [Arquitetura do Laboratório](#arquitetura-do-laboratório)
- [Metodologia e Experimentos](#metodologia-e-experimentos)
  - [Cenário 1 — Força Bruta em FTP](#cenário-1--força-bruta-em-ftp-com-medusa)
  - [Cenário 2 — Força Bruta em Formulário Web (DVWA)](#cenário-2--força-bruta-em-formulário-web-dvwa)
  - [Cenário 3 — Enumeração SMB e Password Spraying](#cenário-3--enumeração-smb-e-password-spraying)
- [Vulnerabilidades Demonstradas](#vulnerabilidades-demonstradas)
- [Recomendações de Prevenção e Mitigação](#recomendações-de-prevenção-e-mitigação)
- [Conclusão e Aprendizados](#conclusão-e-aprendizados)
- [Referências Técnicas](#referências-técnicas)
 
---
 
## Objetivos
 
- Compreender, na prática, como funcionam ataques de força bruta e password spraying contra diferentes serviços (FTP, formulário Web, SMB).
- Exercitar o fluxo completo de um teste de autenticação: reconhecimento → enumeração → ataque → verificação.
- Identificar más práticas de configuração que facilitam esse tipo de ataque.
- Propor medidas de mitigação aplicáveis a ambientes reais.
 
## Ferramentas e Tecnologias
 
| Ferramenta | Função no projeto |
|---|---|
| **Kali Linux** | Distribuição utilizada como estação de ataque, com as ferramentas de pentest necessárias |
| **Medusa** | Ferramenta de força bruta para múltiplos protocolos (FTP, HTTP/formulários, SMB/NTLM) |
| **Metasploitable 2** | Máquina-alvo intencionalmente vulnerável, usada nos cenários de FTP e SMB |
| **DVWA** (Damn Vulnerable Web Application) | Aplicação web intencionalmente vulnerável, usada no cenário de login via formulário |
| **Nmap** | Varredura de portas e identificação de serviços ativos |
| **Enum4Linux** | Enumeração de usuários e informações via protocolo SMB |
| **smbclient** | Verificação de acesso autenticado a compartilhamentos SMB |
| **VirtualBox** | Virtualização das máquinas do laboratório |
 
## Arquitetura do Laboratório
 
```
┌─────────────────────┐        rede interna/host-only        ┌──────────────────────┐
│   Kali Linux         │ ───────────────────────────────────▶ │  Metasploitable 2     │
│  (máquina atacante)   │                                      │  (alvo: FTP, SMB)      │
│  - Medusa             │                                      └──────────────────────┘
│  - Nmap               │
│  - Enum4Linux         │        rede interna/host-only        ┌──────────────────────┐
│  - smbclient          │ ───────────────────────────────────▶ │  DVWA                 │
└─────────────────────┘                                        │  (alvo: login web)    │
                                                                 └──────────────────────┘
```
 
Todas as máquinas foram executadas em **rede isolada (host-only/NAT interna)** dentro do VirtualBox, sem acesso à internet ou a redes de terceiros, garantindo que o tráfego de ataque permanecesse restrito ao ambiente de testes.
 
 
---
 
## Metodologia e Experimentos
 
### Cenário 1 — Força Bruta em FTP com Medusa
 
**Objetivo:** verificar o protocolo FTP do Metasploitable 2 em busca de vulnerabilidades de autenticação.
 
**Status:** Concluído com sucesso (par usuário/senha padrão identificado)
 
| Etapa | Comando | Finalidade técnica |
|---|---|---|
| 1. Descoberta do IP do alvo | `ip a` (executado na própria Metasploitable 2) | Identificar o endereço IP da máquina-alvo na rede do laboratório |
| 2. Varredura de portas | `nmap -sV -p 21,22,80,445,139 <ip_da_maquina>` | Verificar quais serviços estão ativos e suas versões; todas as portas testadas estavam abertas |
| 3. Teste de conexão manual | `ftp <ip_da_maquina>` | Confirmar que o serviço FTP aceita conexões antes de automatizar o ataque |
| 4–6. Criação das wordlists | `echo -e "user\nmsfadmin\nadmin\nroot" > users.txt`<br>`echo -e "user\npassword\nqwerty\nmsfadmin" > pass.txt` | Montar listas de usuários e senhas comuns para o teste de força bruta |
| 7. Ataque de força bruta | `medusa -h <ip_da_maquina> -U users.txt -P pass.txt -M ftp -t 6` | Testar todas as combinações usuário/senha contra o serviço FTP, com 6 threads paralelas (`-t 6`) |
 
**Resultado obtido:** o ataque encontrou uma combinação válida de usuário/senha (padrão), confirmando que o serviço estava configurado com credenciais fracas/padrão, típicas de uma instalação de teste não endurecida.
 
---
 
### Cenário 2 — Força Bruta em Formulário Web (DVWA)
 
**Objetivo:** simular um ataque de força bruta contra o formulário de login do DVWA.
 
**Status:** Executado — resultado inconclusivo (falso positivo identificado na ferramenta)
 
| Etapa | Comando / Ação | Finalidade técnica |
|---|---|---|
| 1. Acesso à aplicação | Navegar até `<ip_da_maquina>/dvwa/login.php` | Localizar o endpoint de autenticação alvo |
| 2. Inspeção da requisição | Abrir o modo desenvolvedor do navegador (aba *Network*) | Identificar os parâmetros enviados pelo formulário (`username`, `password`, `Login`) |
| 3. Identificação do padrão de falha | Tentar um login inválido e observar a resposta | O sistema retorna a string `"Failed"` em caso de credenciais incorretas — esse padrão é usado pelo Medusa para reconhecer tentativas malsucedidas |
| 4–5. Criação das wordlists | `echo -e "user\nmsfadmin\nadmin\nroot" > users.txt`<br>`echo -e "user\npassword\nqwerty\nmsfadmin" > pass.txt` | Reutilizar a mesma lógica de wordlists do Cenário 1 |
| 6. Ataque com Medusa via módulo HTTP FORM | `medusa -h <ip_da_maquina> -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -t 6` | Automatizar o preenchimento do formulário web, substituindo `^USER^` e `^PASS^` pelas wordlists, e usando a string de falha identificada na etapa 3 para avançar rapidamente entre tentativas |
 
**Resultado obtido:** o Medusa reportou **todas** as combinações de usuário/senha testadas como válidas — ou seja, um **falso positivo generalizado**. Esse comportamento invalida o resultado bruto da ferramenta: não é possível, a partir dele, afirmar qual (se algum) par usuário/senha é de fato correto.
 
**Análise da falha:**
 
O padrão mais comum para esse tipo de falso positivo em módulos `http`/`FORM` do Medusa é a string definida em `-m 'FAIL=Login failed'` deixar de corresponder exatamente ao que a aplicação retorna na resposta HTTP. Quando isso acontece, o Medusa nunca identifica uma tentativa como "falha" e, por padrão, classifica todas como sucesso. As causas mais prováveis no contexto do DVWA são:
 
- **Ausência de sessão/cookie (`PHPSESSID`) nas requisições do Medusa** — o DVWA associa o estado de login à sessão do navegador; sem repassar o cookie correto a cada tentativa, o servidor pode devolver sempre a mesma resposta (ex.: a própria página de login), que não contém o texto `"Login failed"` configurado, fazendo o Medusa achar que não houve falha em nenhuma tentativa.
- **Token anti-CSRF (`user_token`) exigido pelo DVWA em níveis Medium/High** — sem enviar esse token (que muda a cada carregamento da página), o servidor rejeita a requisição por outro motivo, retornando uma mensagem diferente da esperada pelo `-m FAIL`, o que também quebra a detecção de falha.
- **Diferença textual simples** entre a string configurada e o texto real da aplicação (maiúsculas/minúsculas, espaço extra, mudança de idioma da mensagem).
 
**Alternativa acadêmica / próximos passos propostos:**
1. Reduzir o *Security Level* do DVWA para **Low** (ambiente ainda isolado) para eliminar a variável do token CSRF e isolar o problema.
2. Capturar manualmente, com o navegador ou `curl -v`, a resposta exata de uma tentativa de login incorreta e comparar literalmente com a string usada em `-m FAIL`, ajustando-a se necessário.
3. Caso o problema seja a sessão/token, utilizar o **Burp Suite (Intruder)** no lugar do Medusa, pois ele permite capturar e atualizar o token de sessão/CSRF a cada requisição — algo que o Medusa não faz nativamente.
 
> 🎓 **Aprendizado do experimento:** este cenário demonstrou, na prática, que uma ferramenta de força bruta automatizada pode gerar **falsos positivos** quando mal calibrada contra proteções como sessão e token anti-CSRF — reforçando a importância de validar manualmente o critério de sucesso/falha antes de confiar no resultado de um scanner.
 
---
 
### Cenário 3 — Enumeração SMB e Password Spraying
 
**Objetivo:** realizar um ataque em cadeia — primeiro enumerar usuários via SMB e, em seguida, aplicar password spraying com as credenciais levantadas.
 
**Status:** Concluído com sucesso (usuário e senha válidos identificados)
 
| Etapa | Comando | Finalidade técnica |
|---|---|---|
| 1. Enumeração via Enum4Linux | `enum4linux -a <ip_da_maquina> \| tee enum4_output.txt` | Levantar informações do serviço SMB (usuários, grupos, compartilhamentos, política de senha) e salvar a saída em arquivo |
| 2. Análise da saída | `less enum4_output.txt` | Revisar manualmente os usuários encontrados na enumeração |
| 3. Wordlist de usuários | `echo -e "user\nmsfadmin\nservice" > smb_users.txt` | Montar a lista de usuários a partir do que foi identificado na enumeração |
| 4. Wordlist de senhas | `echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt` | Montar uma lista pequena de senhas comuns (técnica de *password spraying*: poucas senhas contra muitos usuários, para evitar bloqueio de conta) |
| 5. Ataque com Medusa (módulo SMB/NTLM) | `medusa -h <ip_da_maquina> -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50` | Testar as combinações usuário/senha contra o serviço SMB, com `-t 2` (threads por host) e `-T 50` (hosts em paralelo) — parâmetros típicos de password spraying para reduzir o risco de lockout |
| 6. Validação do acesso | `smbclient -L //<ip_da_maquina> -U <usuario_encontrado>` | Confirmar, listando os compartilhamentos disponíveis, se as credenciais obtidas são válidas |
 
**Resultado obtido:** o ataque de password spraying com o Medusa retornou corretamente um par usuário/senha válido dentre as wordlists testadas. A validação com `smbclient -L` confirmou o acesso autenticado, listando os compartilhamentos disponíveis na máquina-alvo com as credenciais encontradas — confirmando a eficácia da cadeia enumeração (Enum4Linux) → spraying (Medusa) → validação (smbclient).
 
 
---
 
## Vulnerabilidades Demonstradas
 
1. **Uso de credenciais padrão/fracas** — o Cenário 1 demonstrou que o serviço FTP aceitava um par usuário/senha previsível, presente em listas públicas de senhas comuns.
2. **Ausência de limitação de tentativas (rate limiting / lockout)** — nenhum dos serviços testados interrompeu ou atrasou tentativas repetidas de login, o que viabiliza ataques de força bruta e password spraying.
3. **Mensagens de erro específicas** — o formulário do DVWA retorna uma mensagem de falha padronizada (`"Login failed"`), facilitando a automação de ataques por permitir que a ferramenta distinga tentativas corretas de incorretas.
4. **Enumeração de usuários exposta via SMB** — o Enum4Linux conseguiu extrair nomes de usuários válidos sem autenticação, reduzindo o espaço de busca de um ataque de senha.
5. **Reutilização de senhas entre serviços** — as wordlists mostram que a mesma senha (`msfadmin`) é válida em mais de um contexto, ilustrando o risco de reutilização de credenciais.
 
## Recomendações de Prevenção e Mitigação
 
| Vulnerabilidade | Recomendação |
|---|---|
| Credenciais padrão/fracas | Forçar troca de senha no primeiro acesso; aplicar política de senha forte (tamanho mínimo, complexidade); bloquear contas de serviço com senha padrão conhecida |
| Falta de rate limiting | Implementar bloqueio temporário de conta após N tentativas falhas; usar CAPTCHA em formulários web após tentativas repetidas; configurar `fail2ban` para serviços como FTP e SSH |
| Mensagens de erro específicas | Padronizar mensagens de erro genéricas (ex.: "usuário ou senha inválidos", sem indicar qual campo errou) |
| Enumeração SMB anônima | Desabilitar sessões nulas/anônimas no SMB (`restrict anonymous` no Samba/Windows); restringir enumeração de usuários e compartilhamentos |
| Reutilização de senhas | Adotar gerenciador de senhas e políticas de unicidade; implementar autenticação multifator (MFA) como camada adicional |
| Visibilidade de ataques | Monitorar logs de autenticação e configurar alertas para múltiplas tentativas falhas em curto intervalo (SIEM/IDS) |
 
## Conclusão e Aprendizados
 
Este projeto permitiu exercitar, de ponta a ponta, o fluxo de uma auditoria de autenticação: reconhecimento de serviços, construção de wordlists, execução de ataques de força bruta/spraying com o Medusa e validação dos resultados. Os experimentos reforçaram, na prática, por que credenciais padrão, ausência de rate limiting e mensagens de erro detalhadas são falhas tão exploradas em testes de intrusão reais — e por que medidas simples (bloqueio de tentativas, MFA, mensagens genéricas) reduzem drasticamente a superfície de ataque. O trabalho também evidenciou a importância de documentar cuidadosamente cada etapa e evidência, prática essencial em relatórios profissionais de pentest.
 
## Referências Técnicas
 
- Documentação oficial do Medusa: http://foofus.net/goons/jmk/medusa/medusa.html
- Repositório do DVWA (Damn Vulnerable Web Application): https://github.com/digininja/DVWA
- Metasploitable 2 (Rapid7): https://docs.rapid7.com/metasploit/metasploitable-2/
- Nmap Reference Guide: https://nmap.org/book/man.html
- Enum4Linux: https://github.com/CiscoCXSecurity/enum4linux
- OWASP — Credential Stuffing e Brute Force Attack: https://owasp.org/www-community/attacks/Brute_force_attack
- Lei nº 12.737/2012 (Lei Carolina Dieckmann): http://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12737.htm
