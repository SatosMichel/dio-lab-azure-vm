# Laboratório DIO: Criando uma Máquina Virtual Linux na Azure

Este repositório documenta o processo de criação e configuração de uma máquina virtual **Linux (Ubuntu)** na Microsoft Azure, como parte do desafio de projeto da plataforma DIO. O objetivo foi aplicar conceitos de IaaS (Infraestrutura como Serviço) e registrar cada etapa de forma clara.

## 🎯 Objetivo do Projeto

Consolidar o conhecimento em serviços de computação em nuvem, especificamente no provisionamento de máquinas virtuais no Azure. A documentação do processo visa praticar a criação de um material técnico estruturado, utilizando Git e GitHub como ferramentas de versionamento e compartilhamento.

## 🛠️ Ferramentas Utilizadas

* **Microsoft Azure:** Plataforma de nuvem para a criação dos recursos.
* **GitHub:** Para versionamento e documentação do projeto.
* **SSH (Secure Shell):** Protocolo utilizado para conectar de forma segura à máquina virtual Linux.
* **PowerShell:** Terminal utilizado no Windows para realizar a conexão SSH.
* **Markdown:** Linguagem de marcação para a criação deste documento.

## 🚀 Passo a Passo: Provisionando a VM

A seguir estão as etapas detalhadas para a criação da máquina virtual no portal do Azure, documentadas com as capturas de tela salvas no diretório `/images`.

#### 1. Busca pelo Serviço
O processo iniciou com o acesso ao portal do Azure e a busca pelo serviço "Máquinas Virtuais" na barra de pesquisa principal.

![Busca pelo serviço de Máquinas Virtuais](images/01-busca-maquinas-virtuais.png)

#### 2. Iniciando a Criação
Na tela do serviço, o fluxo de criação foi iniciado clicando em "+ Criar" e selecionando "Máquina virtual do Azure".

![Página para iniciar a criação da VM](images/02-pagina-criar-vm.png)

#### 3. Configurações Essenciais
Nesta etapa, foram definidas as configurações básicas da VM, incluindo:
* **Grupo de Recursos:** `dio-lab-rg` (novo)
* **Nome da VM:** `vm-windows-desafio`
* **Região:** `(South America) Brazil South`
* **Imagem:** `Ubuntu Server 22.04 LTS` - Optei por uma imagem Linux para evitar custos de licenciamento.
* **Tipo de autenticação:** Chave pública SSH

![Configurações básicas da máquina virtual](images/03-configuracoes-basicas.png)

#### 4. Revisão e Validação
Após preencher todas as informações necessárias, o portal realizou uma validação final para garantir que as configurações estavam corretas antes do provisionamento.

![Validação das configurações aprovada](images/04-validacao-aprovada.png)

#### 5. Provisionamento em Andamento
Com a validação aprovada, o processo de criação (provisionamento) da máquina virtual e seus recursos associados foi iniciado.

![Tela de implantação em andamento](images/05-implantacao-em-andamento.png)

#### 6. Implantação Concluída
Após alguns minutos, o Azure finalizou a criação de todos os recursos, exibindo a tela de sucesso da implantação.

![Implantação da VM concluída com sucesso](images/06-implantacao-concluida.png)

#### 7. Painel da Máquina Virtual
Com a VM criada, acessei o painel de "Visão geral" do recurso, onde é possível encontrar informações importantes como o endereço de IP público.

![Tela de visão geral da VM criada](images/07-visao-geral-vm.png)

## 🔧 Desafios e Soluções na Conexão SSH

A etapa de conexão apresentou desafios que são comuns em ambientes de nuvem, exigindo diagnóstico e solução de problemas.

1.  **Firewall (NSG):** A primeira tentativa de conexão resultou em `Connection timed out`. O motivo era que a porta **22**, padrão do SSH, não estava liberada. A solução foi acessar a aba **"Rede"** e criar uma nova regra de porta de entrada no **NSG (Network Security Group)**, permitindo o tráfego de entrada na porta 22.

2.  **Autenticação com Chave:** Com a porta liberada, o erro mudou para `Permission denied (publickey)`. Isso indicou que o problema agora era na autenticação. A causa era que o comando SSH estava sendo executado sem especificar o arquivo de identidade (`.pem`). A solução foi usar o comando correto, com o parâmetro `-i` para apresentar a chave privada baixada durante a criação da VM.

## ✅ Sucesso: Conexão Estabelecida!

Após aplicar as correções no firewall e no comando de autenticação, a conexão SSH foi estabelecida com sucesso, garantindo acesso seguro ao terminal da máquina virtual na nuvem.

![Conexão SSH bem-sucedida ao terminal da VM Ubuntu](images/08-conexao-ssh-sucesso.png)

## 📝 Conclusão

Este laboratório foi além da simples criação de uma VM, proporcionando uma experiência prática na resolução de problemas comuns de conectividade e segurança em ambientes de nuvem. A escolha por uma VM Linux e a conexão via SSH reforçaram habilidades essenciais para o mercado de desenvolvimento e infraestrutura, demonstrando a importância de entender os conceitos de rede (NSG) и autenticação (Chaves SSH).