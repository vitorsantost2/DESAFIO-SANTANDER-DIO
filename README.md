# 🔓 Desafio DIO — Testando um ataque de força bruta com Medusa (Kali Linux e Debian)

## 1. Objetivo do desafio

O objetivo deste desafio foi aprender, na prática, como funciona um ataque de força bruta, utilizando o Kali Linux e a ferramenta Medusa para realizar testes de acesso SSH em uma máquina Debian.

Durante a atividade, procurei entender como ferramentas de segurança podem ser utilizadas para testar senhas, identificar possíveis falhas de segurança e observar como acontecem as tentativas de acesso a um sistema.

Todos os testes foram realizados em máquinas virtuais próprias, utilizando uma rede interna configurada no VirtualBox, sem acesso a sistemas de terceiros.

## 2. Ambiente utilizado

Para realizar o desafio, utilizei duas máquinas virtuais:

| Máquina | Sistema operacional | Endereço IP | Função |
|---|---|---|---|
| Atacante | Kali Linux | 10.10.10.20 | Realização dos testes |
| Alvo | Debian | 10.10.10.10 | Máquina que recebeu as tentativas de acesso |

**Programas utilizados:**
- VirtualBox: para criar e executar as máquinas virtuais.
- Kali Linux: sistema utilizado nos testes.
- Debian: sistema utilizado como máquina de destino.
- Nmap: ferramenta utilizada para verificar portas e serviços.
- Medusa: ferramenta utilizada para testar combinações de usuários e senhas.
- SecLists: conjunto de listas de usuários e senhas utilizadas nos testes.
- Google Drive para armazenar as imagens: https://drive.google.com/drive/folders/1X48scIINZI0lLALwLawTKKSTR4ENM3PS?usp=drive_link

Antes de começar, verifiquei se as duas máquinas conseguiam se comunicar utilizando o comando `ping`.

## 3. Verificando a conexão e as portas

Com as máquinas configuradas, utilizei o comando `ping` para verificar se havia comunicação entre elas.

Também utilizei o Nmap para verificar se a porta 22, responsável pelo serviço SSH, estava aberta na máquina Debian.

Comando utilizado:

```bash
nmap -sV -p 22 10.10.10.10
```

O resultado mostrou que a porta 22 estava aberta e utilizando o serviço OpenSSH.

Essa etapa foi importante para entender como identificar quais serviços estão disponíveis em uma máquina antes de realizar outros testes.

## 4. Preparando as listas de usuários e senhas

Depois de verificar a conexão, preparei duas listas para utilizar com a ferramenta Medusa: uma contendo possíveis nomes de usuários e outra com algumas senhas comuns.

As listas foram criadas apenas para facilitar os testes dentro do laboratório.

**Exemplo de usuários:**

```text
admin
root
meudbaula
teste
debian
```

**Exemplo de senhas:**

```text
123456
senha123
admin
debian123
meudbaula
```

Com essas listas, consegui entender como a ferramenta trabalha testando diferentes combinações até encontrar uma credencial válida.

## 5. Realizando o teste com Medusa

Com tudo preparado, utilizei a ferramenta Medusa para realizar as tentativas de acesso ao serviço SSH da máquina Debian.

Comando utilizado:

```bash
medusa -h 10.10.10.10 -U wordlists/users.txt -P wordlists/passwords.txt -M ssh
```

Durante o processo, a ferramenta começou a testar as combinações presentes nas listas.

Ao final, foi identificada uma combinação válida para o usuário `meudbaula`, utilizando a senha `debian123`.

Esse resultado demonstrou, na prática, como uma senha simples pode facilitar o acesso indevido a um sistema.

## 6. Testando o acesso SSH

Após encontrar a combinação válida, realizei uma tentativa de conexão manual utilizando o próprio terminal do Kali Linux.

Comando utilizado:

```bash
ssh meudbaula@10.10.10.10
```

O acesso foi realizado com sucesso e consegui entrar na máquina Debian utilizando as credenciais encontradas durante o teste.

Essa etapa foi importante para confirmar o resultado apresentado pela ferramenta Medusa.

## 7. Verificando os registros de acesso

Depois de realizar o teste, também consultei os registros de acesso da máquina Debian utilizando o comando:

```bash
journalctl -u ssh.service
```

Nos registros, consegui observar as tentativas de login que não foram aceitas e também o momento em que o acesso foi realizado com sucesso.

Foi interessante perceber que o próprio sistema mantém informações sobre as tentativas de autenticação, permitindo acompanhar o que aconteceu durante o teste.

## 8. O que pode ser feito para evitar esse tipo de ataque?

Com a realização da atividade, também foi possível conhecer algumas medidas que ajudam a proteger um sistema contra tentativas de acesso indevido.

Entre elas estão:

- Utilizar senhas fortes e evitar combinações muito simples.
- Não utilizar informações pessoais ou nomes de usuários nas senhas.
- Utilizar autenticação por chave SSH.
- Configurar ferramentas como Fail2ban para bloquear tentativas repetidas de acesso.
- Desabilitar o acesso direto do usuário root pelo SSH.
- Acompanhar os registros de acesso do sistema.
- Utilizar autenticação em duas etapas, quando disponível.

Essas medidas ajudam a tornar o acesso aos sistemas mais seguro.

## 9. O que aprendi com essa atividade?

A realização desse desafio me ajudou a compreender melhor como funcionam os ataques de força bruta e como ferramentas de segurança podem ser utilizadas em ambientes de testes.

Consegui praticar a utilização do Kali Linux, conhecer melhor o funcionamento do Nmap e da Medusa, trabalhar com listas de usuários e senhas e realizar uma conexão SSH entre duas máquinas virtuais.

Outro ponto interessante foi aprender a consultar os registros do Debian e identificar as tentativas de acesso realizadas durante o teste.

Além da parte prática, a atividade me fez perceber a importância de utilizar senhas seguras e manter os serviços de um sistema devidamente configurados.

## 10. Dificuldades encontradas

Durante o desenvolvimento do desafio, encontrei algumas dificuldades técnicas na instalação e configuração do Metasploitable 2 em minha máquina física, o que acabou limitando a realização de algumas etapas inicialmente planejadas.

Mesmo com essa dificuldade, procurei alternativas para continuar estudando e realizando os testes em um ambiente virtual próprio.

Também consegui compreender melhor como funcionam as ferramentas utilizadas e como listas de usuários e senhas podem auxiliar na realização de testes automatizados.

## 11. Considerações finais

Esse desafio foi uma oportunidade de colocar em prática alguns conhecimentos sobre Linux, redes e segurança da informação.

Por meio dos testes, consegui entender melhor como funciona uma tentativa de acesso por força bruta, como identificar serviços disponíveis em uma máquina e como acompanhar os registros de autenticação.

Ainda tenho muito a aprender sobre segurança da informação, mas atividades como essa são importantes para desenvolver meus conhecimentos, ganhar experiência prática e continuar evoluindo na área de tecnologia.

**Observação:** Este documento foi organizado com auxílio de inteligência artificial, utilizando como base as informações e as atividades desenvolvidas durante o desafio.
