# 🚀 Resumo do Lab: Serviços de Armazenamento e Migração de Dados no Azure

## 📋 Visão Geral do Projeto
Este projeto explora os fundamentos dos serviços de armazenamento do Azure, abordando desde os tipos de armazenamento até estratégias de redundância, migração de dados e ferramentas de gerenciamento, alinhados aos conceitos da certificação AZ-900.

## 🎯 O que Aprendi

### **1. Fundamentos de Armazenamento Azure**
- **Contas de Armazenamento**: Entendimento da estrutura fundamental com nomes globalmente únicos
- **Acesso Global**: Capacidade de acesso worldwide via endpoints públicos
- **Modelo de Escolha**: Como selecionar serviços e opções de redundância adequados

### **2. Serviços de Armazenamento do Azure**
```azurecli
# Criando uma conta de armazenamento
az storage account create \
  --name minhaContaStorage \
  --resource-group meuResourceGroup \
  --location eastus \
  --sku Standard_RAGRS \
  --kind StorageV2
  ```

 **Blob do Azure**
- **Propósito**: Otimizado para armazenamento massivo de dados não estruturados

- **Casos de Uso**: Texto, dados binários, backup de grandes volumes

**Disco do Azure**
- **Propósito**: Fornece discos para VMs, aplicativos e outros serviços

- **Performance**: Discos HDD Standard, SSD Standard e SSD Premium

**Fila do Azure**
- **Propósito**: Serviço de armazenamento de mensagens para aplicações distribuídas

- **Capacidade**: Mensagens de até 64 KB cada

**Arquivos do Azure**
- **Propósito**: Compartilhamentos de arquivos de rede altamente disponíveis

- **Protocolo**: Compatível com SMB (Server Message Block)

**Tabelas do Azure**
- **Propósito**: Armazenamento NoSQL para dados estruturados não relacionais

- **Vantagem**: Design sem esquema para flexibilidade

3. **Estratégias de Redundância e Camadas**

|	Tipo Redundância	|Descrição	|Caso de Uso|
|----------------------|-----------|------------|
|	LRS		|Armazenamento com redundância local	|Desenvolvimento/Teste	|
|	ZRS		|Armazenamento com redundância de zona	|Aplicações de alta disponibilidade	|
|	GRS		|Armazenamento com redundância geográfica	|Backup e recuperação de desastres	|
|	RA-GRS	|Acesso de leitura redundância geográfica	|Leitura de dados secundários	|

## 4. **Camadas de Armazenamento**
- **Quente**: Para dados acessados frequentemente (custo maior de acesso, menor de armazenamento)

- **Frio**: Para dados acessados infrequentemente (custo menor de acesso, maior de armazenamento)

- **Arquivo**: Para dados raramente acessados (baixíssimo custo de armazenamento, alto custo de recuperação)


## 5. **Migração de Dados para Azure**

**Azure Migrate**
```bash
# Plataforma unificada para avaliação e migração
# Ferramentas integradas para descoberta, avaliação e migração
```

**Azure Data Box**
- **Capacidade**: Até 80 TB de dados por dispositivo

- **Segurança**: Criptografia de ponta a ponta e caixa robusta

- **Cenários**: Locais remotos com conectividade limitada, conformidade regulatória

## 6. **Ferramentas de Gerenciamento de Arquivos**
**AzCopy**
```bash
# Exemplo de cópia de arquivos com AzCopy
azcopy copy 'local/path' 'https://minhaContaStorage.blob.core.windows.net/meuContainer' --recursive
```

**Gerenciador de Armazenamento do Azure**
- **Interface**: GUI similar ao Windows Explorer

- **Multiplataforma**: Windows, macOS e Linux

- **Funcionalidades**: Gerenciamento completo de recursos de storage

**Sincronização de Arquivos do Azure**
- **Sincronização**: Bidirecional entre Azure e ambientes locais

- **Camada de Nuvem**: Mantém arquivos frequentes locais, liberando espaço

- **Vantagem**: Acesso transparente a todos os arquivos

# 🛠️ Tecnologias e Serviços Utilizados
- **Azure Storage Account**

- **Azure Blob Storage**

- **Azure Disk Storage**

- **Azure Files**

- **Azure Data Box**

- **Azure Migrate**

