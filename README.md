# -Simula-o-de-Ransomware-e-Keylogger-em-Python-Ambiente-Controlado-
Este projeto apresenta a implementação e documentação de malwares simulados em Python, realizados exclusivamente em ambiente controlado e com propósito educacional. Os exercícios demonstram como ransomwares e keyloggers funcionam na prática, e como podemos detectar, mitigar e nos proteger dessas ameaças no mundo real.
🎯 Objetivos do Projeto

Entender o funcionamento prático de:

✔️ Ransomware Simulado

✔️ Keylogger Simulado

Criar scripts simples em Python que:

criptografam e descriptografam arquivos

registram pressionamento de teclas

enviam dados capturados automaticamente por e-mail

Analisar como esses ataques exploram vulnerabilidades humanas e técnicas

Praticar defesa: antivírus, firewall, sandboxing e boas práticas

Documentar testes e publicar no GitHub como portfólio técnico

🧪 1. Ambiente de Testes

Todos os códigos foram executados em:

Sistema operacional: Windows/Linux (ambiente local e isolado)

Linguagem: Python 3.x

Bibliotecas utilizadas:

cryptography (Fernet)

pynput (captura de teclado)

smtplib (envio de e-mail)

os, base64, pathlib

Este ambiente foi configurado de forma segura e isolada, garantindo que nenhum arquivo real fosse comprometido.

🔐 2. Ransomware Simulado

Este módulo demonstra o processo básico de um ransomware:

Gera uma chave de criptografia

Criptografa arquivos de teste

Cria mensagem de “resgate”

Permite descriptografar os arquivos com a chave correta

▶️ 2.1 Arquivos de Teste

Foram criados arquivos como:

/test_files/
  arquivo1.txt
  arquivo2.txt
  documentos/
      nota.txt

💻 2.2 Script de Criptografia

Funções implementadas:

gerar chave (Fernet.generate_key())

criptografar arquivos recursivamente

registrar arquivos afetados

gerar mensagem de resgate em .txt

Exemplo simplificado de execução:

python encrypt.py

🔓 2.3 Script de Descriptografia

Após inserir a chave correta, o programa reverte todos os arquivos criptografados.

Execução:

python decrypt.py chave.key

🎹 3. Keylogger Simulado

O keylogger demonstra como um malware coleta informações digitadas pelo usuário.

Componentes implementados:

✔ Captura contínua de teclas

Utilizando pynput.keyboard.Listener

✔ Registro em arquivo .txt

Arquivo geral:

logs/keylog.txt

✔ Modo furtivo

Funções incluídas:

execução “silenciosa” em background

ocultação do arquivo de log

✔ Envio automático por e-mail

Implementado com smtplib, usando:

servidor SMTP

autenticação

envio do conteúdo do log a cada intervalo de tempo

Execução:

python keylogger.py

🧠 4. Entendendo o Funcionamento do Malware
4.1 Como o ransomware explora vulnerabilidades?

Falta de backup

Execução de anexos maliciosos

Engenharia social

Privilégios administrativos excessivos

4.2 Como o keylogger opera no mundo real?

Se esconde na inicialização do sistema

Usa APIs nativas de captura de teclas

Envia dados discretamente para servidores remotos

🛡️ 5. Estratégias de Defesa e Prevenção
✔ Antivírus e Antimalware

Detecção heurística

Quarentena de scripts suspeitos

Monitoramento comportamental

✔ Firewall

Bloqueio de conexões suspeitas

Prevenção de comunicação com C2 (Command & Control)

✔ Sandboxing

Execução de arquivos em ambiente isolado

Análise de comportamento antes da liberação

✔ Conscientização do Usuário

Cuidado com anexos e links

Desconfiança de mensagens urgentes

Atualização constante de sistemas

✔ Práticas recomendadas

Backup regular

Privilégios mínimos

Autenticação multifator

Atualização de patches

📁 6. Estrutura do Repositório
/
├── README.md
├── ransomware/
│   ├── encrypt.py
│   ├── decrypt.py
│   ├── key.key
│   └── /test_files/
├── keylogger/
│   ├── keylogger.py
│   ├── log_sender.py
│   └── logs/
└── images/
    ├── encrypt-example.png
    ├── decrypt-example.png
    └── keylogger-example.png

📷 7. Evidências (Screenshots)

Caso você inclua imagens no repositório, adicione-as em:

/images


E referência no README, por exemplo:

![Criptografia](images/encrypt-example.png)

✔️ Conclusão

Este projeto demonstrou passo a passo como ransomwares e keyloggers simulados podem ser implementados em Python e como essas técnicas se relacionam com ataques reais.
Além de desenvolver scripts práticos, o estudo reforça a importância de medidas de defesa, boas práticas de segurança e educação do usuário.

Esse repositório funciona como portfólio técnico, evidenciando entendimento tanto ofensivo quanto defensivo em cibersegurança.
