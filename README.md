# ☁️ Os Modelos de Serviço em Nuvem: IaaS, PaaS e SaaS

Os serviços de computação em nuvem são comumente divididos em três modelos principais, que definem o nível de controle e gerenciamento que você tem sobre a infraestrutura. São eles: **IaaS** (Infraestrutura como Serviço), **PaaS** (Plataforma como Serviço) e **SaaS** (Software como Serviço).

Entender a diferença é crucial, e podemos pensar neles usando a analogia de uma **pizzaria**:

* **IaaS (Faça Você Mesmo):** O provedor (Azure, AWS) te aluga a cozinha industrial (servidores, redes, armazenamento). Você é responsável por trazer o gás, os ingredientes, a receita e cozinhar a pizza. **Exemplo:** Alugar uma Máquina Virtual (VM).
* **PaaS (Delivery de Kit):** O provedor te entrega a cozinha e os ingredientes pré-separados (banco de dados, sistemas operacionais, ferramentas de desenvolvimento). Você só precisa montar e assar a pizza. **Exemplo:** Azure App Service, Heroku.
* **SaaS (Restaurante):** Você não faz nada. Você simplesmente senta à mesa e pede uma pizza pronta. O provedor cuida de tudo. **Exemplo:** Microsoft 365, Gmail, Salesforce.

---

## Infrastructure as a Service (IaaS)
*(Infraestrutura como Serviço)*

O IaaS fornece os blocos de construção fundamentais da computação: servidores virtuais, redes e armazenamento. É o modelo mais flexível, mas exige mais gerenciamento técnico.

* **Alta Disponibilidade (SLA):** Você é responsável por configurar a disponibilidade das *suas aplicações*. O provedor (ex: Azure) garante o SLA da infraestrutura básica (disponibilidade da VM, energia, rede).
* **Escalabilidade e Elasticidade:** Você tem controle total. Você precisa configurar manualmente ou usar ferramentas (como "Scale Sets") para adicionar ou remover VMs (escalabilidade horizontal) ou aumentar a potência delas (vertical).
* **Segurança:** Modelo de **responsabilidade compartilhada**. O provedor protege o data center físico; você é responsável por proteger o sistema operacional (patches), a rede (firewalls) e os dados da aplicação.
* **Governança e Gerenciabilidade:** Você gerencia tudo, desde o sistema operacional para cima. Isso dá muito controle, mas também exige muito esforço de gerenciamento.

---

## Platform as a Service (PaaS)
*(Plataforma como Serviço)*

O PaaS abstrai a infraestrutura. Você não se preocupa com o sistema operacional, patches de segurança ou redes. Você foca apenas no seu **código** e nos seus **dados**.

* **Alta Disponibilidade (SLA):** O provedor (Azure) gerencia a disponibilidade da plataforma automaticamente. Se uma instância falhar, ele a substitui por você.
* **Escalabilidade e Elasticidade:** É um benefício chave. A plataforma geralmente oferece configurações simples (ex: "escalar automaticamente se a CPU passar de 80%") que cuidam de tudo para você.
* **Segurança:** O provedor gerencia a segurança de toda a infraestrutura e do sistema operacional. Você ainda é responsável pela segurança do seu código e dos dados de acesso.
* **Governança e Gerenciabilidade:** Muito mais simples. Você não gerencia VMs, apenas o seu código e as configurações do serviço (ex: configurações do banco de dados).

---

## Software as a Service (SaaS)
*(Software como Serviço)*

O SaaS é um software completo, pronto para uso, entregue pela internet. Você o consome como um serviço, geralmente por uma assinatura.

* **Alta Disponibilidade (SLA):** Totalmente gerenciada pelo provedor. Se o serviço (ex: Gmail) cair, é responsabilidade do provedor (Google) colocá-lo no ar.
* **Escalabilidade e Elasticidade:** Totalmente transparente. Você não faz ideia de quantos servidores o Gmail usa; ele simplesmente funciona, seja para 1 usuário ou 1 bilhão.
* **Segurança:** Quase inteiramente gerenciada pelo provedor. Sua responsabilidade é criar senhas fortes e gerenciar quem tem acesso.
* **Governança e Gerenciabilidade:** Limitada às configurações do próprio software (ex: criar usuários, definir permissões). Você não tem acesso a nenhum servidor ou banco de dados.

---

## 📊 Tabela de Gerenciamento

A forma mais fácil de visualizar a diferença é vendo quem gerencia o quê:

| Responsabilidade | IaaS | PaaS | SaaS |
| :--- | :---: | :---: | :---: |
| **Software da Aplicação** | **Você** | **Você** | Provedor |
| **Dados** | **Você** | **Você** | Provedor |
| **Middleware / Runtime** | **Você** | Provedor | Provedor |
| **Sistema Operacional** | **Você** | Provedor | Provedor |
| **Servidores / VMs** | Provedor | Provedor | Provedor |
| **Armazenamento** | Provedor | Provedor | Provedor |
| **Rede** | Provedor | Provedor | Provedor |
