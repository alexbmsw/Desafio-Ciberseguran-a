# Desafio-Cibersegurança
Objetivo de compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB). Este documento apresenta os resultados de uma avaliação de segurança (Pentest) realizada em um servidor Linux executando o serviço **Samba (SMB)** em ambiente controlado de laboratório (VirtualBox).

# Relatório de Avaliação de Segurança: Serviço Samba (SMB)

## 1. Resumo Executivo
Objetivo de compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB). Este documento apresenta os resultados de uma avaliação de segurança (Pentest) realizada em um servidor Linux executando o serviço **Samba (SMB)** em ambiente controlado de laboratório (VirtualBox). O objetivo foi identificar vulnerabilidades, falhas de configuração, exposição de diretórios compartilhados e fraquezas na política de autenticação.

* **Alvo:** Servidor Linux (`192.168.56.102`)
* **Atacante:** Kali Linux (`192.168.56.101`)
* **Escopo:** Portas TCP 21, 22, 80(http) e 139, 445 (Protocolo SMB)
* **Risco Geral:** Alto (Acesso anônimo habilitado e senhas fracas permitiram leitura de arquivos sensíveis).

---

## 2. Wordlists Utilizadas
Para simular ataques direcionados sem gerar ruído excessivo na rede, foram criadas duas wordlists customizadas e enxutas:

* **`wordlists/usuarios_smb.txt`** (11 entradas):
  `root`, `admin`, `administrator`, `guest`, `samba`, `suporte`, `financeiro`, `ti`, `backup`, `usuario`, `msfadmin`
* **`wordlists/senhas_smb.txt`** (11 entradas):
  `123456`, `admin`, `password`, `msfadmin`, `samba123`, `Mudar@123`, `suporte2026`, `empresa123`, `guest`, `root`, `12345678`

---

## 3. Metodologia e Comandos Utilizados

### Fase 1: Para enumerar usuários no Alvo
$ enum4linux -a 192.168.56.102 | tee enum4_output.txt
enum4linux -a 
192.168.56.102 {IP do ALvo}
| tee enum4_output.txt {Gravar no arquivo .txt}

Para abrir o comando e ver as saídas
$ less enum4_output.txt
					
```

### Fase 2: Com os nomes reais, identificadores relativo ao sistema, faltava apenas os password
user ...
$ echo -e "123456\...\nmsfadmin" > pass.txt

### Fase 3: Teste de Força Bruta (Dicionário)
Caso o acesso anônimo seja restrito em pastas privadas, realiza-se o teste de credenciais utilizando as wordlists criadas.

$ medusa -h 192.168.56.102 -U smb_user.txt -P senha spray.txt -M smbnt -t 2 -T 50
medusa => ferramenta
-h 192.168.56.102a =>ip alvo
-U smb_user.txt a => lista descoberta na enumeração
-P senhaspray.txt => lista das senhas fracas
-M smbnt => modulo específico para ataques SMB 
-t 2 => duas tredes, simula dois usuários atacando(testando senhas) simultaneas
-T 50 => até 50 hosts em paralelos.

---

## 4. Validação de Acessos (Evidências)

### Vulnerabilidade 01: Acesso com permissão de administrador
* **Severidade:** Média/Alta
* **Descrição:** Acesso via Medusa com 6 tentativas simultâneas, conseguindo acesso como Administrador obtendo todos os recursos.

### Vulnerabilidade 02: Credenciais Fracas no Serviço SMB
* **Severidade:** Alta
* **Descrição:** O usuário `msfadmin` utilizava a senha `msfadmin`, identificada durante o ataque de dicionário.

---

## 5. Recomendações de Mitigação

Para corrigir as vulnerabilidades identificadas:

1. **Melhoria no sistemas de senhas:**
   * Usar senhas fortes expiradas regularmente.
2. **Restringir tentativas frustradas:**
   * Utilizar bloqueio de IP em casos de insistência de acesso mal sucedido, múltipla tentativa de login.
3. **Forçar Criptografia e Versão Segura do Protocolo:**
   * Segmentação da rede.
4. **Segundo fator de identificação:**
   * Múltiplo fator de identificação.
5. **Politica de auditorias:**
   * Auditorias regulares com ferramenta tipo Medusa.
