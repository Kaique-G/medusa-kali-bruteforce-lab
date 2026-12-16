Laboratório de Auditoria de Senhas com Kali Linux e Medusa


**Sobre o projeto**

Este projeto apresenta a implementação de um laboratório de estudos em cibersegurança utilizando Kali Linux, Medusa e máquinas virtuais vulneráveis.

O objetivo foi compreender como falhas na configuração de autenticação podem comprometer serviços de rede, além de estudar técnicas de auditoria de senhas e medidas de proteção.

Todos os testes foram realizados em ambiente virtual controlado, utilizando máquinas destinadas à prática de segurança da informação.

-Objetivos

Compreender o funcionamento de ataques de força bruta e dicionário.

Conhecer a ferramenta Medusa.

Identificar serviços expostos utilizando Nmap.

Estudar mecanismos de autenticação FTP, HTTP e SMB.

Compreender o conceito de Password Spraying.

Identificar riscos relacionados a senhas fracas.

Conhecer medidas de prevenção e proteção.

**-Ambiente utilizado**:

Componente

Tecnologia

Sistema de auditoria

Kali Linux

Máquina vulnerável

Metasploitable 2

Aplicação web

DVWA

Ferramenta de auditoria

Medusa

Enumeração de serviços

Nmap

Cliente SMB

SMBClient

Virtualização

Oracle VirtualBox


**Estrutura dos testes**

**1. Reconhecimento e enumeração**

Foi realizada a identificação dos serviços disponíveis na máquina Metasploitable 2 utilizando o Nmap.

Foram observados serviços como FTP, SSH, HTTP e SMB.

O reconhecimento permitiu identificar quais serviços poderiam ser analisados durante o laboratório.

**2. Auditoria do serviço FTP**

Foi analisado o serviço FTP disponibilizado pela máquina vulnerável.

As atividades envolveram:

Identificação do serviço e sua versão.

Testes iniciais de conectividade.

Utilização da Medusa em um cenário controlado de auditoria.

Validação manual da autenticação.

Resultado: foi possível validar uma conexão FTP utilizando uma credencial de laboratório.

**3. Estudo de autenticação Web com DVWA**

Foi utilizado o DVWA para estudar o funcionamento de formulários de autenticação.

Foram analisados os parâmetros utilizados pelo formulário, além do comportamento das requisições de login.

A atividade também permitiu observar limitações de compatibilidade e configuração durante os testes automatizados.

Observação: os registros apresentados no relatório mostram avisos de parâmetros inválidos da Medusa. Portanto, o funcionamento completo desse cenário não foi confirmado.

**4. Enumeração e auditoria SMB**

Foi analisado o protocolo SMB, utilizado para compartilhamento de arquivos e autenticação em redes.

As atividades incluíram:

Identificação do serviço SMB.

Estudo da enumeração de usuários.

Demonstração conceitual de Password Spraying em laboratório.

Verificação dos compartilhamentos disponíveis utilizando SMBClient.

Resultado: após uma primeira tentativa malsucedida de autenticação, foi possível realizar a listagem dos compartilhamentos SMB em uma tentativa posterior.


**Principais conceitos aprendidos**

Brute Force: tentativa automatizada de descobrir credenciais.

Ataque de dicionário: utilização de listas de possíveis senhas.

Password Spraying: teste de uma senha comum contra diferentes contas.

Enumeração: identificação de serviços, usuários e recursos disponíveis.

Autenticação: processo de verificação da identidade de um usuário.

Wordlist: arquivo contendo palavras ou credenciais utilizadas em testes controlados.

**Recomendações de segurança**

Para reduzir os riscos relacionados a ataques contra mecanismos de autenticação, recomenda-se:

Utilizar senhas fortes e exclusivas.

Implementar autenticação multifator (MFA).

Desabilitar contas e serviços desnecessários.

Aplicar políticas de bloqueio e limitação de tentativas.

Monitorar logs de autenticação.

Restringir o acesso aos serviços SMB e FTP.

Evitar FTP sem criptografia, priorizando SFTP ou FTPS.

Manter sistemas e aplicações atualizados.

Aplicar políticas de privilégio mínimo.

Monitorar tentativas de autenticação suspeitas.

**Evidências**

As capturas de tela dos testes estão organizadas na pasta images/.

O relatório técnico completo está disponível na pasta docs/.

**Conclusão** 

A realização deste laboratório proporcionou uma experiência prática sobre mecanismos de autenticação e vulnerabilidades relacionadas ao uso de senhas fracas.

Foi possível compreender a utilização de ferramentas como Nmap, Medusa e SMBClient em atividades de auditoria, além de observar como serviços mal configurados podem representar riscos para uma infraestrutura de rede.

O projeto contribuiu para o desenvolvimento de conhecimentos em Linux, redes de computadores e segurança da informação.

Projeto desenvolvido para fins educacionais e de estudo em ambiente controlado.
