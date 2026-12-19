#  Laboratório de Ethical Hacking com Kali Linux e Medusa

##  Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da Digital Innovation One (DIO).

O objetivo foi compreender vulnerabilidades relacionadas a credenciais fracas e realizar auditorias de autenticação em um ambiente controlado.

Os testes foram executados em máquinas virtuais, utilizando Kali Linux e Metasploitable 2.

## Objetivos

- Configurar um laboratório de segurança isolado.
- Identificar serviços disponíveis com Nmap.
- Criar wordlists de usuários e senhas.
- Realizar testes controlados de autenticação com Medusa.
- Validar os resultados utilizando clientes FTP e SMB.
- Identificar riscos e recomendar medidas de proteção.

##  Ferramentas utilizadas

- Oracle VirtualBox
- Kali Linux
- Metasploitable 2
- Nmap
- Medusa
- smbclient
- Terminal Linux

##  Ambiente de laboratório

Foram utilizadas duas máquinas virtuais:

**Kali Linux:** responsável pelos testes de segurança.

**Metasploitable 2:** servidor intencionalmente vulnerável utilizado para treinamento.

As máquinas foram configuradas em uma rede Host-Only, permitindo comunicação dentro do laboratório.

Endereço IP do Metasploitable:

192.168.56.101

##  Reconhecimento com Nmap

Foi realizado um levantamento dos serviços disponíveis no Metasploitable 2.

Comando utilizado:

```bash
nmap -sV -p 21,139,445 192.168.56.101
```

Serviços identificados:

- FTP: porta 21.
- SMB/NetBIOS: porta 139.
- SMB: porta 445.

O reconhecimento permitiu identificar os serviços utilizados nas etapas seguintes.

##  Criação das wordlists

Foram criados dois arquivos:

- usuarios.txt
- senhas.txt

Os arquivos contêm combinações demonstrativas de usuários e senhas utilizadas no ambiente de treinamento.

##  Auditoria FTP com Medusa

Foi realizada uma auditoria de autenticação no serviço FTP.

Comando:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 2 -f
```

### Resultado

O Medusa identificou a seguinte combinação válida no laboratório:

Usuário: msfadmin

Senha: msfadmin

Status: SUCCESS

Posteriormente, o acesso foi validado utilizando um cliente FTP.

A autenticação foi aceita, permitindo consultar o diretório disponibilizado ao usuário.

##  Auditoria SMB

Também foi realizado um teste de autenticação no protocolo SMB.

Comando:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M smbnt -t 2 -f
```

### Resultado

O Medusa identificou uma combinação válida:

Usuário: msfadmin

Senha: msfadmin

Status: SUCCESS

O resultado demonstrou o risco associado à utilização de credenciais conhecidas ou facilmente descobertas.

## ✅ Validação SMB com smbclient

O acesso foi verificado utilizando:

```bash
smbclient //192.168.56.101/msfadmin -U msfadmin
```

Após a autenticação, foi possível listar os arquivos do compartilhamento com:

```bash
ls
```

Isso permitiu confirmar o acesso ao recurso no ambiente de laboratório.

##  Recomendações de segurança

Para reduzir riscos relacionados a ataques de força bruta, recomenda-se:

1. Utilizar senhas longas e exclusivas.
2. Evitar credenciais padrão.
3. Implementar autenticação multifator quando disponível.
4. Monitorar tentativas de autenticação.
5. Restringir o acesso aos serviços de rede.
6. Atualizar sistemas e aplicações.
7. Aplicar políticas de bloqueio ou limitação de tentativas.
8. Realizar auditorias periódicas de segurança.

##  Aprendizados

Durante o desenvolvimento deste projeto, aprendi a:

- Configurar máquinas virtuais no VirtualBox.
- Trabalhar com comandos básicos do Linux.
- Configurar uma rede virtual isolada.
- Identificar serviços com Nmap.
- Criar arquivos de usuários e senhas.
- Utilizar o Medusa para auditoria de autenticação.
- Validar resultados com FTP e smbclient.
- Identificar riscos relacionados a senhas fracas.

##  Considerações éticas

Todos os testes foram realizados em um ambiente virtual controlado, utilizando sistemas destinados ao treinamento.

Este projeto possui finalidade exclusivamente educacional.

##  Conclusão

A realização deste desafio proporcionou uma experiência prática com ferramentas utilizadas em auditorias de segurança.

Os testes demonstraram como credenciais fracas podem permitir acessos não autorizados quando utilizadas em ambientes reais.

A experiência também reforçou a importância da validação dos resultados e da implementação de medidas preventivas.

O conhecimento adquirido servirá como base para futuros estudos em segurança da informação e Ethical Hacking.
