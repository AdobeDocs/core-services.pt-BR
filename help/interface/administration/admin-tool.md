---
title: Exibir usuários e detalhes do usuário
description: Saiba mais sobre a Ferramenta de administração no CX Enterprise. Exibir uma lista classificável e filtrável de todos os usuários e políticas da CX Enterprise.
index: true
feature: Admin Console
topic: Administration
role: Admin
level: Experienced
exl-id: 127eecdd-3862-48ba-8cf6-a8082d2b7bae
autotag-review: '2026-05-12T21:20:07.920Z'
TQID: 'https://experienceleague.adobe.com/UF7Yw3I7-TeV5zCGajQwMDyc57ousR8aRomOigntA68'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
feature_v2:
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: eb7e29b9-c5e9-4ed0-8e4b-6465dabb3cb1
    internal-label: Admin tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fd34ce3c983478c3efe2358b6fc90b30574936ce
workflow-type: tm+mt
source-wordcount: '945'
ht-degree: 11%
---
# Exibir usuários e políticas do CX Enterprise {#view-cx-enterprise-users-and-policies}

A [!UICONTROL Ferramenta do administrador] fornece uma exibição classificável e filtrável dos usuários e perfis de produtos em sua organização da CX Enterprise. Use-o para analisar o acesso do usuário, as funções administrativas e as atividades de logon, ou para inspecionar os usuários, grupos, desenvolvedores, integrações e administradores associados a um perfil de produto.

## Antes de começar {#before-you-begin}

Você deve ter acesso administrativo ao CX Enterprise.

## Acessar a Ferramenta do administrador {#access-the-admin-tool}

