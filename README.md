# Projeto \- Simulação de Ataque de Força Bruta com Medusa \- Maria Clara Santos de Oliveira

## Objetivo

Esse projeto faz parte do desafio da trilha de cibersegurança, onde a ideia era montar um ambiente de laboratório e simular um ataque de força bruta usando o Medusa. Decidi focar no cenário de FTP contra o Metasploitable2, porque o próprio desafio deixa claro que dá pra adaptar e simplificar, desde que a gente mostre que entendeu o conceito na prática.

A proposta aqui não foi cobrir todos os cenários possíveis (FTP, DVWA, SMB), mas sim pegar um deles e fazer direito, documentando bem o processo e o raciocínio por trás.

## Ambiente utilizado

Montei duas máquinas virtuais no VirtualBox:

- **Kali Linux** \- máquina atacante  
- **Metasploitable2** \- máquina vulnerável (alvo), feita de propósito para esse tipo de teste

As duas foram configuradas numa rede **Host-Only**, pra garantir que elas só conversam entre si e não têm acesso nem exposição pra internet ou pra minha rede real. Isso é importante porque qualquer teste de ataque, mesmo que seja só pra aprender, tem que ficar isolado.

Depois de ligar as duas VMs, descobri o IP de cada uma com:

```
ipconfig
```

E confirmei que elas se enxergavam na rede com um ping simples de uma pra outra.

## Reconhecimento

Antes de atacar qualquer coisa, dei uma olhada em quais portas e serviços estavam abertos no alvo:

```
nmap -p 21 192.168.56.101
```

Isso confirmou que a porta 21 (FTP) estava aberta e rodando no Metasploitable2, que é o serviço que eu ia usar no ataque.

## Criando as wordlists

Pra simular o ataque, criei duas listas simples de texto: uma com possíveis usuários e outra com possíveis senhas. Deixei só alguns exemplos conhecidos (inclusive as credenciais padrão que o próprio Metasploitable2 usa).

**usuarios.txt**

```
msfadmin
admin
user
root
```

**senhas.txt**

```
msfadmin
password
123456
admin
toor
```

Essas listas ficam na pasta `/wordlists` desse repositório.

## Executando o ataque com Medusa

Com o ambiente pronto e as listas criadas, rodei o Medusa apontando pro serviço FTP do alvo:

```
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```

Explicando rapidamente o que cada parte do comando faz:

- `-h` → o host/IP do alvo  
- `-U` → o caminho da lista de usuários  
- `-P` → o caminho da lista de senhas  
- `-M` → o módulo/serviço que vai ser testado (nesse caso, ftp)

O Medusa foi testando as combinações de usuário e senha uma por uma, até achar um login válido. O print do resultado tá na pasta `/images`.

## O que esse ataque mostra na prática

Esse teste simula o que acontece no mundo real quando um serviço (nesse caso o FTP) está exposto com credenciais fracas ou padrão. O ataque de força bruta funciona justamente explorando isso: ele não "quebra" nenhuma criptografia nem explora uma falha de código, ele só vai tentando combinações até acertar.

Vale lembrar também a diferença entre os tipos de ataque que estudei na trilha:

- **Brute force**: testa várias senhas pra um mesmo usuário (ou várias combinações usuário/senha), sem muito critério  
- **Password spraying**: o inverso, testa uma senha só (ou poucas) contra vários usuários diferentes, pra evitar bloqueio por excesso de tentativas  
- **Credential stuffing**: usa pares de usuário/senha que já vazaram em outros serviços, apostando que a pessoa reusou a senha

Mesmo tendo focado só no cenário de FTP, dá pra perceber que a lógica se repete nos outros serviços (SMB, formulários web, etc.), mudando basicamente a ferramenta e o protocolo, mas não o raciocínio por trás do ataque.

## Recomendações de mitigação

Depois de ver como esse tipo de ataque funciona, ficam claras algumas medidas que ajudam a evitar isso em um ambiente real:

- Nunca usar senhas padrão de fábrica ou senhas óbvias  
- Limitar o número de tentativas de login (bloqueio temporário após X tentativas erradas)  
- Usar autenticação multifator sempre que possível  
- Desativar serviços que não precisam estar expostos (tipo FTP anônimo)  
- Monitorar e logar tentativas de login malsucedidas, pra identificar esse tipo de ataque acontecendo

## Considerações finais

Esse projeto me ajudou a entender na prática como um ataque de força bruta funciona, desde a preparação do ambiente até a execução e análise do resultado. Dava pra ter ido além e testado os outros cenários (DVWA e SMB), mas preferi focar em fazer um cenário completo e bem explicado.

---

**Estrutura do repositório:**

```
projeto-bruteforce-medusa/
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
└── images/
    └── (prints do processo)
```

&nbsp;