- **AzCopy**

- **Azure Storage Explorer**



# 📊 Comparativo de Serviços de Armazenamento
|	Serviço			|Tipo de Dados		|Caso de Uso Ideal					|Protocolo	|
|-------------------|-------------------|-----------------------------------|-----------|
|	Blob Storage	|Não estruturados	|Backup, arquivos grandes			|REST API	|
|	Disk Storage	|Estruturados		|Discos de VM, aplicações			|SMB, iSCSI	|
|	File Storage	|Arquivos			|Compartilhamentos corporativos		|SMB	|
|	Queue Storage	|Mensagens			|Comunicação entre aplicações		|REST API	|
|	Table Storage	|NoSQL				|Dados semi-estruturados			|REST API	|


# 🔧 Configurações Práticas Implementadas
**Criando Container no Blob Storage**
```bash
az storage container create \
  --name meus-arquivos \
  --account-name minhaContaStorage \
  --auth-mode login
  ```


**Configurando Redundância Geográfica**
```bash
az storage account update \
  --name minhaContaStorage \
  --resource-group meuResourceGroup \
  --sku Standard_GRS
  ```

# 🚦 Principais Desafios e Soluções
|	Desafio								|	Solução Implementada	|
|---------------------------------------|---------------------------|
|	Escolha de Redundância				|	Análise de custo-benefício entre LRS, ZRS e GRS	|
|	Migração de Grandes Volumes			|	Utilização do Azure Data Box para offline transfer	|
|	Sincronização Híbrida				|	Implementação da Sincronização de Arquivos Azure	|
|	Otimização de Custos				|	Uso de camadas de armazenamento (Quente/Frio/Arquivo)	|


# 📈 Melhores Práticas Aplicadas
1. **Design de Contas**: Nomes globalmente únicos e organização por projeto/ambiente

2. **Redundância** Adequada: Escolha baseada em RPO e RTO dos negócios

3. **Lifecycle Management**: Políticas automáticas de transição entre camadas

4. **Segurança**: Criptografia em repouso e em trânsito sempre habilitadas

5. **Monitoramento**: Azure Monitor para métricas de performance e capacidade

# 💡 Casos de Uso Implementados
- **Backup Corporativo**: Blob Storage com camada fria e redundância geográfica

- **Migração de Datacenter**: Azure Migrate + Data Box para transferência offline

- **Compartilhamento de Arquivos**: Azure Files com sincronização híbrida

- **Aplicações Distribuídas**: Queue Storage para comunicação entre microserviços

# 🔗 Links Úteis e Materiais de Apoio
[Documentação Oficial Azure Storage](https://learn.microsoft.com/azure/storage/)

[Azure Storage Redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)

[Azure Data Box Documentation](https://learn.microsoft.com/azure/databox/)

[AzCopy Documentation](https://learn.microsoft.com/azure/storage/common/storage-use-azcopy-v10)

[Slides do Curso - Armazenamento Azure](https://web.dio.me/track/formacao-microsoft-az-900-certification/course/armazenamento/learning/6bb2b189-c4f6-4366-bc97-323858e9ea03?autoplay=1)

# 🌐 Ferramentas de Gerenciamento
- **Azure Portal**: Interface web para gerenciamento completo

- **Storage Explorer**: Aplicativo desktop para operações avançadas

- **Azure CLI**: Automatização de tarefas e scripts

- **PowerShell**: Cmdlets específicos para administração

# 📝 Conclusão e Insights
O laboratório proporcionou uma visão abrangente do ecossistema de armazenamento Azure, demonstrando como:

- A escolha do serviço correto impacta diretamente performance e custos

- Estratégias de redundância devem alinhar-se aos requisitos de negócio

- Ferramentas de migração simplificam a transição para a nuvem

- O gerenciamento adequado otimiza custos e performance

# 🎯 Próximos Passos de Aprendizado
- Explorar Azure Backup e Site Recovery

- Aprofundar em Azure Data Lake Storage

- Estudar Azure Storage Security (SAS, RBAC)

- Implementar Azure File Sync em ambiente híbrido

- Explorar Azure Archive Storage para compliance

*Desenvolvido como parte do Bootcamp Formação Microsoft AZ-900 Certification na DIO - Maio 2024*