# Simulado-Dio-2
Destinado a estudos do modulo Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger, do curso Santander Cibersegurança 2025

# Exemplos de de Malware
1- Virus: é um tipo de malware (software malicioso) que se autoreplica e se anexa a um programa, arquivo ou documento legítimo, chamado de "hospedeiro".
2- Worm: é um programa de software malicioso independente e autorreplicante que usa redes de computadores (como a Internet ou redes locais) para se espalhar.
3- Spyware: é um tipo de malware desenvolvido para entrar sorrateiramente em um computador ou dispositivo móvel, coletar dados sobre o usuário e suas atividades e, em seguida, enviar essas informações a terceiros (geralmente cibercriminosos ou anunciantes mal-intencionados) sem o consentimento ou conhecimento da vítima.
4- Trojan: é um programa malicioso que se disfarça de software legítimo, útil ou inofensivo para que o usuário o instale ou execute voluntariamente, existem vários tipos de trojan com várias finalidade
  4.1 Backdoor (Porta dos Fundos)
  4.2 Trojan Downloader
  4.3 Trojan Bancário (Banking Trojan)
  4.4 Trojan Espião
  4.5 Trojan DDoS
  4.6 Trojan Ransomware
5- Kelogger: Keylogger (Keystroke Logger) significa literalmente "registrador de teclas". Sua principal função é capturar sequências de digitação para roubar informações altamente confidenciais.
6- Ransomware: é, atualmente, uma das formas de malware mais destrutivas e financeiramente motivadas no mundo do crime cibernético. A palavra é uma junção de "Ransom" (resgate) e "Software". Ele funciona essencialmente como um sequestro digital de dados e se tornou a principal dor de cabeça para indivíduos, empresas e até mesmo governos.
Comumente esses malwares aentram nos computadores das vitimas por meio de engenharia social, links maliciosos, instalação de aplicações falsas, anexos em e-mails.

# Criando e Executando o Script e Criptografando os Arquivos
Efetuada a instalação do VSCode e criado o script em Python para realizar a criptografia dos dados no ambinete simulado.(https://github.com/drnvalente/Simulado-Dio-2/issues/1#issue-3678861602)
Executado o script com sucesso.(https://github.com/drnvalente/Simulado-Dio-2/issues/2#issue-3678864752)

# Criando e Executando o Keyllogger em ambiente controlado
Codigo keylogger foi criado no VScode(https://github.com/drnvalente/Simulado-Dio-2/issues/3#issue-3678927727)
Executando o teste de captura (https://github.com/drnvalente/Simulado-Dio-2/issues/4#issue-3678944910)

# Conclusão
Hoje é importante difundir a cibersegurança em todos os ambientes da empresa pois compartilhando as medias de proteção e prevenção, esse conhecimento não ser ve apenas para o ambiente empresarial mas para as pessoas usarem no dia a dia mesmo em casa em seus dispositivos pessoais.
Medidas Tecnológicas de Prevenção e Defesa
Estes são os pilares de segurança que atuam na linha de frente para bloquear ameaças:
Antivírus e Anti-Malware
O software Antivírus e Anti-Malware moderno é o mecanismo de defesa obrigatório. Ele atua de duas maneiras principais:
Detecção por Assinatura: Compara arquivos com um banco de dados de assinaturas (códigos únicos) de malware conhecido.
Detecção Heurística/Comportamental: Monitora o comportamento dos programas em tempo real. Se um software tentar executar ações suspeitas (como criptografar arquivos em massa ou acessar credenciais), o antivírus o bloqueia, mesmo que seja uma ameaça nova (Zero-Day).
Ação: Remove, coloca em quarentena ou neutraliza o código malicioso.
Firewall
O Firewall atua como um porteiro da rede, controlando o tráfego de entrada e saída.
Função: Ele decide quais pacotes de dados podem ser transmitidos para dentro ou para fora de um sistema ou rede com base em um conjunto predefinido de regras de segurança.
Importância contra Worms e Trojans: Ajuda a prevenir que Worms se espalhem explorando portas abertas e impede que Trojans estabeleçam conexões de backdoor (porta dos fundos) com o servidor de Comando e Controle (C2) do atacante.
sandbox (Isolamento de Processos)
O Sandboxing é uma técnica de isolamento que permite que um programa ou código potencialmente inseguro seja executado em um ambiente estritamente controlado e separado do sistema operacional principal.
Aplicação: Usado por navegadores, leitores de PDF e softwares antivírus. Por exemplo, se você abrir um anexo de e-mail suspeito, o Sandboxing permite que ele seja executado, mas proíbe que ele acesse arquivos reais no seu disco rígido, evite a criptografia ou qualquer outra ação maliciosa.
Vantagem: É uma excelente defesa contra malware de dia zero, pois o ataque não consegue sair do ambiente isolado.

