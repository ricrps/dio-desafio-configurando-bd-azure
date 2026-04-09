
---

# Guia de Configuração: Instância Gerenciada de SQL do Azure

Este repositório contém o passo a passo e as melhores práticas para a configuração de uma **Instância Gerenciada de SQL do Azure**, servindo como material de apoio para estudos e implementações futuras de banco de dados em nuvem.

## 1. Pré-requisitos
Antes de iniciar a implantação, certifique-se de atender aos seguintes requisitos:
*   **Assinatura do Azure:** Uma conta ativa com permissões para criar recursos.
*   **Função de Acesso:** O usuário deve ter a função **Colaborador de Instância Gerenciada de SQL** (SQL Managed Instance Contributor) no escopo da assinatura.
*   **Ferramentas (Opcional):** Versão mais recente do módulo **Az.SQL** do PowerShell ou da **CLI do Azure** para automação.

## 2. Processo de Criação via Portal do Azure
A criação da instância segue um fluxo estruturado através do Hub SQL do Azure.

### Aba Básico
Nesta etapa, definem-se os fundamentos da instância:
*   **Grupo de Recursos:** Deve seguir as regras de nomenclatura do Azure.
*   **Nome da Instância:** Identificador exclusivo para o recurso.
*   **Região:** Escolha a localização geográfica adequada para sua carga de trabalho.
*   **Autenticação:** Embora a autenticação SQL seja comum, recomenda-se a **autenticação do Microsoft Entra** para maior segurança.

### Computação + Armazenamento
As fontes recomendam a camada de serviço **Uso Geral** (General Purpose) para a maioria das cargas de trabalho de produção. 
*   **Configuração:** Geralmente utiliza a **Série Standard (Gen5)** com o padrão de **8 vCores**.
*   **Redundância:** O padrão de redundância do armazenamento de backup é **geográfico**, garantindo maior resiliência em caso de desastres regionais.

### Rede
Esta é uma das partes mais críticas para a conectividade:
*   **VNet e Sub-rede:** A instância deve ser implantada em uma rede virtual/sub-rede preparada ou criada no momento da configuração.
*   **Ponto de Extremidade Público:** Por segurança, a recomendação é mantê-lo **desabilitado**. Caso seja habilitado para testes, deve-se configurar regras estritas de acesso à Internet.

## 3. Configurações Adicionais e Segurança
*   **Ordenação (Collation):** Se estiver migrando dados, é crucial usar a mesma ordenação do servidor de origem (ex: `SELECT SERVERPROPERTY(N'Collation')`).
*   **Fuso Horário:** Defina de acordo com a necessidade da aplicação.
*   **Janela de Manutenção:** Escolha um período que minimize o impacto nas operações.
*   **Tags:** Utilize tags como "Ambiente" (Produção/Dev) e "Proprietário" para organizar os custos e a gestão.

## 4. Pós-Implantação e Uso
Após concluir a criação e monitorar o progresso via ícone de **Notificações**:
1.  **Revisão de Rede:** Verifique a **Tabela de Rotas** e os **Grupos de Segurança de Rede (NSG)** para validar as regras de entrada e saída.
2.  **Criação de Banco de Dados:** Dentro da instância, selecione **+ Novo banco de dados** para criar bases vazias ou restaurar backups.
3.  **Conexão:** Localize a propriedade **Host** na guia "Visão Geral" para obter o **FQDN** (Ex: `seu_host.database.windows.net`) necessário para conectar suas aplicações.

---

### Dicas de Implementação
*   **Monitoramento:** Use o Portal do Azure para acompanhar o provisionamento, que pode demorar alguns minutos dependendo da configuração.
*   **Economia:** Considere utilizar o Benefício Híbrido do Azure se já possuir licenças de SQL Server existentes.

---


