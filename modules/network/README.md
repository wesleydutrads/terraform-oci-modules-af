Módulo network

Cria a VCN e a rede utilizada por ambientes OKE: subnet pública para a API, subnet pública para balanceadores, subnet para os nodes e subnet privada opcional para banco de dados. Inclui Internet Gateway e Service Gateway.

Comportamento padrão

A variável enable_nodes_nat_gateway é bool e tem valor padrão false. Nesse modo, nenhum NAT Gateway ou tabela exclusiva dos nodes é criado. API, balanceadores e nodes continuam utilizando a tabela pública com rota 0.0.0.0/0 pelo Internet Gateway. Os outputs nodes_nat_gateway_id e nodes_nat_gateway_public_ip retornam null; nodes_route_table_id retorna a tabela pública efetiva.

NAT gerenciado opcional para os nodes

Defina enable_nodes_nat_gateway = true na chamada deste módulo para criar um NAT Gateway gerenciado OCI e uma tabela de rotas exclusiva dos nodes. Essa tabela contém a rota 0.0.0.0/0 para o NAT Gateway e a rota SERVICE_CIDR_BLOCK para o Service Gateway. A seleção do serviço preserva exatamente data.oci_core_services.all.services[0], já utilizado pelo módulo; não adiciona nem seleciona outro serviço.

Somente a associação route_table_id da subnet dos nodes muda. As tabelas e associações de API, balanceadores e banco de dados são preservadas. O módulo não altera prohibit_public_ip_on_vnic, os endereços e atributos das subnets, as regras de segurança existentes, os nodes OKE ou IAM. O recurso de subnet mantém seu endereço Terraform; não há renomeação, movimentação ou substituição intencional da subnet ou dos nodes. Nesta fase, a subnet continua pública e os IPs públicos existentes são preservados. A mudança da rota de retorno para NAT pode interromper acessos de entrada diretamente aos IPs públicos dos nodes; não a trate como preservação desses acessos.

Com a opção habilitada, nodes_nat_gateway_id retorna o OCID do NAT Gateway, nodes_nat_gateway_public_ip retorna seu endereço público e nodes_route_table_id retorna a tabela exclusiva. Não configure um IP de NAT fixo a partir desse output sem considerar que a recriação futura do NAT pode mudar esse endereço.

Ativação e reversão

Antes de aplicar, execute terraform plan no módulo consumidor e confirme a criação do NAT e da tabela exclusiva e a atualização em lugar de route_table_id da subnet dos nodes. O plano não deve substituir subnets ou nodes nem alterar a API, os balanceadores ou o banco de dados. Mudanças de rota podem interromper conexões de saída existentes; valide a saída dos nodes e o acesso ao serviço OCI escolhido após a alteração.

Para reverter, defina enable_nodes_nat_gateway = false, revise o plano e aplique conforme o processo do ambiente. A subnet dos nodes volta à tabela pública e os recursos opcionais de NAT e tabela exclusiva são removidos. Conexões dependentes do NAT podem ser interrompidas; essa reversão não remove nem recria nodes ou subnet por desenho.

Custos e limites

A opção é opt-in e não garante custo zero ou elegibilidade Always Free. Antes de habilitar, confira os preços vigentes da OCI para NAT, tráfego e transferência de dados, os limites gratuitos aplicáveis à conta e região e as quotas e limites de serviço de NAT Gateways e tabelas de rotas. O volume e o destino do tráfego podem gerar cobranças. A rota específica via Service Gateway atende somente o serviço selecionado; o restante segue as demais rotas aplicáveis.

Rede OKE e banco de dados

As regras existentes incluem os caminhos necessários entre control plane e workers: TCP 6443, TCP 12250 e descoberta de caminho por ICMP. Defina db_subnet_cidr para criar a subnet privada opcional de banco de dados, cuja tabela permanece restrita ao serviço OCI selecionado. Deixe null para não criar esses recursos de banco de dados.

O exemplo existente examples/oke-platform demonstra a utilização básica do módulo com o comportamento padrão. A opção de NAT é definida diretamente na chamada do módulo network pelo consumidor; não é propagada automaticamente por esse exemplo.

Acesso adicional exclusivo da security list API

api_security_list_additional_access aceita uma lista de objetos com cidr IPv4 e description opcional. O contrato permite apenas TCP 6443 stateful e não alimenta as regras NSG do control plane. Seu default vazio preserva o comportamento anterior; reconstruções devem declarar explicitamente os acessos adicionais vivos que precisam ser preservados. Não duplicar nesta lista os CIDRs já presentes em api_allowed_cidrs. A preservação de uma regra existente não implica revisão de segurança do seu alcance.
