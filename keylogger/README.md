# Keylogger

## Sobre

Esta etapa apresenta o estudo de Keyloggers utilizando como referência os exemplos disponibilizados no desafio da DIO.

O objetivo é compreender os riscos relacionados ao registro de entradas do teclado, à exposição de informações e à privacidade dos usuários.

## O que é um Keylogger?

Keylogger é um tipo de ferramenta ou malware capaz de registrar entradas realizadas pelo teclado.
Dependendo de sua implementação, pode ser utilizado para monitoramento autorizado ou para capturar informações sem o conhecimento do usuário.
Quando utilizado de maneira maliciosa, pode representar riscos à privacidade e à segurança de contas e sistemas.

## Arquivos do projeto

| Arquivo | Finalidade |
|---|---|
| `keylogger.pyw` | Exemplo de referência relacionado ao registro de entradas do teclado. |
| `keylogger_email.py` | Exemplo de referência que aborda comunicação por e-mail. |
| `log.txt` | Arquivo de registro utilizado no material didático. |

## Bibliotecas estudadas

### pynput

Biblioteca Python que permite interagir com dispositivos de entrada, incluindo teclado e mouse.

No contexto do estudo, é apresentada em relação ao conceito de registro de entradas.

### smtplib

Biblioteca padrão do Python utilizada para comunicação com servidores de e-mail por meio do protocolo SMTP.

É abordada no material como exemplo de comunicação por e-mail.

## Riscos identificados

- Exposição de informações pessoais.
- Comprometimento de credenciais.
- Violação de privacidade.
- Acesso indevido a contas.
- Coleta não autorizada de informações.

## Medidas de proteção

- Utilizar autenticação multifator.
- Manter antivírus atualizado.
- Evitar programas de origem desconhecida.
- Monitorar comportamentos suspeitos.
- Restringir permissões de aplicações.
- Manter sistemas operacionais atualizados.
O estudo permite compreender como informações digitadas podem ser expostas por ferramentas maliciosas e reforça a importância de proteger dispositivos e contas pessoais.

A análise dos exemplos deve permanecer no âmbito educacional e defensivo, sem executar mecanismos de captura furtiva ou transmissão de informações digitadas.