1. Entre na [Adobe Experience Cloud](https://experience.adobe.com/).

   ![Acessando a Ferramenta do Administrador](../assets/admin-tool.png)

1. Em **[!UICONTROL Acesso rápido]**, selecione **[!UICONTROL Ferramenta do administrador]**.

   Como alternativa, substitua `home` por `admin` na URL da Experience Cloud.

A página [!UICONTROL Usuários] é aberta.

## Visualizar e filtrar usuários {#view-and-filter-users}

A página [!UICONTROL Usuários] mostra os usuários que têm acesso ao CX Enterprise em sua organização. Use esta página para verificar os direitos do aplicativo e a atividade de logon recente.

![Página de usuários da Ferramenta do administrador](../assets/admin-tool-users.png)

| Elemento | Descrição |
| --- | --- |
| [!UICONTROL Nome] | O nome e sobrenome do usuário. Select o nome de um usuário para exibir informações detalhadas. |
| [!UICONTROL Email] | O endereço de email associado à conta do usuário. |
| [!UICONTROL Tipo de ID] | O tipo de identidade da conta do usuário. Para saber mais, consulte [Tipos de identidade no Adobe Admin Console](https://helpx.adobe.com/br/business/enterprise/identity-sso/set-up-identity/identity-types.html). |
| [!UICONTROL Soluções] | Aplicativos CX Enterprise que o usuário pode acessar. |
| [!UICONTROL Último logon] | A hora e a data mais recentes em que o usuário fez logon no CX Enterprise. |

Para personalizar a lista de usuários:

* Procure um usuário por nome ou email. O texto de pesquisa corresponde ao texto inserido.
* Classificar [!UICONTROL Nome], [!UICONTROL Email] ou [!UICONTROL Último logon] em ordem crescente ou decrescente.
* Select **[!UICONTROL Filtrar por]** para aplicar vários filtros.

Quando você aplica várias categorias de filtro, a visualização as combina com a lógica E. Vários valores na mesma categoria usam a lógica OR.

| Elemento | Descrição |
| --- | --- |
| [!UICONTROL Domínio de email] | Filtre por uma ou mais cadeias de caracteres no endereço de email. Pressione Enter após cada termo de pesquisa para adicionar outro valor. |
| [!UICONTROL Tipo de ID] | Filtre por um ou mais tipos de identidade. |
| [!UICONTROL Solução] | Filtre por um ou mais aplicativos. |

## Exibir detalhes do usuário {#view-user-details}

1. Na página [!UICONTROL Usuários], selecione o endereço de email do usuário.

   ![Exibir detalhes do usuário na Ferramenta Administrativa](../assets/admin-tool-user-details.png)

A exibição detalhada mostra o acesso ao aplicativo do usuário, as funções administrativas e de produto e as informações de logon.

### Sobre o {#about-user}

A seção **Sobre** resume a conta de usuário, incluindo:

* Avatar do usuário e selo de administrador do sistema, se aplicável
* Nome
* Email
* Nome de usuário. As contas do Federated ID podem usar um nome de usuário diferente do endereço de email.
* [Tipo de identidade](https://helpx.adobe.com/br/business/enterprise/identity-sso/set-up-identity/identity-types.html)
* País
* Último logon

### Resumo das soluções {#solutions-summary}

A seção **Soluções** resume os aplicativos da CX Enterprise que o usuário pode acessar, incluindo uma função administrativa do produto quando aplicável.

### Acesso ao produto {#product-access}

A **lista detalhada de acesso ao produto** mostra todos os perfis de produto atribuídos ao usuário.

| Elemento | Descrição |
| --- | --- |
| [!UICONTROL Produto] | O produto associado ao perfil do produto. |
| [!UICONTROL Instância] | A instância, como um locatário ou uma empresa de logon, associada ao produto e ao perfil do produto. |
| [!UICONTROL Perfil do produto] | O nome exclusivo do perfil do produto. |
| [!UICONTROL Atribuído por Grupo] | O grupo de usuários que associa o usuário ao perfil do produto. Um valor em branco significa que o perfil de produto foi atribuído diretamente. |
| [!UICONTROL Funções do produto] | A função do usuário no perfil do produto. No momento, essas informações se aplicam somente aos perfis de produtos do Adobe Target. |

## Exibir e filtrar políticas {#view-and-filter-policies}

A página [!UICONTROL Políticas], também chamada de página de perfis de produto, mostra os perfis de produto do CX Enterprise na sua organização. Use esta página para revisar produtos, instâncias, usuários, desenvolvedores e detalhes do perfil.

![Página Políticas na Ferramenta Administrativa](../assets/admin-tool-policies.png)

| Elemento | Descrição |
| --- | --- |
| [!UICONTROL Perfil do produto] | O nome do perfil do produto. |
| [!UICONTROL Produto] | O produto associado ao perfil do produto. |
| [!UICONTROL Instância] | O locatário ou a empresa de logon associada ao perfil do produto. Um traço (-) indica que o produto não usa instâncias ou locatários exclusivos. |
| [!UICONTROL Número de usuários] | O número de usuários únicos associados ao perfil do produto por meio de atribuições diretas ou em grupo. |
| [!UICONTROL Número de desenvolvedores] | O número de desenvolvedores associados ao perfil do produto. |

Para personalizar a lista de políticas:

* Pesquise os perfis de produto por nome.
* Classifique o [!UICONTROL Perfil do produto], [!UICONTROL Produto], [!UICONTROL Instância], [!UICONTROL Número de usuários] ou [!UICONTROL Número de desenvolvedores] em ordem crescente ou decrescente.
* Select **[!UICONTROL Filtrar por]** para aplicar filtros para instância ou solução.

| Elemento | Descrição |
| --- | --- |
| [!UICONTROL Instância] | Filtre por uma ou mais cadeias de caracteres na coluna da instância. Pressione Enter após cada termo de pesquisa para adicionar outro valor. |
| [!UICONTROL Solução] | Filtre por um ou mais aplicativos. |

## Exibir detalhes da política {#view-policy-details}

1. Na página [!UICONTROL Políticas], selecione o nome do perfil do produto.

   ![Exibir detalhes da política na Ferramenta Administrativa](../assets/admin-tool-policy-detail.png)

A exibição detalhada mostra os usuários, grupos, desenvolvedores, integrações, administradores, permissões e recursos associados ao perfil do produto.

Você pode exportar os detalhes do perfil de produto como arquivos CSV:

* **Detalhes do assunto**: usuários, grupos de usuários, desenvolvedores, integrações e administradores
* **Permissões e recursos**: permissões e recursos incluídos no perfil do produto

### Resumo {#policy-summary}

A seção **Resumo** mostra:

* Nome do perfil do produto
* Número de usuários
* Número de desenvolvedores
* Número de integrações
* Produtos associados
* Instância

### Assuntos {#detailed-subject-list}

A **Lista detalhada de assuntos** mostra todos os usuários, grupos de usuários, desenvolvedores, integrações e administradores atribuídos ao perfil do produto.

| Tabulação | Descrição |
| --- | --- |
| [!UICONTROL Usuários] | Usuários incluídos no perfil de produto. A coluna [!UICONTROL Atribuído por grupo] mostra atribuições baseadas em grupo. |
| [!UICONTROL Grupos de usuários] | Grupos de usuários associados ao perfil do produto. |
| [!UICONTROL Desenvolvedores] | Desenvolvedores associados ao perfil do produto. |
| [!UICONTROL Integrações] | Integrações associadas ao perfil do produto. |
| [!UICONTROL Admins] | Administradores associados ao perfil do produto. |

### Permissões e recursos {#permissions-and-resources}

As **Listas detalhadas de permissões e recursos** mostram as permissões e os recursos disponíveis para o perfil do produto. Uma marca de seleção (✔) indica que um item está incluído.

As guias e colunas agrupam os itens de acordo com as categorias de produto e recurso que se aplicam ao perfil do produto.

## Mais ajuda sobre este tópico {#more-help}

* [Gerenciar usuários no Adobe Admin Console](https://helpx.adobe.com/br/business/enterprise/users/understand-user-management/user-management-overview.html)
