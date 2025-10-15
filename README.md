# 🚗 FuelStation Reserve - Sistema de Reserva de Postos de Combustível com Blockchain

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.28-green.svg)](https://soliditylang.org/)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org/)

Sistema distribuído de reserva de postos de combustível utilizando tecnologia blockchain. O sistema é composto por três centrais de processamento que trabalham de forma coordenada para gerenciar reservas de postos de combustível de forma segura, transparente e eficiente.

## 🏗️ Arquitetura do Sistema

O sistema é composto pelos seguintes componentes:

1. **⛓️ Ganache**: Blockchain local para desenvolvimento e testes
2. **🏢 Centrais de Processamento**: 3 instâncias que gerenciam os postos de combustível
3. **👤 Cliente**: Interface para interação com o sistema
4. **🔍 Blockview**: Explorador de blocos para visualização da blockchain

## 📋 Pré-requisitos

- 🐳 Docker
- 🐳 Docker Compose
- 📦 Git

## 🚀 Instalação e Execução

1. Clone o repositório:
```bash
git clone https://github.com/riiquez/BlockChain-API-.git
cd BlockChain-API-
```

2. Construa as imagens Docker:
```bash
docker-compose build
```

3. Execute o script de setup:
```bash
./setup.sh
```

## ⚙️ Processo de Inicialização do setup:

O script `setup.sh` executa a seguinte sequência:

1. **🚀 Inicialização do Ganache**:
   - Inicia o container do Ganache (blockchain local)
   - Aguarda 10 segundos para garantir que o Ganache esteja pronto

2. **🔑 Configuração das Chaves**:
   - Executa o script `blockchain_setup.py`
   - Obtém as contas do Ganache
   - Atualiza as chaves privadas nas centrais
   - Configura o Hardhat

3. **📝 Deploy do Contrato**:
   - Compila o contrato inteligente
   - Faz o deploy na rede Ganache

4. **⚡ Inicialização dos Serviços**:
   - Inicia as 3 centrais de processamento
   - Inicia o Blockchain Explorer (explorador de blocos)
   - Inicia o cliente em modo interativo

## 🧩 Componentes do Sistema

### 🏢 Centrais de Processamento

Cada central é responsável por:
- 📍 Gerenciar um conjunto de postos de combustível
- 🔄 Processar solicitações de reserva
- 📡 Comunicar-se com outras centrais
- 👑 Participar do mecanismo de eleição de blocos

O mecanismo de eleição garante que cada bloco seja processado por apenas uma central:
```python
instancia_id = int(server_account.address, 16) % 1000
bloco_hash = int(bloco_info['hash'].hex(), 16)
eleito = (bloco_hash % 3) + 1
```

### 📄 Contrato Inteligente

O contrato inteligente gerencia:
- 📝 Registro de novos blocos de reserva
- ⚡ Processamento de reservas
- 📤 Registro de respostas das centrais

### 🔍 Blockchain Explorer

Interface web para visualização:
- 📦 Blocos da blockchain
- 💸 Transações
- 📊 Eventos do contrato
- 📈 Estatísticas em tempo real

Acessível em: `http://localhost:3456`

> ⚠️ **Importante**: Se o Blockchain Explorer não estiver acessível, verifique o arquivo `blockchain_explorer/src/lib/web3.ts` e substitua `localhost` pelo IP da máquina onde o sistema está rodando na configuração do Web3.

## 📁 Estrutura de Diretórios

```
.
├── 📂 processing_nodes/         # Código das centrais de processamento
├── 📂 blockchain_explorer/      # Explorador de blocos
├── 📂 smart_contracts/         # Contratos inteligentes
├── 📄 docker-compose.yml      # Configuração dos containers
├── 📄 setup.sh               # Script de inicialização
└── 📄 blockchain_setup.py    # Script de configuração do blockchain
```

## 🔌 Portas Utilizadas

- ⛓️ Ganache: 7545
- 🏢 Central 1: 5000
- 🏢 Central 2: 5001
- 🏢 Central 3: 5002
- 🔍 Blockchain Explorer: 3456

## 👑 Mecanismo de Eleição

O sistema utiliza um mecanismo determinístico para eleger qual central processará cada bloco:

1. 🆔 Cada central tem um ID único baseado no endereço da sua conta
2. 🔄 O hash do bloco é usado para determinar a central eleita
3. 🎲 A distribuição é aleatória mas determinística (mesmo bloco sempre vai para mesma central)
4. ⚖️ A carga é distribuída igualmente entre as 3 centrais

### ⚠️ Considerações sobre Descentralização

O sistema foi projetado para ser descentralizado, onde cada bloco é processado por apenas uma central. Isso traz algumas considerações importantes:

1. 🔒 **Segurança**: A descentralização garante que não haja processamento duplicado de blocos
2. ⚡ **Performance**: A carga é distribuída igualmente entre as centrais
3. 🚫 **Limitação**: Se uma central ficar offline, os blocos que ela seria responsável por processar não serão atendidos
4. 🔄 **Solução**: Para garantir que todos os blocos sejam processados, existe uma versão alternativa do sistema:
   - 📄 `processing_node_total.py`: Processa todos os blocos, independente do hash
   - 💡 Útil para garantir que nenhuma solicitação seja perdida
   - ⚠️ Não deve ser usado em conjunto com as centrais normais para evitar processamento duplo

### 🔄 Processamento Total

Se você precisar garantir que todos os blocos sejam processados, mesmo que uma central fique offline:

1. Pare todas as centrais normais:
```bash
docker-compose down
```

2. Modifique o `docker-compose.yml` para usar o `processing_node_total.py`:
```yaml
central1:
  build: .
  command: python /shared/processing_nodes/processing_node_total.py
  # ... resto da configuração ...
```

3. Inicie o sistema:
```bash
docker-compose up
```

## 📊 Logs e Monitoramento

Cada componente gera logs detalhados que podem ser visualizados através do Docker:

```bash
# 📝 Logs do Ganache
docker logs pbl-redes-ganache

# 📝 Logs das centrais
docker logs pbl-redes-central1
docker logs pbl-redes-central2
docker logs pbl-redes-central3

# 📝 Logs do Blockchain Explorer
docker logs pbl-redes-blockview
```

## 🔧 Troubleshooting

1. ⚠️ Se o Ganache não iniciar:
   - 🔍 Verifique se a porta 7545 está disponível
   - ⏳ Aguarde mais tempo antes de executar o setup

2. ⚠️ Se as centrais não se conectarem:
   - 🔍 Verifique se o Ganache está rodando
   - 🔑 Verifique se as chaves privadas foram atualizadas corretamente

3. ⚠️ Se o Blockchain Explorer não estiver acessível:
   - 🔍 Verifique se a porta 3456 está disponível
   - ⏳ Aguarde alguns segundos após a inicialização

## 🌟 Recursos Avançados

### 🔒 Segurança
- **Criptografia End-to-End**: Todas as transações são criptografadas
- **Controle de Acesso**: Sistema de permissões baseado em roles
- **Auditoria Completa**: Logs detalhados de todas as operações

### ⚡ Performance
- **Processamento Paralelo**: Múltiplas centrais processando simultaneamente
- **Cache Inteligente**: Sistema de cache para otimizar consultas
- **Load Balancing**: Distribuição automática de carga

### 📊 Monitoramento
- **Métricas em Tempo Real**: Dashboard com estatísticas ao vivo
- **Alertas Automáticos**: Notificações de problemas do sistema
- **Relatórios Detalhados**: Análise de performance e uso

## 🚀 Próximas Funcionalidades

- [ ] **API REST Completa**: Endpoints para integração externa
- [ ] **Mobile App**: Aplicativo móvel para reservas
- [ ] **Pagamentos**: Integração com sistemas de pagamento
- [ ] **Notificações**: Sistema de notificações push
- [ ] **Analytics**: Dashboard avançado de analytics

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🤝 Contribuição

Contribuições são bem-vindas! Por favor, leia nossas [Diretrizes de Contribuição](CONTRIBUTING.md) para detalhes.

## 📞 Suporte

- **Issues**: [GitHub Issues](https://github.com/riiquez/BlockChain-API-/issues)
- **Documentação**: [Wiki do Projeto](https://github.com/riiquez/BlockChain-API-/wiki)
- **Email**: suporte@fuelstation-reserve.com

---

**Desenvolvido com ❤️ pela equipe FuelStation Reserve**
